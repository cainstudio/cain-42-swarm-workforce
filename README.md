# Governed swarm and workforce fabric

**CAIN-42 is an AGI–RSI superorganism on a Byzantine trust fabric. It doesn't read prompts; it gates actions.**
Main repo: [CAIN-42-Superorganism](https://github.com/cainstudio/CAIN-42-Superorganism) · **AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

Distributed, governed agent workforces: signed identities, attenuated grants, per-operation tickets, a kill switch and independent verification. Folders: `evolution-77-swarm-fabric`, `evolution-81-governed-workforce`, `evolution-81-sovereign-workforce`.

The bundles are self-signed. They are not a production deployment, and the workers are deterministic processes, not LLM agents. Development private keys were removed before publication (see `SECRETS_REMOVED.md`).


## Verify, don't trust

Each folder under `evidence/` ships its own standalone verifier (`verify_*.py`, or `verify_*.py.txt` to rename). These need only the standard library plus `pip install cryptography` and import no CAIN code. Pin keys from the issuer, not from the bundle.

## Not claimed

These are evidence and verifiers, not the implementation, which is FIRME AI CORPORATION IP. The work was done by the same team that wrote the code. There has been **no third-party audit and no external reviewer yet**. Validators are vendor-operated in one administrative domain. Read each folder's README and limitations before quoting.
