
Tumpa is an effort to create a simple GUI desktop application to create OpenPGP keys with sane defaults, and moving them into smartcards (we are testing only with Yubikeys for now) via just a click.



## Current available actions

In this section we will note down the different actions users need to perform on a key.

## Generate new key

Right now we are allowing to create a `Cv25519` key, with subkeys for `e`, `s`, and `a`, 3 years of expiry date.

## Change user pin 

We can change the user pin of the smart card via menu.

## Change admin pin

We can change the admin pin of the smart card via menu.

## Reset Yubikey

We can reset any attached Yubikey to factory default settings via menu.

## Export public key

One can double click on a key and export it to a selected directory. The filename will be `fingerprint.pub`.


