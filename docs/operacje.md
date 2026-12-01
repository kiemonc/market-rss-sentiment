# Operacje

## Wdrożenie / redeploy

Stan Terraform jest przechowywany zdalnie w GCS (bucket `<project_id>-tfstate`,
utworzony poza Terraformem — patrz "Remote state" poniżej), więc przed pierwszym
`init` w danym środowisku trzeba skonfigurować backend:

```bash
cd terraform
cp terraform.tfvars.example terraform.tfvars   # tylko za pierwszym razem
cp backend.hcl.example backend.hcl             # tylko za pierwszym razem
# edytuj terraform.tfvars: project_id, rss_feeds, schedule, ...
# edytuj backend.hcl: bucket = "<project_id>-tfstate"

terraform init -backend-config=backend.hcl
terraform plan     # przejrzyj co się zmieni
terraform apply
```

Redeploy po zmianie kodu: wystarczy `terraform apply` ponownie — zip źródeł przelicza się
za każdym razem (`data.archive_file`), a jego nazwa w GCS zawiera hash MD5, więc realna
zmiana w `src/`/`package.json` wymusza nowy `google_storage_bucket_object` i tym samym nową
rewizję obu Cloud Functions.

## Ręczne testowanie

**Scraper** (wymaga tokenu tożsamości, bo funkcja nie jest publiczna):
```bash
curl -X POST -H "Authorization: Bearer $(gcloud auth print-identity-token)" \
  https://us-central1-cloud-playground-mchmielecki.cloudfunctions.net/market-rss-sentiment/scrape
```

**Konsument** — nie da się go wywołać bezpośrednio (`ALLOW_INTERNAL_ONLY`), testuje się
publikując wiadomość na topic:
```bash
gcloud pubsub topics publish market-articles --project=cloud-playground-mchmielecki \
  --message='{"id":"test-001","title":"T","link":"https://example.com","description":"d","content":"c","source":"manual-test","pubDate":"2026-08-24T00:00:00.000Z","fetchedAt":"2026-08-24T00:00:00.000Z"}'

gcloud functions logs read market-rss-sentiment-consumer \
  --region=europe-central2 --project=cloud-playground-mchmielecki --gen2 --limit=20

# sprawdzenie że dokument realnie wylądował w Firestore:
curl -s -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  "https://firestore.googleapis.com/v1/projects/cloud-playground-mchmielecki/databases/europe/documents/articles/test-001"
```

Ten dokładny test (zapis, idempotencja przy powtórnej publikacji tej samej wiadomości,
oraz ścieżka błędu trwałego przy `--message='not valid json'`) był wykonany end-to-end
2026-08-24 i przeszedł w całości.

## Znane pułapki i ich obejścia (napotkane realnie w tym projekcie)

| Problem | Objaw | Rozwiązanie |
|---|---|---|
| Nazwa bucketa GCS > 63 znaki | `Error 400: ... invalid` przy tworzeniu `google_storage_bucket` | `storage.tf` obcina nazwę (`substr` do 54 + losowy hex) |
| `account_id` service accounta > 30 znaków (i nie może kończyć się `-`) | `must be between 6 and 30 characters long` | `iam.tf`: `trimsuffix(substr(..., 0, 30), "-")` |
| `attempt_deadline` Cloud Schedulera > 30 min | `must be between 15s and 30m0s` mimo że `timeout_seconds` funkcji = 3600s | `scheduler.tf`: `min(var.timeout_seconds, 1800)` |
| Scheduler wołał bazowy URL funkcji zamiast `/scrape` | Cloud Scheduler log: `404 NOT_FOUND` | `scheduler.tf`: `uri = "${...url}/scrape"`, `audience` zostaje bazowym URL (wymóg OIDC na Cloud Run) |
| `nodejs20` deprecated (2026-04-30), decommission 2026-10-30 | ostrzeżenie w konsoli GCP | zmigrowano oba entry pointy na `nodejs24` |
| **Dwa różne poziomy uprawnień w tym samym projekcie** | `terraform apply` działa, ale interaktywny `gcloud` (to samo konto `mikolaj.chmielecki@consdata.com`) dostaje `PERMISSION_DENIED` na `cloudscheduler.jobs.run`, `cloudfunctions.functions.get`, `serviceusage.services.use` | Terraform używa Application Default Credentials — osobnych od tego, co widać w `gcloud auth list`. Faktycznym właścicielem `cloud-playground-mchmielecki` jest konto `chmielecki.mikolaj@gmail.com`. Przełącz: `gcloud config set account chmielecki.mikolaj@gmail.com` |
| `billing/quota_project` wskazywał na niepowiązany projekt (`cd-devops`) | `gcloud pubsub topics publish` → `PERMISSION_DENIED ... USER_PROJECT_DENIED` dla projektu `cd-devops`, nie tego z `--project` | `gcloud config unset billing/quota_project` (albo `--billing-project=<właściwy-projekt>` per komenda — ale to nie pomoże, jeśli i tak brakuje `serviceusage.services.use` na koncie) |
| Firestore composite index nie serwuje przeciwnego kierunku sortowania | `FirebaseError: The query requires an index` mimo że pasujący indeks (to samo pole, przeciwny `order`) już istnieje | Firestore composite index NIE jest odwracalny — trzeba osobnego indeksu na `ASCENDING` i osobnego na `DESCENDING` dla każdego pola, jeśli frontend pozwala sortować w obie strony (patrz `terraform/firestore.tf`: `google_firestore_index.articles_source_sort`, `for_each` po obu kierunkach) |
| `GOOGLE_OAUTH_ACCESS_TOKEN` (z `gcloud auth print-access-token`) wygasa po 1h | długi `apply` (budowa indeksów Firestore) kończy się `401 invalid authentication credentials`, zostaje wisząca blokada stanu | zamiast tokena: `GOOGLE_APPLICATION_CREDENTIALS=~/.config/gcloud/legacy_credentials/<konto>/adc.json` (odświeża się sam); wiszącą blokadę zdjąć `terraform force-unlock <ID>` |
| API Firebase z poświadczeniami użytkownika | `firebase.googleapis.com API requires a quota project` | `USER_PROJECT_OVERRIDE=true GOOGLE_BILLING_PROJECT=<project_id>` dla Terraforma, `GOOGLE_CLOUD_QUOTA_PROJECT=<project_id>` dla `firebase-tools` |
| `firebase-tools` zalogowany na inne konto | `Failed to get Firebase project ...` w `null_resource.frontend_deploy` | `firebase login:use <konto>` albo deploy z pustym configiem: `XDG_CONFIG_HOME=$(mktemp -d)` + ADC jak wyżej |
| Bucket źródeł odtwarzany pod tą samą nazwą (np. zmiana regionu) | `Provider produced inconsistent result ... Root object was present, but now absent` | ponowny `apply` — obiekt tworzy się poprawnie za drugim razem |
| `-target` przy bloku `moved` | `Moved resource instances excluded by targeting` | dodać `-target` także dla starego adresu |

## Remote state (GCS)

Stan Terraform leży w `gs://<project_id>-tfstate/terraform/state/default.tfstate`
(backend `gcs`, skonfigurowany w `versions.tf` + `backend.hcl` — patrz wyżej).

- **Bucket tworzony jest ręcznie, nie przez ten sam Terraform**, żeby `terraform
  destroy` nie mógł usunąć bucketa przechowującego własny stan:
  ```bash
  gcloud storage buckets create gs://<project_id>-tfstate \
    --project=<project_id> --location=europe-central2 \
    --uniform-bucket-level-access --public-access-prevention
  gcloud storage buckets update gs://<project_id>-tfstate --versioning
  ```
- Wersjonowanie bucketa jest włączone — poprzednie wersje `default.tfstate`
  zostają, gdyby trzeba było się do nich wrócić.
- Locking jest wbudowany w backend `gcs` (przez generation precondition na
  obiekcie) — nie trzeba dodatkowej konfiguracji DynamoDB-jak-w-AWS.
- `backend.hcl` jest w `.gitignore` (nazwa bucketa jest projekt-specyficzna,
  tak jak `terraform.tfvars`) — skopiuj z `backend.hcl.example`.
- Migracja z lokalnego stanu do tego backendu (`terraform init
  -backend-config=backend.hcl -migrate-state`) została wykonana 2026-08-25;
  lokalne `terraform.tfstate`/`.backup` zostały po tym usunięte.

## Dlaczego brak dead-letter queue

Świadomie pominięte na tym etapie — patrz [architektura.md § Konsument → Firestore](./architektura.md).
Rewizja warta rozważenia, gdyby to miał być system współdzielony/produkcyjny z realnym SLA na
brak utraty wiadomości.

## Testy automatyczne

```bash
npm test          # jednorazowo (vitest run)
npm run test:watch
```

Vitest, tylko testy jednostkowe (bez sieci/GCP — `node-fetch`, `@google-cloud/pubsub`,
`@google-cloud/firestore` zamockowane). 47 testów pokrywających: scraper (parsowanie RSS,
dedup, obsługa błędów per-feed), content-resolver (selektory HTML, cache, fallback),
oba publishery, `createPublisher`, config (parsowanie env), konsument (wszystkie ścieżki
błędów + idempotencja) i endpointy Express w `src/index.ts` (przez `supertest`, włącznie
z odrzuceniem współbieżnego `/scrape` kodem 429). Pliki testowe leżą obok kodu
(`src/**/*.test.ts`) i są wykluczone z `tsconfig.json` `exclude`, więc nie trafiają do
`dist/`/wdrożenia.

## Co dalej (nie zaimplementowane)

- Sentiment analysis nad artykułami w Firestore (obecnie tylko archiwizacja)
- Testy integracyjne na emulatorach (Pub/Sub + Firestore) — świadomie pominięte na razie,
  obecne testy jednostkowe wystarczają na tym etapie

## Migracja regionu (us-central1 → europe-central2, 2026-11-30)

Lokalizacji bazy Firestore nie da się zmienić, więc aplikacja przeszła na nową **nazwaną** bazę
`europe` (`var.firestore_database_id`), a stara `(default)` w `us-central1` została na chwilę jako backup
(usunięta 2026-12-01 po weryfikacji, razem z releasem reguł `cloud.firestore`). Kolejność kroków:

1. `terraform apply -target=google_firestore_database.main -target=google_firestore_index.articles_source_sort`
2. Pauza starego schedulera (`gcloud scheduler jobs pause ... --location=us-central1`), żeby zamrozić zapisy.
3. `gcloud firestore export gs://<bucket>/migration --database='(default)'`, potem
   `gcloud firestore import gs://<bucket>/migration/<prefix> --database=europe`.
4. Pełny `terraform apply` — funkcje, topic, scheduler i bucket źródeł są tworzone od nowa w EU,
   frontend dostaje `firestoreDatabaseId` w wygenerowanym `environment.ts`.
5. Po weryfikacji: usunąć blok `legacy` z `firestore.tf` i bazę `(default)` przez gcloud.

Skrypty w `src/scripts/` domyślnie celują w bazę `europe` (`FIRESTORE_DATABASE_ID`).

Stan Terraforma też przeniesiono (2026-12-01): bucket `cloud-playground-mchmielecki-tfstate` (us-central1)
→ `cloud-playground-mchmielecki-tfstate-eu` (europe-central2), przez `terraform init -migrate-state`.
Lokalizacji bucketa nie da się zmienić, a nazwa usuniętego bucketa jest zablokowana przez okres soft-delete
(7 dni), stąd sufiks `-eu` — w tym projekcie `backend.hcl` wskazuje na `<project_id>-tfstate-eu`, mimo że
instrukcje wyżej podają wzorzec `<project_id>-tfstate`. Historia wersji stanu sprzed migracji przepadła
razem ze starym bucketem.

Logi (2026-12-01): sink `_Default` kieruje teraz do bucketa logów `default-eu` (europe-central2, retencja
30 dni) zamiast do globalnego `_Default` — ustawione ręcznie przez gcloud, poza Terraformem
(`gcloud logging buckets create default-eu --location=europe-central2 --retention-days=30` +
`gcloud logging sinks update _Default logging.googleapis.com/projects/<project_id>/locations/europe-central2/buckets/default-eu`).
Zmiana sinka zaczęła działać po ~4 min. `gcloud logging read` i `gcloud functions logs read` widzą
oba buckety bez dodatkowych flag. Bucket `_Required` (audit logi) zostaje `global` — GCP nie pozwala
go przekierować. Usunięto też pusty Artifact Registry `gcf-artifacts` w us-central1 (pozostałość po
starych funkcjach). Zapasową bazę `(default)` w us-central1 też usunięto — poza EU zostały tylko zasoby
globalne (Hosting, IAM, reguły, `_Required`).
