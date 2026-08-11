# Session yminra-legacy-self-signed-tls-mode-ready-20260811

- Agent: `codex-root`
- Timestamp: `2026-08-11T17:10:28Z`

## Summary

YMINRA TLS failure conclusively diagnosed as Python X509_STRICT rejecting the legacy self-signed certificate's missing CA basicConstraints. A DEV-only explicit compatibility mode was implemented that keeps the pinned CA bundle, CERT_REQUIRED and BestPractice hostname verification, removing only X509_STRICT.

## Completed

- OpenSSL endpoint verification: OK, peername BestPractice, TLSv1.2.
- Python diagnosis: verify code 79, invalid CA certificate.
- YMINRA_ALLOW_LEGACY_SELF_SIGNED explicit mode implemented and documented.
- Feature commits 39feef3 and 319bd43 prepared.

## Files changed

- YMINRA_ODATA_HANDOFF.md

## Verification

- Targeted pytest: 13 passed.
- Ruff/format/mypy: PASS.
- Git staged diff check: PASS.
- Python manual TLS test with only X509_STRICT removed: PYTHON_TLS_OK, TLSv1.2.

## Decisions

- No verify=False or arbitrary certificate acceptance.
- Legacy mode requires explicit CA bundle and is DEV-only.
- CERT_REQUIRED and hostname verification remain enabled.

## Pending approvals

- Feature branch'in WSL main'e fast-forward edilmesi.
- User terminalinde YMINRA_ALLOW_LEGACY_SELF_SIGNED=1 ile canlı probe.

## Blockers

- Canonical local main henüz 39feef3 ve 319bd43 commitlerini içermiyor.
- Production için proper SAN/basicConstraints içeren BASIS-managed certificate gereklidir.

## Next steps

- git merge --ff-only feature/yminra-connectivity-probe.
- export YMINRA_ALLOW_LEGACY_SELF_SIGNED=1.
- Probe'u mevcut CA bundle, BestPractice URL ve credentials ile çalıştır.
