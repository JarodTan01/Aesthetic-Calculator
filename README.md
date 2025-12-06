# Install and Run

Use these steps to set up and launch the Aesthetic Calculator locally.

## Prerequisites
- Python 3.10+ installed
- `pip` available

## Avoid system-wide installs (PEP 668)
If your OS manages Python packages (e.g., Kali), installing globally can throw this warning:

```
└─# pip3 install flask

error: externally-managed-environment

× This environment is externally managed
╰─> To install Python packages system-wide, try apt install
    python3-xyz, where xyz is the package you are trying to
    install.
    
    If you wish to install a non-Kali-packaged Python package,
    create a virtual environment using python3 -m venv path/to/venv.
    Then use path/to/venv/bin/python and path/to/venv/bin/pip. Make
    sure you have pypy3-venv installed.
    
    If you wish to install a non-Kali-packaged Python application,
    it may be easiest to use pipx install xyz, which will manage a
    virtual environment for you. Make sure you have pipx installed.
    
    For more information, refer to the following:
    * https://www.kali.org/docs/general-use/python3-external-packages/
    * /usr/share/doc/python3.13/README.venv

note: If you believe this is a mistake, please contact your Python installation or OS distribution provider. You can override this, at the risk of breaking your Python installation or OS, by passing --break-system-packages.
hint: See PEP 668 for the detailed specification.
```

To avoid this, use a project-local virtual environment as shown below.

## Setup
1) Create and activate a virtual environment within the repo:
   - macOS/Linux: `python3 -m venv .venv && source .venv/bin/activate`
   - Windows (PowerShell): `python -m venv .venv; .\.venv\Scripts\Activate.ps1`
   - You should see `(.venv)` in your shell prompt before continuing.

2) Install dependencies within the repo:
   - `pip install -r requirements.txt`

3) (Optional) Set a session secret for Flask:
   - `export SESSION_SECRET="your-secret"`

## Run (with the venv active)
- `python3 app.py`
  - or `python3 main.py` (both start the server)
- App runs at http://localhost:5000

## Stop
- Press `Ctrl+C` in the terminal.
- To exit the virtual environment later, run `deactivate`.