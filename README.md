# Irradiation Cryostat

EPICS soft IOC deployment for the Irradiation Cryostat, built on
[softioc_toolkit](https://github.com/jdmax/softioc_toolkit) (copied from its `main` branch).
Instrument drivers come from the `devices` submodule,
[epics-device-lib](https://github.com/jdmax/epics-device-lib).

PV prefix: `TGT:IRRAD`

## Setup

```bash
git clone --recurse-submodules https://github.com/jdmax/irrad_epics.git
cd irrad_epics
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

GNU Screen is needed for the IOC manager (`sudo apt install screen`).

## Running

- Configure devices in `settings.yaml` (one top-level key per IOC).
- Run one IOC: `python master_ioc.py -i <name>`
- Run the manager: `./start_ioc_manager.sh`
- Terminal control: `./commander.sh`

Update drivers with `git submodule update --remote devices`.
See the softioc_toolkit README for full documentation.
