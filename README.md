# ism

The SMS text over an ISM radio link, the signalling staying on IP (--payload-ism).

A **logical module** of the GSM bench ([osmo-operator](https://github.com/bbaranoff/osmo-operator)), taken out of it for the
migration to independent modules ([osmo-ppa/operator-full/MIGRATION.md](https://github.com/bbaranoff/osmo-ppa/blob/main/operator-full/MIGRATION.md)).
One module per function of the bench; each configuration and each script lives in the module of its function.

Made of: module ISM série (433/868/915 MHz, 2,4 GHz).

## State

**First step of the split: the files, as they are.** Copied unchanged from osmo-operator at commit `ac030f6`
(2026-12-04), at the same paths. Nothing is rewired yet: the scripts still expect the osmo-operator tree
(`/opt/GSM/osmo-operator`, its `lib/`, its `configs/`), there is no `debian/` and no package. osmo-operator itself
is untouched and remains the reference until the module is packaged and in `osmo-operator-full`.

To do: paths and dependencies on the other modules, `debian/` (arch all, `/opt/GSM/ism`), `make deb`, the PPA.

## Files (3)

| file | from osmo-operator |
|---|---|
| `network/setup-payload-ism.sh` | same path |
| `scripts/ism_payload.py` | same path |
| `wiki/Payload-ISM.md` | same path |

## Licence

GNU GPL version 3 or later, as osmo-operator (`LICENSE`).
