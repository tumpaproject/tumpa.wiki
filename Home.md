
![Screenshot](https://kushaldas.in/images/tumpascr0100/startscreen.png)

[Tumpa](https://tumpa.rocks) is an effort to create a simple GUI desktop application to create OpenPGP keys with sane defaults, and moving them into smartcards (we are testing only with Yubikeys for now) via just a click.




## Development setup

- Install Rust following [rustup](https://rustup.rs/) instructions.
- `cargo install just`  we use `just` for making life easy.
- `just install` to install the dependencies via `pnpm`.
- `just dev` to build and run the application locally.


# Hardware support

Both Yubikey 4 and Yubikey 5 and Nitrokey 3 can be used with Tumpa.


We are supporting only Yubikeys at this moment. 