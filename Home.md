
Tumpa is an effort to create a simple GUI desktop application to create OpenPGP keys with sane defaults, and moving them into smartcards (we are testing only with Yubikeys for now) via just a click.

## Development setup

- First create a wheel for [johnnycanencrypt](https://github.com/kushaldas/johnnycanencrypt/tree/subkeys) from the `subkeys` branch.
  `maturin build --manylinux=off`. Or you can download the wheel if you are in Debian Buster (or Tails) <https://github.com/kushaldas/johnnycanencrypt/releases/download/v0.5.0/johnnycanencrypt-0.5.0-cp37-cp37m-linux_x86_64.whl>. The release page also has wheels for Python3.9/3.7 for Mac, and Python3.9 for Linux (built of Fedora).

- python3 -m venv .venv
- source .venv/bin/activate
- python3 -m pip install path/to/johnnycanencrypt*.whl
- python3 -m pip install pyside2==5.15.1
- Then `./run.py`, if you are on an Intel Mac, then you will have to execute `QT_MAC_WANTS_LAYER=1 ./run.py`