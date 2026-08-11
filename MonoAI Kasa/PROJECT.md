# monotis

## Amaç

Monotis kod tabanının repository ile doğrulanmış kalıcı proje bağlamını, gerçek geliştirme durumunu ve agent devir bilgisini saklamak.

## Yetkili kaynaklar

- Kanonik repository: `/home/hasan/monoai/Monotis_Hasan_Developer_Handoff_v7`
- Kanonik entegrasyon dalı: `main`
- Private GitHub repository: `https://github.com/Monotis/monoAI`
- Kaynak kod, testler, accepted ADR’ler, Git geçmişi, checkpoint ve stage-gate dosyaları bu notlardan üstündür.
- Sohbet bilgisi repository veya yeniden çalıştırılmış testlerle doğrulanmadıkça authoritative değildir.

## Ürün vizyonu

Monotis; iş dilini governed Semantic Registry ile çözen, bounded SAP read planlayan, capability/scope kontrollerini uygulayan, protocol-independent SAP boundary üzerinden çalışan ve provenance/audit üreten generic enterprise AI runtime’dır. SAP modülü, tablo veya iş nesnesi başına ayrı provider/tool üretmemelidir.

Zorunlu sıra: `DIRECT_SAP_NATIVE → SAP_AI_CORE → JOULE`.

## Doğrulanmış P0 durumu

- `main` local ve remote HEAD: `ebe200f068c9538c6ee8309c5bb2b2bdd22c74b2`.
- IWP-P0-013: `IMPLEMENTED`.
- IWP-P0-018: `IMPLEMENTED`, external Codex review `PASS`, Chief closure `PASS`.
- BLK025: `RESOLVED / SUPERSEDED_BY_POLICY_DECISION`.
- BLK003: `OPEN` — canlı SAP erişimi/evidence yok.
- BLK012: `OPEN` — trusted signing key/trust anchors yok.
- Final gates: `1025 passed`; Ruff/format/mypy temiz.
- Candidate 6 açılmadı.

## GitHub yapısı

Remote branchler:

- `main` → `ebe200f068c9538c6ee8309c5bb2b2bdd22c74b2` (default)
- `archive/p0-gateway-contract-freeze-draft` → `1f10c85b40b18803b49cd77978411ca013faf498`

Milestone tagleri:

- `milestone/p0-bootstrap` → `60181e2864f45a4cdf168bc02e52ddc09db59b62`
- `milestone/p0-gateway-contract-freeze-draft` → `1f10c85b40b18803b49cd77978411ca013faf498`
- `milestone/p0-governance-closed` → `ebe200f068c9538c6ee8309c5bb2b2bdd22c74b2`

## Açık source-of-truth düzeltmesi

Repository artık `main` üzerinde Candidate 5/governance closure zincirini içeriyor. Buna rağmen aşağıdaki dosyalarda “Candidate 5 master’a merge edilmedi / master 9d2affd’de değişmedi” iddiaları kaldı:

- `.monotis/state.json`
- `.monotis/checkpoints/IWP-P0-018.json`
- `docs/iwp/IWP-P0-018.md`
- `.monotis/next_action.md`

Bu iddialar tarihsel review base olan `9d2affd` değerini değiştirmez; yalnız güncel integration gerçeği `main = ebe200f` olarak düzeltilmelidir. SAP/OData fazı başlamadan önce state/documentation-only commit gerekir.

## Mimari temel

- Gateway request: `Action + Data`; response: `Result + Rc + Message`.
- Action: `<domain>.<object>.<verb>.v<major>`.
- SAP authorization source of truth’tur.
- İkinci SAP/PFCG authorization engine, per-row lookup, PFCG simulator veya ikinci SAP call yoktur.
- PostgreSQL canonical store hedefidir; `JsonFileStore` geçicidir.
- Gate-1 `NOT_STARTED`; SAP AI Core ve Joule kilitlidir.

## Fiori durumu

Kullanıcı bildirimi: Fiori uygulaması hazır fakat deploy edilmemiştir. Kaynak konumu, beklediği OData servisleri ve deploy yapılandırması henüz repository ile doğrulanmamıştır.
