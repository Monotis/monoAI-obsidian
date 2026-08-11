# Kararlar

Yalnız repository’de kayıtlı kararlar listelenir. Aday dal kararları master gerçeğinden ayrılır.

## Master üzerinde kabul edilmiş

- Teslim sırası: `DIRECT_SAP_NATIVE → SAP_AI_CORE → JOULE`.
- Master accepted ADR listesi: `ADR-P0-001`–`ADR-P0-015`.
- ADR-P0-015 gateway zarfı: istek `Action + Data`; yanıt `Result + Rc + Message`.
- Action grammar: `<domain>.<object>.<verb>.v<major>`.
- Fiziksel SAP adları dış capability contract’a çıkmaz; descriptor’lar canonical field identifier kullanır.
- Validation ve authorization provider invocation öncesindedir; caller Data içindeki physical selector ve trusted scope member reddedilir; clamp veya sessiz intersection yapılmaz.
- Unknown, inactive ve invisible Action’lar ayırt edilemez; denial schema/operator/SAP object/row count/technical message sızdırmaz.
- SAP tablo, modül veya iş nesnesi başına provider/tool/module yoktur.
- Semantic Registry canonical field control plane’idir; source/provider mapping ayrı iç katmandır.
- PostgreSQL canonical architecture; `JsonFileStore` geçici implementation’dır.
- ADR-P0-012 uyarınca candidate repository kendisini certify edemez; dış insan güvenlik incelemesi ve human closure gerekir.
- Fixture testleri ve yeşil gate’ler canlı SAP evidence veya review `PASS` değildir.

## Aday dallarda bulunan, master’da aktif olmayan

- `ADR-P0-016`, `ADR-P0-017` ve `ADR-P0-018` Candidate 4’te bulunur.
- `ADR-P0-019` Candidate 5’te bulunur ve provider-enforcement evidence kabulünü kapalı şema, repository-içi dosya, digest ve kayıt bağlarıyla sınırlar.
- Bu ADR’ler review ve human closure tamamlanıp bilinçli integration yapılmadan master kararı sayılmaz.

Hedeflenen kısıtlar:

- Effective scope, authorized/requested intersection’ıdır; `NE` authorized set içinde complement’tir; çözümlenemeyen range fail closed olur.
- Timeout gerçek monotonic clock ile ölçülür.
- SAP authorization source of truth’tur; gateway authorization-first gate ve önceden hesaplanan scope ile düşük maliyetli post-return assertion uygular.
- Per-row SAP/PFCG lookup, ikinci authorization engine, PFCG simulator veya ikinci retrieval call yoktur.
- Tek scope-dışı satır bütün sonucu LLM context öncesinde reddettirir.
- SAP-native provider sonucu re-verifiable scope alanı taşımıyorsa yalnız doğrulanmış provider-enforcement contract/evidence’e güvenilir; bilinmeyen enforcement fail closed olur.

## Ertelenmiş veya çözülmemiş

- OData V2/V4.
- Production numeric limitler ve continuation token.
- Canlı SAP, ABAP/SEGW/RAP ve gerçek authorization validation.
- PostgreSQL/Qdrant/Redis production altyapısı.
- vLLM/KServe, GPU sizing ve CERT-300.
- Gate’ler kapanana kadar SAP AI Core ve Joule.

## Tarihsel blocking implementation bulgusu

Candidate 4, unrelated absolute host path ve nonexistent ADR identifier’ını provider evidence olarak kabul ediyordu. Candidate 5 bu kusuru teknik olarak kapattı. Bu kapanış Candidate 5’i master kararı veya governance `PASS` yapmaz; kalan MEDIUM belge düzeltmesi ve BLK025 ayrı tutulur.

## Kalıcı hafıza kararları

- Master kanonik entegrasyon gerçeğidir; Candidate 5 aktif değildir.
- Candidates 1–4 değiştirilmeden korunur; Candidate 5 üzerinde yalnız yetkili düzeltme yapılır.
- Candidate 5 terminal teknik inceleme ve governance closure olmadan `PASS`/complete sayılamaz.
- Açıklama dili Türkçedir.
- `PASS`, `NOT_REVIEWED`, `PROVIDER_ENFORCED`, branch/path/schema alanları ve komutlar gibi teknik sabitler çevrilmez.
- Append-only session kayıtları geriye dönük değiştirilmez; gerektiğinde ayrı Türkçe karşılık oluşturulur.
- Project-memory tüm kaynak dosyaların kopyası değil, repository’ye bağlı doğrulanmış ve sürdürülebilir proje bağlamıdır.

## 2026-08-11T11:21:25Z — codex-root

Session: [[MonoAI Kasa/sessions/candidate5-independent-review-20260811.md]]

- Candidate 4 BLOCKING güvenlik bulgusu Candidate 5 ile teknik olarak kapanmıştır.
- Terminal sonuç henüz PASS değildir: 0 BLOCKING, 0 HIGH, 1 MEDIUM belge/evidence tutarsızlığı vardır.
- Candidate 6 açılmayacaktır; kalan düzeltme aynı Candidate 5 dalında belge-only commit olarak yapılacaktır.
- Yeni authorization mimarisi veya runtime değişikliği yapılmayacaktır.
- BLK025 harici insan incelemesi gereksinimi teknik düzeltmeden ayrı bir governance kararı olarak açık kalacaktır.

## 2026-08-11T12:12:26Z — codex-root

Session: [[MonoAI Kasa/sessions/candidate5-terminal-technical-pass-20260811.md]]

- Candidate 5 terminal Codex teknik verdict: PASS; 0 BLOCKING, 0 HIGH, 0 MEDIUM, 0 LOW.
- Candidate 6 açılmayacaktır.
- Candidate 5 henüz master’a merge edilmeyecek veya active contract ilan edilmeyecektir.
- BLK025 human review/human closure şartı Codex teknik PASS’inden ayrı açık governance kararıdır.
- SAP OData bilgisi bir sonraki ürün entegrasyon girdisidir; kaynak geliştirme bu turda yapılmamıştır.

## 2026-08-11T12:32:05Z — codex-root

Session: [[MonoAI Kasa/sessions/chief-approval-blk025-policy-supersession-20260811.md]]

- Zone C repository ve candidate author kendi çalışmasına authoritative PASS üretemez.
- Zone R dış incelemecisinin mutlaka insan olması şartı supersede edilecek; bağımsız dış Codex/AI veya insan reviewer kabul edilebilir.
- Zone H kapanışı insan/Chief kararı olarak kalır; Chief Candidate 5 teknik PASS sonucunu kabul etmiştir.
- BLK025 kapatılırken geçmişte human review yapılmış gibi sahte claim yazılmayacak; status RESOLVED_AS_SUPERSEDED/RISK_ACCEPTED anlamıyla mevcut vocabulary kullanılarak kaydedilecek.
- BLK003 ve BLK012 açık kalır; Candidate 5 closure bunları kapatmaz.
- Merge, push, runtime/SAP implementation ve Candidate 6 yetkili değildir.

## 2026-08-11T13:35:45Z — codex-root

Session: [[MonoAI Kasa/sessions/governance-local-integration-push-pending-20260811.md]]

- Governance closure is locally integrated on master.
- No force push will be used.
- Remote ownership/trust must be explicitly confirmed before full repository history egress.
- Untracked AI-governance documents are not part of the verified governance chain and require separate review.
- Fiori application readiness is user-reported; deploy is not authorized and not performed.
- Next product focus is SAP OData/Fiori mapping after push confirmation.

## 2026-08-11T13:55:38Z — codex-root

Session: [[MonoAI Kasa/sessions/github-p0-push-verified-stale-state-found-20260811.md]]

- GitHub push ve branch sadeleştirme başarılı kabul edildi.
- Kanonik branch adı artık main’dir; master adı kullanılmamalıdır.
- P0 governance policy ve teknik review kapanışı tamamlandı.
- Stale source-of-truth kayıtları SAP/OData successor başlamadan önce düzeltilmelidir.
- Review base 9d2affd ve reviewed candidate dd1aca tarihsel kimlik olarak korunacaktır; yalnız güncel landing gerçeği düzeltilecektir.
- Fiori hazır fakat deploy edilmemiştir; deploy bu görev kapsamında değildir.

## 2026-08-11T15:04:47Z — codex-root

Session: [[MonoAI Kasa/sessions/yminra-odata-intake-and-safe-start-20260811.md]]

- Repository/source-of-truth ile çelişen eski generic-engine override iddiası authoritative değildir.
- YMINRA dış Monotis sözleşmesi değil, güvenlik kapısından sonra kullanılabilecek fiziksel DEV provider adayıdır.
- İlk Monotis entegrasyon kapsamı read-only ve semantic capability kontrollü olacaktır; DDIC write/delete, enhancement, insert ve ham physical selector yüzeyi runtime'a açılmayacaktır.
- Canonical sözleşme Data/Result taşımasını body ile sınırlar; legacy GET entity-key şekli doğrudan kullanılmayacaktır.
- Önce mevcut reconciliation ayrı commit/push ile tamamlanacak, ardından IWP-P0-019 no-code intake yürütülecektir.

## 2026-08-11T15:21:40Z — codex-root

Session: [[MonoAI Kasa/sessions/yminra-authorization-architecture-clarified-20260811.md]]

- Authorization mimarisi yeniden tasarlanmayacak.
- Authorization snapshot/graph grant authority değildir ve SAP runtime DENY'yi override edemez.
- LLM technical action seçmez; yalnız bounded semantic capability seçer.
- Generic motor normal kullanıcıya unrestricted açılmaz; yalnız bounded veya privileged capability üzerinden erişilebilir.
- YMINRA incelemesi implementation conformance/evidence incelemesidir.

## 2026-08-11T16:04:19Z — codex-root

Session: [[MonoAI Kasa/sessions/yminra-sap-authorization-conformance-authorized-20260811.md]]

- Authorization architecture remains closed.
- Only evidence-driven missing SAP-side controls may be implemented.
- Generic technical actions may remain internal but cannot be externally reachable outside governed semantic or privileged capabilities.
- SAP remains final runtime authorization authority.

## 2026-08-11T16:38:15Z — codex-root

Session: [[MonoAI Kasa/sessions/yminra-llm-free-connectivity-probe-implemented-20260811.md]]

- Bu ilk adım authorization conformance veya runtime provider değildir; yalnız connectivity smoke testtir.
- Probe generic action kabul etmez ve yalnız fixed read-only describe çağırır.
- TLS doğrulaması kapatılamaz ve sırlar repository/project-memory içinde tutulmaz.
- Eski no-live-call sınırı yalnız bu dar read-only probe için kullanıcı tarafından supersede edilmiştir; deploy ve runtime yasakları sürer.
- LIVE_SAP_VERIFIED ancak gerçek HTTP 200/200 ve Rc=0 redacted kanıtıyla söylenebilir.

## 2026-08-11T16:44:49Z — codex-root

Session: [[MonoAI Kasa/sessions/yminra-probe-feature-commit-prepared-20260811.md]]

- Manuel dosya kopyalama yerine aynı repository içindeki fast-forward merge kullanılacak.
- Önerilen komut: git merge --ff-only feature/yminra-connectivity-probe.

## 2026-08-11T16:48:23Z — codex-root

Session: [[MonoAI Kasa/sessions/yminra-probe-merged-to-local-main-20260811.md]]

- Probe artık canonical local main'in parçasıdır.
- Canlı sonuç alınmadan remote push yapılmayacaktır.

## 2026-08-11T16:53:49Z — codex-root

Session: [[MonoAI Kasa/sessions/yminra-probe-port-validation-fix-20260811.md]]

- Placeholder kaynaklı yapılandırma hataları traceback değil redacted JSON failure üretmelidir.

## 2026-08-11T17:10:28Z — codex-root

Session: [[MonoAI Kasa/sessions/yminra-legacy-self-signed-tls-mode-ready-20260811.md]]

- No verify=False or arbitrary certificate acceptance.
- Legacy mode requires explicit CA bundle and is DEV-only.
- CERT_REQUIRED and hostname verification remain enabled.

## 2026-08-11T17:15:11Z — codex-root

Session: [[MonoAI Kasa/sessions/yminra-live-connectivity-pass-20260811.md]]

- YMINRA DEV OData bağlantı yolu LIVE verified olarak kabul edilir.
- Bu sonuç yalnız connectivity/read-only describe için geçerlidir.
- Authorization conformance, organizational scope, Fiori compatibility ve production readiness henüz doğrulanmış değildir.
- BLK003 tamamen kapatılmayacak; sanitized repo evidence ve tam closure reconciliation bekler.
