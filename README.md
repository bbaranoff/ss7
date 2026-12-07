# ss7

Several operators: the SS7 interconnection and its console.

A **logical module** of the GSM bench ([osmo-operator](https://github.com/bbaranoff/osmo-operator)), taken out of it for the
migration to independent modules ([osmo-ppa/operator-full/MIGRATION.md](https://github.com/bbaranoff/osmo-ppa/blob/main/operator-full/MIGRATION.md)).
One module per function of the bench; each configuration and each script lives in the module of its function.

Made of: osmo-stp, console SS7.

## State

**First step of the split: the files, as they are.** Copied unchanged from osmo-operator at commit `ac030f6`
(2026-12-04), at the same paths. Nothing is rewired yet: the scripts still expect the osmo-operator tree
(`/opt/GSM/osmo-operator`, its `lib/`, its `configs/`), there is no `debian/` and no package. osmo-operator itself
is untouched and remains the reference until the module is packaged and in `osmo-operator-full`.

To do: paths and dependencies on the other modules, `debian/` (arch all, `/opt/GSM/ss7`), `make deb`, the PPA.

## Files (32)

| file | from osmo-operator |
|---|---|
| `Dockerfile.stp` | same path |
| `checks/diag-interstp.sh` | same path |
| `checks/diag-stp-operator.sh` | same path |
| `checks/ss7_check.sh` | same path |
| `checks/wan_ss7_check.sh` | same path |
| `data/desktop/osmo-multi.desktop` | same path |
| `data/osmo-multi.svg` | same path |
| `doc/README-ss7.md` | same path |
| `helpers/create_interop.sh` | same path |
| `launch/start-interstp.sh` | same path |
| `launch/start-multi.sh` | same path |
| `navigation/QUICKSTART.md` | same path |
| `navigation/STATUS.md` | same path |
| `navigation/__init__.py` | same path |
| `navigation/ber.py` | same path |
| `navigation/diagram.py` | same path |
| `navigation/m3ua.py` | same path |
| `navigation/mapops.py` | same path |
| `navigation/quickcmd.py` | same path |
| `navigation/responder.py` | same path |
| `navigation/sccp.py` | same path |
| `navigation/ss7-console.py` | same path |
| `navigation/ss7-diag.py` | same path |
| `navigation/ss7.py` | same path |
| `navigation/tcap.py` | same path |
| `navigation/test-console.sh` | same path |
| `navigation/topo.py` | same path |
| `navigation/tui.py` | same path |
| `navigation/vty.py` | same path |
| `services/osmo-multi.service` | same path |
| `set_stp_ip.sh` | same path |
| `ss7-console.py` | same path |

## Licence

GNU GPL version 3 or later, as osmo-operator (`LICENSE`).
