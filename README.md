# Irradiation Cryostat EPICS IOCs

EPICS soft IOCs for the irradiation cryostat, run with
[softioc_toolkit](https://github.com/jdmax/softioc_toolkit), which is mounted
at `core/` as a git submodule. PV prefix: `TGT:IRRAD`.

## Setup

```bash
git clone --recurse-submodules https://github.com/jdmax/irrad_epics.git
cd irrad_epics
python -m venv venv
source venv/bin/activate
pip install -r core/requirements.txt
sudo apt install screen          # needed by the IOC manager and Commander
```

## Running

Run everything from this folder.

| Command | What it does |
|---|---|
| `python core/master_ioc.py -i <name>` | Run one IOC in the foreground |
| `./start_ioc_manager.sh` | Start the IOC manager in a screen session |
| `./commander.sh` | Terminal UI to start, stop and watch the IOCs |

IOCs are defined in `settings.yaml`, one top-level key each. Example entries
for every driver are in `core/devices/instruments/examples/`.

## Updating the toolkit

```bash
git submodule update --remote core
git add core
git commit -m "Update softioc_toolkit"
```

On another machine, pull with `git pull --recurse-submodules`.
