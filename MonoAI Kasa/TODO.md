# Yapılacaklar

## Acil — entegrasyon gerçeğini kaydet

- [ ] `.monotis/state.json` güncel main/integration gerçeğini yazsın.
- [ ] `.monotis/checkpoints/IWP-P0-018.json` closure-at-time ile post-closure integration gerçeğini ayırsın.
- [ ] `docs/iwp/IWP-P0-018.md` “not merged” iddialarını tarihsel olarak işaretleyip güncel landing kaydı eklesin.
- [ ] `.monotis/next_action.md` artık merge beklemesin; SAP/OData hazırlığına yönelsin.
- [ ] `test_the_closure_is_not_recorded_as_a_merge` testi, closure’ın merge olmadığı invariantını korurken daha sonra gerçekleşen fast-forward landing’i reddetmesin.
- [ ] Yeni Candidate açma; runtime/contract/security logic değiştirme.
- [ ] Full gates sonrası documentation/state-only commit’i `main`e push et.

## SAP ve Fiori

- [ ] Kullanıcıdan SAP OData servis bilgilerini ve metadata örneklerini al.
- [ ] Fiori uygulamasının repository/dizin/paket konumunu al.
- [ ] Fiori’nin kullandığı entity set, action/function import ve auth beklentilerini çıkar.
- [ ] Deploy yapma; önce contract ve bağlantı planını doğrula.

## Ayrı değerlendirme

- [ ] Dokuz untracked `docs/AI_*.md` dosyasını içerik ve canonical architecture ile karşılaştır.
- [ ] Doğrulanmadan commit etme.


## 2026-08-11 — Güncel SAP/OData görevleri

- [x] YMINRA OData servis devir bilgisini al ve hassas endpoint/kimlik bilgilerini hafızaya kaydetmeden provenance ile belgele.
- [ ] Mevcut reconciliation değişikliklerini test et, ayrı commit et ve main'e non-force push et.
- [ ] Temiz main üzerinde IWP-P0-019 no-code intake/planlama çalışmasını tamamla.
- [ ] Gerçek `$metadata` ve action kanıtlarını repository artefaktı olarak doğrula.
- [ ] Eski generic-engine override iddiasını authoritative sayma; canonical repository sözleşmesini uygula.
- [ ] Ham DDIC yazma/silme, enhancement, insert ve fiziksel selector yüzeylerini Monotis runtime'a açma.
- [ ] Fiori uygulamasının repository/dizin/paket konumunu ve servis beklentilerini al.
- [ ] Deploy veya canlı bağlantı yapma; önce güvenlik ve contract karar paketini onaylat.


## 2026-08-11 — En küçük canlı bağlantı adımı

- [x] İzole feature/yminra-connectivity-probe dalında LLM'siz bağlantı aracını ve 11 birim testini oluştur.
- [x] Full repository testlerini ve statik kontrolleri geçir.
- [ ] Endpoint, username, password ve gerekiyorsa CA bundle'ı yalnız yerel terminal environment variables olarak ayarla.
- [ ] python scripts/probe_yminra_odata.py çalıştır.
- [ ] Yalnız redacted JSON sonucu paylaş; credential, Authorization header, cookie veya sertifika private key paylaşma.
- [ ] metadata_http_status=200, operation_http_status=200, rc=0 görülmeden canlı bağlantıyı başarılı sayma.


> Supersession: Yukarıdaki “Deploy veya canlı bağlantı yapma” satırı, sonraki kullanıcı kararıyla yalnız read-only LLM'siz probe için geçersiz kılındı. Deploy ve runtime entegrasyonu hâlâ yetkili değildir. Reconciliation local main'de tamamlandı; origin/main push'u bekliyor.


## 2026-08-11 — Connectivity PASS sonrası

- [x] metadata_http_status=200, operation_http_status=200 ve rc=0 canlı sonucunu elde et.
- [x] Parola ve legacy compatibility flag'ini test sonrasında unset et.
- [ ] Sanitized JSON sonucu IWP-P0-019 repository evidence kaydına al; secret/endpoint/fingerprint dışı hassas bilgi ekleme.
- [ ] BLK003'ün yalnız connectivity kısmını kanıtlanmış say; authorization/Fiori/production kapsamlarını kapatma.
- [ ] Thin backend adapter kapsamını ayrı yetkili adım olarak belirle.
