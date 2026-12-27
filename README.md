# quantova-cli

The Quantova command line client. It gives a developer one terminal tool to make a post quantum account, read chain state, sign and submit transactions, and deploy and call contracts, over the Quantova gateway.

The binary is named `qtv`. It is a thin layer over [QCore.rs](https://github.com/Quantova/QCore.rs), the one Quantova client core, so the CLI never restates a signature or a wire format. Every key derivation, every ML-DSA-65 signature, and every gateway request comes from the same audited core that the JavaScript and Python clients are generated over.

## What it does

The CLI covers the whole path a developer walks on a fresh chain.

- Make an account offline, back it up as a twenty five word phrase, and derive its address.
- Read an account balance, nonce, and key state from a node.
- Register the account key so the account can sign.
- Sign and submit a native transfer, with a fee ceiling that refuses an inflated gateway fee.
- Read node info, follow a transaction to finality, and read contract storage and block events.
- Deploy a Quanta container and call a contract.

## Install

The CLI is part of the Quantova stack and builds on the QCore Rust core through a path dependency, the same way the core itself builds on the chain crates. Clone the stack repositories side by side, then build.

```
git clone https://github.com/Quantova/Quantova-Chain
git clone https://github.com/Quantova/QVM
git clone https://github.com/Quantova/QCore.rs
git clone https://github.com/Quantova/quantova-cli
cd quantova-cli
cargo build --release
```

All four repositories must sit in the same parent directory, because the CLI reads QCore.rs
by path, and QCore.rs in turn reads the account, transaction, codec and wipe crates from
Quantova-Chain and the virtual machine from QVM. Cloning only the first two leaves cargo
unable to find `qtv-wipe` and the build stops before it compiles anything.

The binary lands at `target/release/qtv`. Put it on your path.

```
cp target/release/qtv ~/.local/bin/qtv
```

## Quick start

Point the CLI at a gateway once, then work against it. The gateway is a running Quantova node front door, for example the local devnet gateway.

```
export QTV_GATEWAY=http://127.0.0.1:40404

qtv info
qtv key new
```

`qtv key new` prints a q2 key, a phrase, and an address. The q2 key imports into a wallet and the phrase is the backup. Keep the q2 key and the phrase secret. Fund the address from a faucet or a funded account, then register the key and send.

```
(umask 077 && read -rs PHRASE && printf '%s\n' "$PHRASE" > account.key)
export QTV_KEY=@account.key

qtv register
qtv account Q1U94GM6GYCCLREFF4HYDP04DKFD726WG3GTPRZW5A3UUC2YJ0373QLT9YNL
qtv send Q13ZKQW04ZHMVWNC5R6HR4ZSPE78X85KF5K5MK793PKHZXDRHS9D5Q3RZUPJ 1000000
qtv tx <the tx id printed above>
```

## Command reference

Run `qtv help` for the full list. Every command reads the gateway from `--gateway` or `QTV_GATEWAY` and the signing key from `--key` or `QTV_KEY`.

### key

Account and key work that runs offline. No gateway is contacted.

```
qtv key new                     create an account, print its q2 key, phrase, and address
qtv key address [<key>]         the address for a key and index
qtv key pubkey  [<key>]         the scheme, public key, and address, for a genesis file
qtv key restore <phrase>        recover the q2 key and address from a phrase
```

A `<key>` argument is a q2 key, a seed in hex, or a twenty five word phrase in quotes, or `@path` to a file that holds any of them. When you leave it out the CLI reads `--key` or `QTV_KEY`.

### account and transactions

```
qtv account <address>           balance, nonce, scheme, and whether the key is registered
qtv register                    register the signing key so the account can send
qtv send <to> <amount>          sign and submit a native transfer
qtv info                        the chain id, genesis hash, height, fee, and version
qtv tx <tx-id>                  where a transaction is, pending, finalised, or unknown
```

`amount` is a whole number of base units. The fee is the gateway reported transfer fee. A signing command requires `--max-fee <n>`, your fee ceiling, and refuses to sign if the reported fee is above it, which stops an untrusted gateway from dictating an unbounded fee to drain a signer.

### contracts

```
qtv contract deploy <file> [param]  deploy a Quanta container, print its address
qtv contract call <address> <hex>   call a contract with encoded arguments
qtv contract storage <address>      read a contract storage slots
qtv asset balance <issuer> <holder> a holder balance of an issuer asset
qtv events <height>                 the contract events in a block
```

A container file is the compiled Quanta output. Encode call arguments with the [Quanta compiler](https://github.com/Quantova/Quanta-Smart-Contract-language) ABI or the QCore clients, then pass the bytes as hex. Arguments begin at offset eighty eight, after the call context the node owns.

A contract whose genesis reads `deploy_params` takes them as typed arguments after the file, `addr:<Q1>`, `u64:<n>`, `u128:<n>`, or `guardians:<Q1,Q1>`, in the order the genesis reads them. An entry that takes a payment reads the value the node injects, so move it with `--value <n>` and the contract books exactly what moved. Deploy, call and order each require `--meter <n>`, the execution budget you authorise, and print how many transfer fees it allows before signing. The [contracts guide](docs/contracts.md) carries the full call ABI.

## Flags and environment

```
-g, --gateway <url>   the gateway to talk to, or QTV_GATEWAY, default http://127.0.0.1:40404
-k, --key <value>     a seed hex, a phrase, or @file, or QTV_KEY
-i, --index <n>       the account index under one seed, default 0
    --max-fee <n>     refuse to sign if the gateway fee is above this
    --meter <n>       the execution meter, required for contract deploy, call and order
    --known <file>    an address book, one Q1 per line, and a signing command refuses a target that only looks like one of them
    --roster <file>   a validator roster you trust, the head is checked against its finality proof before signing, required on mainnet
    --genesis <hex>   the network genesis hash to sign under and the one the trusted roster belongs to
    --value <n>       the Quon a paid contract call moves, read by the entry at the value word
```

One seed derives many accounts by index, so `--index 1` is a second account under the same backup phrase.

## Deeper reading

The `docs` folder carries the detail behind each area.

- [Accounts and keys](docs/accounts.md), the signature scheme, the Q1 address format, and derivation.
- [Transactions](docs/transactions.md), how a transfer is built, signed, and submitted, and the fee ceiling.
- [Contracts](docs/contracts.md), deploy and call a Quanta container and read its state.
- [Gateway RPC](docs/rpc.md), the wire the CLI speaks and every method it uses.
- [Configuration](docs/configuration.md), gateway and key resolution, environment, and key files.

## Where this sits in the stack

- [QCore.rs](https://github.com/Quantova/QCore.rs), the Rust client core the CLI is built on.
- [QCore.js](https://github.com/Quantova/QCore.js) and [QCore.py](https://github.com/Quantova/QCore.py), the JavaScript and Python clients over the same core.
- [Quanta-Smart-Contract-language](https://github.com/Quantova/Quanta-Smart-Contract-language), the contract language and compiler.
- [QVM](https://github.com/Quantova/QVM), the register machine that runs contracts.
- [Q-Primitives](https://github.com/Quantova/Q-Primitives) and [QSP](https://github.com/Quantova/QSP), the primitives and the RPC surface.

## License

Dual licensed under Apache-2.0 or MIT, at your option. Copyright Quantova Inc. See [LICENSE-APACHE](LICENSE-APACHE), [LICENSE-MIT](LICENSE-MIT), and [NOTICE](NOTICE).

## Security

The Quantova stack has been independently audited by [NioLabs](https://niolabs.io), and the Quantova cryptography and chain are covered by a live public bug bounty with [HackenProof](https://hackenproof.com/programs/quantova) where independent security researchers continue to test the code for rewards.
