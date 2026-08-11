# YMINRA SAP OData Devir Kaydı

Tarih: 2026-08-11
Kaynak türü: Kullanıcı tarafından sağlanan canlı sistem devir özeti
Doğrulama durumu: HUMAN_SUPPLIED / REPO İÇİNDE BAĞIMSIZ KANIT YOK

## Bildirilen mevcut durum

- SAP ortamı S/4HANA On-Prem 2022 tabanlı bir DEV sistemidir.
- OData V2 SEGW projesi ve servisi `YMINRA_DATA_HANDLER` / `YMINRA_DATA_HANDLER_SRV` olarak bildirilmiştir.
- Taşıma zarfı Action + Data isteği ve Rc + Message + Result yanıtıdır.
- CREATE ve GetEntity operasyonlarının RFC fonksiyonuna bağlandığı, CREATE tarafında çift çağrı etkisinin DPC_EXT override ile önlendiği bildirilmiştir.
- `describe`, `select`, DDIC oluşturma/değiştirme/silme, enhancement ve dinamik insert dahil geniş bir action yüzeyi bulunduğu bildirilmiştir.
- Canlı SE37 ve OData GET/POST testlerinin başarılı olduğu kullanıcı tarafından bildirilmiştir.
- Hassas endpoint, kimlik bilgisi ve sırlar bu hafızaya alınmamıştır.

## Güvenlik bulgusu

Devir özeti, yalnız `select` yolunda sınırlı tablo yetki kontrolleri bulunduğunu; diğer okuma/yazma/enhancement yollarının önemli bölümünde action düzeyinde güvenilir authorization enforcement bulunmadığını söylüyor. Bu nedenle mevcut motor yalnız izole DEV sağlayıcısı kabul edilebilir; Monotis runtime'a doğrudan açılması güvenli değildir.

## Repository ile çatışan iddia

Eski devir metnindeki “generic ZVEXHUB motoru için governance override” iddiası authoritative değildir. Kaynak repository'deki kabul edilmiş sözleşme ve ADR'ler üstündür:

- Dış Action semantik capability adıdır; fiziksel tablo, SQL, FM veya benzeri selector değildir.
- Data ve Result URL/query/entity key içinde taşınmaz; body içinde taşınır.
- Authorization descriptor/field/operator doğrulamasından önce uygulanır.
- SAP authorization source of truth ve runtime enforcement katmanıdır.
- İlk sürüm read-only'dir; yazma işlemleri ayrı draft/simulate/approve/execute/post-check akışı olmadan açılamaz.
- Gateway ikinci bir SAP authorization sistemi kurmaz; capability gate, mevcut effective scope doğrulaması ve fail-closed postcondition uygular.

## Canonical kullanım kararı

YMINRA, Monotis'in dış sözleşmesi değil, ileride güvenli biçimde bağlanabilecek fiziksel bir DEV provider adayıdır. İlk entegrasyon kapsamı yalnız semantik capability'lerden içsel olarak `describe` ve `select` benzeri okuma yollarına kontrollü eşleme olabilir. Ham DDIC yazma/silme, enhancement, insert, kaynak okuma ve dump işlemleri Monotis runtime kapsamı dışındadır.

Legacy Rc=99 dahil YMINRA hata kodları doğrudan dışarı geçirilmeyecek; canonical response/error modeline çevrilmesi planlanacaktır. GET key içinde Data taşıyan bağlama canonical sözleşmeyle uyumsuzdur. Okuma için de POST body yaklaşımı adaydır, fakat canlı güvenli test ve tek çağrı davranışı doğrulanmadan kabul edilmiş sayılmaz.

## Yetkili sonraki adım

IWP-P0-019 kapsamında yalnız inceleme ve planlama:

1. Kullanıcı tarafından sağlanan bilgileri provenance ile kayıt altına almak.
2. Gerçek `$metadata`, entity set ve operation kanıtlarını repo artefaktlarıyla doğrulama planı oluşturmak.
3. Tüm action'ları risk ve izin sınıfına ayırmak.
4. Canonical capability-to-provider mapping taslağı çıkarmak.
5. G1-ODATA-06 güvenlik containment planını, ardından G1-ODATA-08 backend adapter planını hazırlamak.
6. Fiori uygulamasının beklediği servisleri kaynak veya metadata üzerinden doğrulamak.

Bu aşamada canlı SAP çağrısı, ABAP değişikliği, backend kodu, Fiori deploy veya production deploy yapılmaz.

## Mevcut operasyonel engel

Repository `main` HEAD'i `ebe200f068c9538c6ee8309c5bb2b2bdd22c74b2` iken önceki IWP-P0-018 kapanış uzlaştırmasına ait takip edilen ve yeni dosyalar commit edilmemiştir. Yeni OData çalışması bu kirli durumla karıştırılmamalı; önce mevcut uzlaştırma ayrı commit/push olarak tamamlanıp çalışma ağacı temizlenmelidir. Dokuz adet untracked AI governance belgesi ayrı inceleme olmadan commit edilmemelidir.


## 2026-08-11 — Authorization mimarisi Chief netleştirmesi

Authorization mimarisi yeniden tasarlanmayacaktır. Önceki kararlar geçerlidir:

- SAP authorization source of truth ve final runtime enforcement katmanıdır.
- MINRA, SAP PFCG motorunu yeniden implement etmez.
- SAP-specific authorization discovery/analysis, SAP-side deterministic ABAP ile yapılır.
- AGR_USERS, AGR_1251 ve ilgili SU22/SU24 metadata kullanılarak user/role/object/field/value ilişkileri ile effective organizational scope çıkarılır.
- Authorization snapshot/graph bağımsız grant authority değildir; yalnız candidate/effective scope sağlar. SAP runtime DENY hiçbir zaman override edilemez.
- Action-level authorization ABAP/SAP tarafında uygulanır; LLM technical action seçmez.
- LLM yalnız intent → bounded semantic capability seçer.
- Semantic Registry, capability/business meaning → bounded SAP operation ve organizational dimension mapping yapar; authorization truth değildir.
- Normal kullanıcıya unrestricted `select`, `insert`, `delete`, `write_enho` arayüzü açılmaz.
- Generic SAP/ABAP motoru içeride bulunabilir; erişim yalnız bounded semantic capability veya ayrı privileged development/admin capability üzerinden olur.
- Unknown/unverified authorization mapping fail-closed davranır.
- Gerekirse düşük maliyetli post-return scope assertion uygulanır; per-row ikinci bir PFCG motoru geliştirilmez.

YMINRA için inceleme sorusu “yeni authorization governance nasıl tasarlanmalı?” değildir. İnceleme sorusu, yukarıdaki kabul edilmiş zincirin mevcut SAP implementation'ında action bazında ve runtime'da gerçekten uygulanıp uygulanmadığıdır.

İncelenecek kanıtlar:

1. Her technical action için SAP-side deterministic authorization gate ve kullanılan authorization object/field/value.
2. Capability → bounded SAP operation → organizational dimensions mapping'i.
3. User/role/object/field/value ve effective scope snapshot üretiminin deterministic ABAP kanıtı.
4. Unknown veya eksik mapping durumunda fail-closed davranış.
5. SAP runtime DENY'nin snapshot/graph veya LLM kararıyla override edilemediğinin kanıtı.
6. Normal kullanıcı yolunun unrestricted generic action interface'e erişemediğinin kanıtı.
7. Ayrı privileged development/admin capability varsa rol, ortam, onay ve audit sınırları.
8. Dönen sonuçta doğrulanabilir organizational alanlar varsa düşük maliyetli scope assertion; yoksa provider enforcement contract/evidence.


## Binding Chief Directive — Authorization Conformance

Authorization architecture is closed and must not be redesigned.

Authorized work:

- Inspect YMINRA for conformance with the accepted authorization architecture.
- Implement only missing SAP-side controls.
- Generic technical actions may remain internal implementation capabilities.
- Every externally reachable operation must enter through either a governed semantic capability or a separately governed privileged capability.
- Every execution remains subject to SAP-authoritative runtime authorization.
- Unknown or unverified mappings remain fail-closed.
- No new PFCG engine, independent grant authority, LLM authorization decision, or per-row SAP authorization lookup may be introduced.

This directive changes the successor objective from planning-only authorization discussion to conformance inspection followed by the smallest evidence-driven SAP-side remediation. It does not authorize unrestricted generic action exposure, backend/Fiori deployment, production deployment, or changes to the closed authorization architecture.


## 2026-08-11 — LLM'siz connectivity probe implementation

Kullanıcının dar ilk hedefi doğrultusunda YMINRA'ya LLM ve Fiori olmadan erişimi kontrol eden bir diagnostic probe uygulandı.

Durum: `IMPLEMENTED_NOT_LIVE_VERIFIED`

İzole çalışma alanı:

- Branch: `feature/yminra-connectivity-probe`
- Base: `e1507069448ce8e5d05b2d97283250ff745483ef`
- Canonical main ve SAP sistemi değiştirilmedi.
- Değişiklikler henüz commit/push edilmedi.

Eklenenler:

- `scripts/probe_yminra_odata.py`
- `scripts/__init__.py`
- `tests/sap/test_yminra_connectivity_probe.py`
- `docs/runbooks/YMINRA_ODATA_CONNECTIVITY_SMOKE_TEST.md`
- `docs/reports/2026-08-11-yminra-connectivity-probe.md`

Probe yalnız verified HTTPS ile `$metadata` ve sabit read-only `describe T000` çağrısı yapar. Generic action parametresi, LLM, Fiori, ABAP write veya runtime provider içermez. Kimlik bilgileri yalnız environment variable üzerinden alınır; password CLI argümanı yoktur. TLS verification kapatılamaz. Response default olarak gösterilmez. İki HTTP isteğinin tamamı tek monotonic end-to-end timeout kullanır.

Doğrulama:

- Targeted: `11 passed`.
- Full repository: `1042 passed, 1 skipped`.
- Ruff check: PASS.
- Ruff format check: PASS.
- mypy strict: PASS.
- Git diff check: PASS.
- Skipped test mevcut repository durumunda review kaydı bulunmadığı için beklenen state-conformance skip'idir.

Canlı SAP sonucu henüz üretilmedi. Exact service URL, DEV kullanıcı adı/parolası ve gerekiyorsa güvenilir CA bundle çalışma zamanında sağlanmadan `LIVE_SAP_VERIFIED` denemez. Bu değerler repository veya project memory'ye yazılmamalıdır.

Sonraki en küçük adım: Hasan güvenli terminal oturumunda runbook komutunu environment variables ile çalıştırır ve yalnız redacted JSON sonucunu paylaşır. Başarı ölçütü metadata HTTP 200, operation HTTP 200 ve YMINRA Rc=0'dır.


### Dar kapsam supersession notu

Yukarıdaki eski “IWP-P0-019 sırasında canlı bağlantı yapma” sınırı, kullanıcının daha sonraki açık talimatıyla yalnız LLM'siz read-only connectivity probe için supersede edilmiştir. Authorization implementation, generic action exposure, runtime provider, Fiori deploy ve production deploy yasakları değişmemiştir.

Güncel repository gerçeği: local main e1507069448ce8e5d05b2d97283250ff745483ef ile reconciliation commitlerini içerir; origin/main hâlâ ebe200f068c9538c6ee8309c5bb2b2bdd22c74b2 olduğundan üç local commit henüz push edilmemiştir. Ana çalışma ağacında yalnız dokuz kullanıcı docs/AI_*.md dosyası untracked kalmıştır.


### Probe commit kaydı

İzole feature/yminra-connectivity-probe branch'inde probe dosyaları tek commit olarak kaydedildi:

- Commit: e143497
- Mesaj: feat-sap-yminra-connectivity-probe
- Parent/base: e150706
- Dosya sayısı: 5
- Canonical WSL main'e henüz alınmadı ve remote push yapılmadı.

Branch aynı WSL Git repository'sine kayıtlı olduğundan dosyaları manuel kopyalamak yerine canonical WSL klasöründe `git merge --ff-only feature/yminra-connectivity-probe` kullanılabilir. Bu işlem dokuz untracked AI belgesini stage veya commit etmez.


### Canonical WSL main entegrasyonu doğrulandı

Kullanıcının WSL terminal çıktısıyla doğrulanan durum:

- main fast-forward: e150706 -> e143497
- Yöntem: git merge --ff-only feature/yminra-connectivity-probe
- Probe commit'i canonical local main'e alındı.
- Hedefli test: 11 passed in 0.40s.
- Çalışma ağacında yalnız dokuz docs/AI_*.md dosyası untracked; probe dosyaları tracked ve temiz.
- Remote push henüz yapılmadı.
- Canlı SAP probe henüz çalıştırılmadı.


### Probe URL validation fix

Kullanıcının literal <port> placeholder ile çalıştırması probe içinde unhandled ValueError traceback üretti. Ağ çağrısı yapılmadı. Probe artık malformed veya out-of-range portu güvenli JSON ProbeError yoluna çevirir. Düzeltme feature branch'te 39feef3 commit'i olarak hazırlandı; targeted testler 11 passed, Ruff/format/mypy PASS. Canonical local main henüz e143497 olduğundan 39feef3 için ikinci fast-forward merge gerekir.


### Legacy self-signed DEV TLS compatibility

Live diagnosis: OpenSSL verified the fetched certificate and BestPractice hostname with Verify return code 0, but Python 3.14 default X509_STRICT returned verify code 79, invalid CA certificate. Cause: the self-signed 2023 certificate lacks CA basicConstraints. Certificate fingerprint remains 8A:42:0C:0D:AF:6D:19:FD:AF:96:51:C7:7C:BF:31:6F:3F:ED:B9:65:14:E0:37:56:EF:1B:17:6A:A4:35:26:A7.

Probe now has an explicit DEV-only YMINRA_ALLOW_LEGACY_SELF_SIGNED mode. It requires an explicit CA bundle and removes only ssl.VERIFY_X509_STRICT; ssl.CERT_REQUIRED and hostname verification remain enabled. It is not verify=False and is forbidden for production. Targeted tests: 13 passed; Ruff/format/mypy PASS. Feature branch commits awaiting main fast-forward: 39feef3 URL port validation and 319bd43 legacy self-signed DEV mode.


## 2026-08-11 — LIVE YMINRA connectivity PASS

Kullanıcı tarafından WSL canonical proje terminalinde gerçekleştirilen canlı, LLM'siz probe sonucu:

- Probe tests: 13 passed in 0.16s.
- status: SUCCEEDED
- metadata_http_status: 200
- operation_http_status: 200
- Rc: 0
- Message: empty
- elapsed_ms: 1895
- result_bytes: 3414
- Operation: fixed read-only describe T000
- Transport: verified TLS with explicit pinned DEV certificate bundle, BestPractice hostname and explicit DEV-only legacy self-signed compatibility mode.
- Credentials were environment-only and YMINRA_PASSWORD plus compatibility flag were unset after the test.

Canonical conclusion: From the WSL Monotis environment, without LLM and without Fiori, the YMINRA OData V2 service is reachable and returns a valid Result/Rc/Message response. Network path, TLS trust path, Basic Auth, metadata endpoint, legacy entity-key encoding and describe response parsing are live-verified for this DEV endpoint.

Explicit non-claims: This does not close authorization conformance, organizational scope, generic action governance, Fiori compatibility, performance, production certificate readiness or production deployment. BLK003 connectivity/evidence prerequisite is materially advanced but should not be marked fully closed until sanitized evidence is stored in the repository and the blocker's complete closure criteria are reconciled.
