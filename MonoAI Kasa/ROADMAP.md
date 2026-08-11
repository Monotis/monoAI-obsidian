# Yol Haritası

## Tamamlanan P0/governance

- [x] Source normalization, Semantic Registry ve bounded SAP planning temeli.
- [x] Generic runtime policy/provenance/audit temeli.
- [x] Authorization-before-semantic-disclosure.
- [x] Typed gateway contract ve Candidate 5 security remediation.
- [x] Candidate 5 bağımsız teknik review: `PASS` — 0/0/0/0.
- [x] Chief governance closure ve BLK025 policy supersession.
- [x] Governance zincirini kanonik `main` dalına fast-forward entegre etmek.
- [x] GitHub push ve default branch sadeleştirmesi.
- [x] Archive branch ve üç P0 milestone tag oluşturmak.

## Hemen şimdi — source-of-truth reconciliation

- [ ] Dört dosyadaki eski “not merged/master unchanged” iddialarını güncel `main = ebe200f` gerçeğiyle düzeltmek.
- [ ] Tarihsel review base `9d2affd`, reviewed candidate `dd1aca6` ve closure identity değerlerini değiştirmemek.
- [ ] Testleri güncel entegrasyon gerçeğine uyarlamak; güvenlik/trust invariantlarını gevşetmemek.
- [ ] Documentation/state-only commit’i `main`e non-force push etmek.
- [ ] IWP-P0-018’i aktif IWP olmaktan çıkaracak SAP/OData successor IWP kararını açık kaydetmek.

## Sonraki — SAP OData ve Fiori

- [ ] SAP OData servis yapısını, metadata ve authorization modelini incelemek.
- [ ] Fiori uygulamasının source konumunu ve beklediği servisleri doğrulamak.
- [ ] OData V2/V4, principal propagation ve capability/scope mapping kararlarını vermek.
- [ ] BLK003 için canlı SAP erişim/client/evidence yolunu sağlamak.
- [ ] Ayrı yetkili IWP ile runtime provider integration yapmak.
- [ ] Fiori deploy işlemini ayrıca yetkilendirilene kadar yapmamak.

## Daha sonra

- [ ] PostgreSQL canonical persistence.
- [ ] Gerektiğinde Qdrant/Redis.
- [ ] Gate-1 sonrasında SAP AI Core.
- [ ] Gate-2 sonrasında Joule.
- [ ] Gerçek QUICK/FAST/DEEP ve CERT-300 ölçümleri.


## 2026-08-11 — YMINRA intake güncellemesi

- [x] Kullanıcıdan YMINRA OData V2 servis devir özetini almak ve provenance ile kaydetmek.
- [ ] Önce mevcut source-of-truth reconciliation değişikliklerini ayrı commit/push ile tamamlamak.
- [ ] IWP-P0-019 kapsamında gerçek metadata/entity/action kanıtlarını incelemek; kullanıcı iddialarını bağımsız doğrulama olmadan repo gerçeği saymamak.
- [ ] YMINRA action yüzeyini risk sınıflarına ayırmak; Monotis runtime için yalnız güvenli read-only provider adaylarını belirlemek.
- [ ] Canonical capability/action/scope/Rc eşleme karar paketini hazırlamak.
- [ ] Fiori uygulamasının source konumunu ve beklediği servisleri doğrulamak.
- [ ] G1-ODATA-06 SAP güvenlik containment ve G1-ODATA-08 backend adapter çalışmalarını ayrı yetkili IWP'lerle yürütmek.
- [ ] Fiori ve production deploy işlemlerini ayrıca yetkilendirilene kadar yapmamak.


## 2026-08-11 — Connectivity probe ilerlemesi

- [x] LLM'siz, read-only YMINRA metadata + describe T000 connectivity probe'unu izole dalda uygulamak.
- [x] Credential redaction, verified TLS, response bound ve tek monotonic end-to-end timeout testlerini eklemek.
- [x] Full repository doğrulamasını tamamlamak: 1042 passed, 1 skipped; Ruff/format/mypy PASS.
- [ ] Probe'u gerçek DEV endpoint ve out-of-repo credentials/CA ile çalıştırıp redacted sonucu kaydetmek.
- [ ] Canlı başarıdan sonra Fiori'nin servis beklentilerini ayrı incelemek; deploy etmemek.


## 2026-08-11 — Canlı OData bağlantı kilometre taşı

- [x] WSL Monotis ortamından YMINRA metadata endpointine verified TLS ile ulaşmak: HTTP 200.
- [x] LLM'siz fixed describe T000 çağrısından HTTP 200 ve Rc=0 almak.
- [x] Environment-only credential kullanımını ve test sonrası secret cleanup'ı doğrulamak.
- [ ] Sanitized canlı çıktıyı repository evidence artefaktına bağlamak ve BLK003 closure kriterlerini uzlaştırmak.
- [ ] Sonraki ayrı incrementte thin backend adapter hazırlamak; Fiori deploy etmemek.
