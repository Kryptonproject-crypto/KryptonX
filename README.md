# KryptonX — Electrum server for Krypton (KYP)

```
Licence:      MIT
Language:     Python (>= 3.10)
Based on:     ElectrumX (spesmilo/electrumx) → kyuupichan/electrumx
Coin:         Krypton (KYP)
```

**KryptonX** is the indexing server that powers Krypton light wallets. It connects
to a Krypton full node (`kryptond`), indexes the whole blockchain, and answers
address-history and transaction queries over the Electrum protocol — so that
[Electrum-Krypton](https://github.com/Kryptonproject-crypto/electrum-krypton)
wallets can display balances and spend without downloading the chain.

It is a fork of [ElectrumX](https://github.com/spesmilo/electrumx) with a
Krypton coin definition added.

---

## What it does

- Indexes every address on the Krypton chain for fast history lookups.
- Serves the Electrum wire protocol (`blockchain.scripthash.*`,
  `blockchain.transaction.get`, `blockchain.transaction.get_merkle`, …).
- Lets any number of light wallets sync from a single node.
- Can be exposed publicly and joined to a network of servers.

---

## Krypton coin parameters

These are the values KryptonX uses for the `Krypton` coin (see
`src/electrumx/lib/coins.py`):

| Parameter            | Value                                                              |
|----------------------|-------------------------------------------------------------------|
| **Name / ticker**    | Krypton / KYP                                                      |
| **Network**          | mainnet                                                            |
| **PoW**              | Scrypt (block identity is SHA256d, as on Litecoin)                |
| **Address prefix**   | `K…` (P2PKH verbyte `0x2d`)                                        |
| **P2SH verbytes**    | `0x17`, `0x6b`                                                     |
| **SegWit**           | Always active — native bech32 `kyp1…` addresses                    |
| **Genesis hash**     | `1dac3550cb926b7a44df033bf6bcac3660da63612376816f92c2de2c36d9edf6` |
| **Deserializer**     | SegWit (no MWEB)                                                   |
| **Node RPC port**    | 8370                                                               |
| **Reorg limit**      | 200 (matches `nMaxReorgDepth` from Krypton Core v1.6)             |

---

## Requirements

- **A fully synced Krypton node** ([`kryptond`](https://github.com/Kryptonproject-crypto/Krypton)) v1.6 or later.
- **`txindex=1` is mandatory.** KryptonX serves full transactions via the node's
  `getrawtransaction`, which only works when the node keeps a transaction index.
  Without it, wallets receive address history but **cannot fetch or verify their
  transactions, and show a 0 balance.**
- Python ≥ 3.10.
- RocksDB (installed automatically via the `rocksdb-ng` dependency).

### Preparing the node

In `krypton.conf`:

```ini
txindex=1
server=1
rpcuser=<user>
rpcpassword=<strong-password>
```

If you are enabling `txindex` on an existing node for the first time, restart it
once with `-reindex` to build the index:

```bash
kryptond -reindex -daemon
```

> **Note:** a full `-reindex` requires Krypton Core **v1.6.1 or later** — earlier
> builds abort on the genesis block during reindex. Make sure your node is up to date.

---

## Installation

```bash
git clone https://github.com/Kryptonproject-crypto/KryptonX.git
cd KryptonX
python3 -m venv venv
source venv/bin/activate
pip install .
```

---

## Configuration

KryptonX is configured through environment variables. Minimal set:

```bash
export COIN=Krypton
export NET=mainnet
export DAEMON_URL="http://<rpcuser>:<rpcpassword>@127.0.0.1:8370/"
export DB_DIRECTORY="$HOME/.kryptonx/db"
export SERVICES="tcp://0.0.0.0:50001,rpc://127.0.0.1:8000"
```

| Variable       | Purpose                                                       |
|----------------|---------------------------------------------------------------|
| `COIN`         | Must be `Krypton`.                                             |
| `NET`          | `mainnet`.                                                     |
| `DAEMON_URL`   | RPC URL of your `kryptond` (user, password, host, port 8370). |
| `DB_DIRECTORY` | Where KryptonX stores its index (needs disk space).           |
| `SERVICES`     | Where the server listens (Electrum protocol + local RPC).     |

Ready-made env templates live in `contrib/daemontools/env/` and a systemd unit in
`contrib/systemd/`.

---

## Running

```bash
source venv/bin/activate
./electrumx_server
```

On first start it will begin indexing from the genesis block. Initial sync takes
a while; once caught up it follows the node's tip in real time. Query the running
server locally with:

```bash
./electrumx_rpc getinfo
```

### As a service

- **systemd:** copy `contrib/systemd/electrumx.service` and
  `contrib/systemd/electrumx.conf`, adjust the paths/user, then
  `systemctl enable --now electrumx`.
- **Raspberry Pi:** helper scripts in `contrib/raspberrypi3/`.

---

## Connecting a wallet

Point [Electrum-Krypton](https://github.com/Kryptonproject-crypto/electrum-krypton)
at your server's host and TCP port (e.g. `50001`). The wallet will subscribe to
its addresses, pull history, fetch and SPV-verify the transactions, and display
the balance.

---

## Troubleshooting

**Wallets show a 0 balance even though the explorer shows funds.**
Almost always the node is running **without `txindex=1`**. Verify with:

```bash
krypton-cli getrawtransaction <known_txid>
```

If that errors with *"No such mempool transaction. Use -txindex…"*, enable
`txindex=1`, reindex the node (Core ≥ v1.6.1), then restart KryptonX.

---

## Licence

MIT. KryptonX is a fork of [ElectrumX](https://github.com/spesmilo/electrumx)
(original author Neil Booth, maintained by the Electrum developers), with a
Krypton coin definition.
