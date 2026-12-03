# Key material removed before commit

The following development-only files were deleted so the repository contains no private keys:

- `work/identities.json` — Ed25519 seeds for the specialist/workforce identities
- `work/keyring.json` and `work/memory.db` — AES-256-GCM keyring and the encrypted memory database
- `endurance/ids.json` — endurance agent key
- `control/operator-identities.json` — kill-switch operator key

Public keys remain embedded in signed records and the evidence bundle. Re-running any runner
regenerates fresh development identities; nothing in the committed evidence depends on the
deleted private keys. No production or customer key was ever present in this directory.
