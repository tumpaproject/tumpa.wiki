
Tumpa is an effort to create a simple GUI desktop application to create OpenPGP keys with sane defaults, and moving them into smartcards (we are testing only with Yubikeys for now) via just a click.

## Development setup

- First create a wheel for [johnnycanencrypt](https://github.com/kushaldas/johnnycanencrypt/tree/subkeys) from the `subkeys` branch.
  `maturin build --manylinux=off`

- python3 -m venv .venv
- source .venv/bin/activate
- python3 -m pip install path/to/johnnycanencrypt*.whl
- python3 -m pip install pyside2==5.15.1
- ./run.py