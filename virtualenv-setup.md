# Setting up virtualenv

virtualenv creates a virtual python environment

1. `pip install virtualenv`
2. `virtualenv codesplain-env`
3. `source codesplain-env/bin/activate`

Note: if you are using a different shell interpreter, add your shell extension to `activate` (i.e. `activate.fish`)

## Installing dependencies 
- To install required dependencies: `pip install -r requirements.txt`
- To add a new dependency: `pip install <dependency> && pip freeze > requirements.txt`

## Deactivating virtualenv

The `deactivate` command is always available to you within virtualenv

