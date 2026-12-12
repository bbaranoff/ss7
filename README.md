# ss7

Several operators: the SS7 interconnection and its console.

A **logical module** of the GSM bench ([osmo-operator](https://github.com/bbaranoff/osmo-operator)), taken out of it for the
migration to independent modules ([osmo-ppa/operator-full/MIGRATION.md](https://github.com/bbaranoff/osmo-ppa/blob/main/operator-full/MIGRATION.md)).
One module per function of the bench; each configuration and each script lives in the module of its function.

Made of: osmo-stp, console SS7.

## Install

The package `osmo-banc-ss7` puts this tree, as it is, into **`/opt/GSM/ss7`** (the name of the module, as every
module of the bench: `/opt/GSM/operator`, `/opt/GSM/pbx`, ...).

```sh
sudo apt install -y dpkg-dev debhelper
make deb                       # dist/osmo-banc-ss7_*.deb
sudo apt install ./dist/osmo-banc-ss7_*.deb
```

From the [build](https://github.com/bbaranoff/build) module, for all the modules at once: `modules-install deb` (ready-made
packages) or `modules-install source` (clones each module and builds its package here, as the PPA would).

## State

**First step of the split: the files, as they are, and their package.** Copied unchanged from osmo-operator at
commit `ac030f6` (2026-12-04), at the same paths under the module. **Nothing is rewired yet**: the scripts still
expect the osmo-operator tree (`/opt/GSM/osmo-operator`, its `lib/`, its `configs/`); the package only declares
`bash` and `python3` as dependencies. osmo-operator itself is untouched and remains the reference until the
module runs from `/opt/GSM/ss7` and is in `osmo-operator-full`.

To do: paths and dependencies on the other modules, real `Depends`, commands in `/usr/bin`, the PPA.

## Files (40)

| file | in osmo-operator |
|---|---|
| `Dockerfile.stp` | same path |
| `LICENSE` | same path |
| `README.md` | same path |
| `checks/diag-interstp.sh` | same path |
| `checks/diag-stp-operator.sh` | same path |
| `checks/ss7_check.sh` | same path |
| `checks/wan_ss7_check.sh` | same path |
| `checks/_mode.sh` | same path (added 2026-12-12: osmo-gtk runs it; `_mode.sh` also looked for in `/opt/GSM/ss7/checks`) |
| `checks/annuaire.sh` | same path (added 2026-12-12: osmo-gtk runs it; `_mode.sh` also looked for in `/opt/GSM/ss7/checks`) |
| `checks/check_all.sh` | same path (added 2026-12-12: osmo-gtk runs it; `_mode.sh` also looked for in `/opt/GSM/ss7/checks`) |
| `checks/global_check.sh` | same path (added 2026-12-12: osmo-gtk runs it; `_mode.sh` also looked for in `/opt/GSM/ss7/checks`) |
| `checks/operator_summary.sh` | same path (added 2026-12-12: osmo-gtk runs it; `_mode.sh` also looked for in `/opt/GSM/ss7/checks`) |
| `checks/vty-debug-dump.sh` | same path (added 2026-12-12: osmo-gtk runs it; `_mode.sh` also looked for in `/opt/GSM/ss7/checks`) |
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
