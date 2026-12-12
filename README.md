# SecureOTA-IoT: Secure Firmware Update Mechanism for IoT Devices

A working reference implementation of a secure OTA chain (Python 3.10+, `cryptography` / OpenSSL only):

| Module | Purpose |
|---|---|
| `secureota/crypto.py` | ECDSA-P256 / RSA-2048 / RSA-4096 signing, SHA-256, encrypted key storage |
| `secureota/image.py` | Signed image format (header + payload + signature), `verify()` trust anchor |
| `secureota/bootloader.py` | MCUboot-style secure bootloader: verify, swap, trial boot, revert, anti-rollback, recovery |
| `secureota/delta.py` | Block-based delta updates (bound to base/result by SHA-256) |
| `secureota/server.py` | HTTPS (TLS>=1.2) + mutual TLS update server, RBAC, approval, scheduling, override, audit, notifications |
| `secureota/device.py` | Device agent: mTLS client, pre/post-install verification, health-check confirm / auto-revert |
| `secureota/audit.py`, `rbac.py`, `pki.py` | Hash-chained audit log, role matrix, private CA / certificates |
| `secureota/otactl.py` | Operator CLI: keygen, sign, publish, approve, schedule, override, status, audit, notifications |
| `tests/run_tests.py` | 32-test validation lab (tampered / forged / corrupted / old firmware, TLS, RBAC, audit, delta) |

## Run
```
pip install cryptography pillow      # pillow only for screenshots
python tests/run_tests.py            # full lab, prints PASS/FAIL, writes results/results.json
python tests/make_screens.py         # renders terminal screenshots from results/test_output.txt
```
## Operator CLI (against a running server)
```
export OTA_KEY_PASSPHRASE=...; export OTA_TOKEN=...; export OTA_CA=pki/ca.crt
python -m secureota.otactl keygen --alg ecdsa-p256 --out keys/release
python -m secureota.otactl sign fw.bin fw.signed --key keys/release.key --version 1.1.0 --counter 2
python -m secureota.otactl publish fw.signed ; python -m secureota.otactl approve 1.1.0
python -m secureota.otactl schedule 1.1.0 --in-seconds 3600 ; python -m secureota.otactl override 1.1.0 deploy_now
python -m secureota.otactl status ; python -m secureota.otactl audit
```
## Production mapping
Bootloader -> MCUboot / U-Boot verified boot; keys -> HashiCorp Vault Transit / HSM; server -> Mender or Eclipse hawkBit;
audit.jsonl -> Filebeat -> ELK. Lab-only passphrases and tokens must never be reused in production.
