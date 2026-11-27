# FLOP Testnet Validator: Setup Guide

A step-by-step guide to preparing for, qualifying and joining **FLOP Testnet** as a validator.

> **Read this first**
> - FLOP Testnet went live on 24 November 2026 with six founding validators. It is **very early and unscored**: expect outages, upgrades and possible resets.
> - Test FLOP has no monetary value. Voucher earning starts only at a publicly announced future upgrade block. Earlier activity earns nothing and gets no backfill.
> - **Validators are not self-service.** You register, prove your host, and wait for a **seat confirmation** from FLOP. Seats open gradually (opening target: 50 active validators, then about 25% daily growth as applicants qualify).
> - Use a **dedicated test wallet**.
> - This guide follows the official docs as of 27 November 2026. Images, bundles and checksums change, so always compare with the [validator prep kit](https://docs.flop.network/testnet-validator-prep/) before you run anything.

---

## Contents

1. [What a validator does](#1-what-a-validator-does)
2. [Requirements](#2-requirements)
3. [The process at a glance](#3-the-process-at-a-glance)
4. [Step 1: Register your team](#step-1-register-your-team)
5. [Step 2: Prepare the host](#step-2-prepare-the-host)
6. [Step 3: Rehearse on Devnet (keyless RPC replica)](#step-3-rehearse-on-devnet-keyless-rpc-replica)
7. [Step 4: Testnet host check (keyless observer)](#step-4-testnet-host-check-keyless-observer)
8. [Step 5: Wait for seat confirmation](#step-5-wait-for-seat-confirmation)
9. [Step 6: Join after seat confirmation](#step-6-join-after-seat-confirmation)
10. [Step 7: Verify activation](#step-7-verify-activation)
11. [Operation, backups and upgrades](#operation-backups-and-upgrades)
12. [Troubleshooting](#troubleshooting)
13. [Staking and slashing](#staking-and-slashing)
14. [Security rules](#security-rules)
15. [Sources](#sources)

---

## 1. What a validator does

A FLOP validator:

- **authors blocks** with BABE,
- **votes on finality** with AlephBFT,
- **serves assigned data** through a data-availability (DA) worker.

No GPU or TEE is needed. FLOP session keys are `babe` (sr25519, block authoring), `audi` (sr25519, authority discovery) and `alp0` (ed25519, AlephBFT).

Testnet identity:

| Item | Value |
| --- | --- |
| Chain ID | `flop_testnet` |
| Token | native FLOP, 18 decimals, SS58 format 42 |
| Public RPC | `wss://testnet.flop.network/` (HTTPS JSON-RPC at `https://testnet.flop.network/`) |
| Genesis hash | `0x918abd58fb16306b30ef3886514cfaebffecb4de43e82b6f8ec4795c43cfd800` |
| Raw spec SHA-256 | `485ecb44635609ab261ea3002c3c9fdc7a5dab38caf28a86f654cadf443893be` |
| Release | **FLOP Testnet v0.1.0-early.1** on [flop-labs/network releases](https://github.com/flop-labs/network/releases) |
| Explorer | <https://testnet.flopscan.io/> |

Bootnodes:

```
/dns4/boot-eu-1.testnet.flop.network/tcp/30333/p2p/12D3KooWDAiKaoMzEWHJBaRuGcgfdZCv4YH8MeH893p5rvXbPCmy
/dns4/boot-sg-1.testnet.flop.network/tcp/30333/p2p/12D3KooWDjyav9hUeEmcYwr1XZ3AG8XtohQQDegW2cBYWsz6HSSR
```

---

## 2. Requirements

### Hardware (production sizing reference)

| Item | Requirement |
| --- | --- |
| CPU | **8 physical cores**, 3.4 GHz or faster |
| RAM | **32 GB ECC** (64 GB recommended) |
| Storage | **4 TB enterprise NVMe** (includes DA custody) |
| Network | **1 Gbps symmetric**, reliable and low latency |
| IP | A stable **global public IPv4** |
| GPU | Not needed |

FLOP calls these planning estimates, not measured minimums. Record the capacity you actually have. A dedicated server (bare metal or a dedicated VM at a hosting provider) is the realistic choice; a home PC is not.

### Software

- Linux **amd64** (Ubuntu 22.04/24.04 LTS works well)
- **Docker Engine 28+** and the Docker Compose plugin
- **Node.js 24+** and `pnpm`
- `flock`, `curl`, `jq`, `sha256sum`, `nc` (netcat)
- **FLOP CLI 0.10.2 or later** (needed for the join in step 6)

### Ports

| Port | Purpose | Exposure |
| --- | --- | --- |
| TCP 30333 | P2P | **Public** |
| TCP 7001 | Filtered DA | **Public** (unless your reviewed release says otherwise) |
| TCP 9944 | Node RPC | **Loopback only** |
| TCP 9615 | Prometheus metrics | **Loopback / private only** |
| TCP 7000 | Raw DA | **Private only** |

### Stake

- The ratified design requires **1,200,000 FLOP** self-stake per validator. The set is capped at 1,000 validators. There is **no delegated staking**.
- On Testnet, funding is either **self-funded** or **reviewed sponsorship** from FLOP. Choose before signing anything (see step 6).

---

## 3. The process at a glance

Registration, funding, queue entry and activation are **separate milestones**.

```
Register team (GitHub issue)
   └─> Prepare host + fill worksheet
         └─> Devnet rehearsal (keyless RPC replica, 2 receipts)
               └─> Testnet host check (keyless observer, post evidence)
                     └─> WAIT for seat confirmation from FLOP
                           └─> flop validator join (sponsored or self-funded)
                                 └─> Verify active membership + keys in a finalized session
```

Do **not** generate session keys, sign, or register until your seat is confirmed.

---

## Step 1: Register your team

1. Open the [operator registration form](https://github.com/flop-labs/network/issues/new?template=operator-application.yml).
2. Select network **testnet** and role **validator candidate**.
3. Provide public information only:
   - public team name
   - planned number of hosts
   - provider and region
   - current preparation stage and any blockers
4. Request a **private coordination channel** in the issue for contacts and detailed evidence.

Rules:

- You can register before the host is ready.
- One issue per team per network. If you already registered (for Devnet or Testnet), **update** that issue or link the earlier record instead of opening a duplicate.
- Registration records interest only. No payment or signature is due at this stage. Seat assignment, sponsorship and activation are separate.
- The issue number is your application ID. You will need it in step 6 (`flop-labs/network#<issue-number>`).

---

## Step 2: Prepare the host

### 2.1 Fill the host worksheet

Download the [blank per-host worksheet (CSV)](https://docs.flop.network/testnet-validator-prep/host-worksheet.csv). Keep your completed copy **private**, one row per proposed Testnet node. Record:

- operator and controlling entity, shared infrastructure
- private primary and backup on-call contacts, time zone, availability
- provider, ASN, region, failure domain
- CPU, RAM, free NVMe, OS, symmetric bandwidth
- planned public P2P and DA addresses
- public owner and fee accounts
- self-funding or requested sponsorship

Mark unknowns as `pending`.

### 2.2 Install the software

Example for Ubuntu 24.04 (run as a sudo-capable user):

```sh
# Base tools
sudo apt update
sudo apt install -y ca-certificates curl jq util-linux netcat-openbsd git

# Docker Engine 28+ and Compose plugin (official repository)
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker "$USER"   # log out and back in afterwards

# Node.js 24 and pnpm
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt install -y nodejs
sudo corepack enable && corepack prepare pnpm@latest --activate

# Check versions
docker --version          # must be 28 or newer
docker compose version
node --version            # must be v24 or newer
pnpm --version
which flock
```

If you prefer, follow the official [Docker Engine install guide](https://docs.docker.com/engine/install/ubuntu/) instead of the commands above.

### 2.3 Firewall

Example with `ufw`. Keep your own SSH management access open before enabling it.

```sh
sudo ufw allow OpenSSH
sudo ufw allow 30333/tcp     # P2P
sudo ufw allow 7001/tcp      # filtered DA (only when your release uses it)
sudo ufw enable
sudo ufw status
```

Do **not** open 9944, 9615 or 7000. Note that Docker-published ports can bypass `ufw`, so always bind private ports to `127.0.0.1` in Docker (`-p 127.0.0.1:9944:9944`), as the commands below do.

### 2.4 Harden the host

- Key-only SSH, no password login.
- Encrypted storage for keys and backups.
- Record the host's global IPv4 and advertised addresses in the worksheet.
- Keep **Testnet data separate from Devnet** (different directories and Docker volumes).

---

## Step 3: Rehearse on Devnet (keyless RPC replica)

This rehearsal proves network access, sync and restart recovery on the live Devnet. It uses **no keys, wallet or stake**. It follows the official [Devnet RPC replica guide](https://gist.github.com/sv/7c8b93f3868bc15e3b6eabe0578057e3) (pinned revision `21adaa99c601003278d1682bf937696f21d31432`).

> The pilot reference for this keyless Devnet node is 4 vCPU, 16 GiB RAM and 300 GB SSD. It is only for the rehearsal; the validator itself needs the hardware in section 2.

### 3.1 Download and verify the files

```bash
set -euo pipefail
mkdir -p "$HOME/flop-devnet-rpc"
cd "$HOME/flop-devnet-rpc"
files=https://gist.githubusercontent.com/sv/7c8b93f3868bc15e3b6eabe0578057e3/raw/21adaa99c601003278d1682bf937696f21d31432
for file in docker-compose.rpc.yml node-entrypoint.sh rpc_ready.py rpc-pool.env.example rpc-origin.Caddyfile; do
  curl --fail --location --output "$file" "$files/$file"
done
sha256sum --check <<'SUMS'
6487cd84d5a257659297ad7b8fdd55978e6d8327bfe029d9460645da2591345d  docker-compose.rpc.yml
7279e81c0d6de4b6c59733b64132f929b8b7dd5825b8f37433d09940a93f983d  node-entrypoint.sh
6a066b7540628c7db4f455d7bfd2540db54355a4c0a2959d97032b76bcf641cd  rpc_ready.py
4f7295735f75b5a7b4c0babe3be4b0eef687decab99ba1612f91ee6f3b04d1bb  rpc-pool.env.example
e184d4f38f054dbe7947efde4d85e6a8964f02e594666ad42b9216dd98a4b2d5  rpc-origin.Caddyfile
SUMS
curl --fail --location --output chain.raw.json \
  https://explorer.devnet.flop.network/validator-downloads/flop_devnet_ts-99c172c095340ace.raw.json
printf '%s  %s\n' \
  3b213c38e7678285bc38fbdfded5dbe3d6acbd16e836b14aaaeef2f6ae1cd16e \
  chain.raw.json | sha256sum --check
cp -n rpc-pool.env.example rpc-pool.env
```

### 3.2 Configure and start

Edit `rpc-pool.env`:

- `HOST_IP` = the host's local IPv4 interface address
- `PUBLIC_ADDR` = `/ip4/<YOUR_PUBLIC_IPV4>/tcp/30333` (on NAT hosts such as AWS these differ)
- Keep `RPC_BIND_IP=127.0.0.1` and `PROMETHEUS_BIND_IP=127.0.0.1`

```bash
cd "$HOME/flop-devnet-rpc"
docker compose --env-file rpc-pool.env -f docker-compose.rpc.yml config --quiet
docker compose --env-file rpc-pool.env -f docker-compose.rpc.yml up -d
docker compose --env-file rpc-pool.env -f docker-compose.rpc.yml logs --tail=80 rpc
curl --fail http://127.0.0.1:9619/ready
```

Readiness returns HTTP `503` during the initial sync (about 3 hours from genesis). Wait until it returns `200`. Keep the same Compose project and named volume on every restart, and never run `down -v`.

> To skip the 3-hour sync, the gist describes restoring FLOP's daily archive snapshot from `https://snapshots.flop.network/devnet-ts/archive/`. Follow its "Optional: start from a FLOP snapshot" section exactly.

### 3.3 Prove sync and restart recovery

Run in one Bash shell after readiness succeeds:

```bash
set -euo pipefail
rpc() {
  curl --fail --silent --show-error --max-time 15 "$1" \
    -H 'Content-Type: application/json' \
    --data "$(jq -cn --arg method "$2" --argjson params "$3" \
      '{jsonrpc:"2.0",id:1,method:$method,params:$params}')" | jq -er '.result'
}
LOCAL=http://127.0.0.1:9944/
FLOP=https://rpc.devnet.flop.network/
GENESIS=0x99c172c095340ace980631f9123544c6bebd4839f3437e463533422d8be2d631
finalized_height() {
  local head params hex
  head=$(rpc "$1" chain_getFinalizedHead '[]')
  params=$(jq -cn --arg head "$head" '[$head]')
  hex=$(rpc "$1" chain_getHeader "$params" | jq -er .number)
  printf '%d\n' "$hex"
}
observe() {
  local local_height reference_height common_height local_hash reference_hash
  test "$(rpc "$LOCAL" chain_getBlockHash '[0]')" = "$GENESIS"
  test "$(rpc "$FLOP" chain_getBlockHash '[0]')" = "$GENESIS"
  curl --fail --silent --show-error --max-time 5 http://127.0.0.1:9619/ready
  local_height=$(finalized_height "$LOCAL")
  reference_height=$(finalized_height "$FLOP")
  common_height=$local_height
  if (( reference_height < common_height )); then common_height=$reference_height; fi
  local_hash=$(rpc "$LOCAL" chain_getBlockHash "[$common_height]")
  reference_hash=$(rpc "$FLOP" chain_getBlockHash "[$common_height]")
  test "$local_hash" = "$reference_hash"
  printf '\nUTC=%s local_finalized=%s reference_finalized=%s common_height=%s hash=%s peer=%s\n' \
    "$(date -u +%FT%TZ)" "$local_height" "$reference_height" "$common_height" \
    "$local_hash" "$(rpc "$LOCAL" system_localPeerId '[]')"
}
peer_before=$(rpc "$LOCAL" system_localPeerId '[]')
observe
sleep 60
observe
docker compose --env-file rpc-pool.env -f docker-compose.rpc.yml restart rpc ready
```

Wait for readiness and catch-up, then in the **same shell**:

```bash
observe
test "$(rpc "$LOCAL" system_localPeerId '[]')" = "$peer_before"
```

Keep all three printed observation lines. You need increasing finalized heights, matching hashes and the same peer ID after restart.

### 3.4 Report the receipts

On your registration issue, reference the receipts (height, full hashes, peer ID, UTC time, image digest, chain spec checksum). Share detailed evidence through your private coordination channel. Never post seeds, keys, `.env` files or keystores.

---

## Step 4: Testnet host check (keyless observer)

This check uses **no keys, wallet, stake or signing**. It shows the host can sync FLOP Testnet, survive a restart and accept peers. Do not generate session keys or register yet.

Pre-conditions: Linux amd64, Docker Engine 28+, inbound TCP 30333 open to the internet, node RPC on loopback.

### 4.1 Download and verify the chain spec

From the **FLOP Testnet v0.1.0-early.1** entry on [FLOP Network releases](https://github.com/flop-labs/network/releases), download `flop_testnet-918abd58fb16306b.raw.json` and its `.sha256` file.

```sh
mkdir -p "$HOME/flop-testnet-check" && cd "$HOME/flop-testnet-check"
R=https://github.com/flop-labs/network/releases/download/testnet/v0.1.0-early.1
curl -fLO "$R/flop_testnet-918abd58fb16306b.raw.json" && curl -fLO "$R/flop_testnet-918abd58fb16306b.raw.json.sha256"
sha256sum -c flop_testnet-918abd58fb16306b.raw.json.sha256
mv flop_testnet-918abd58fb16306b.raw.json chain.raw.json
echo "485ecb44635609ab261ea3002c3c9fdc7a5dab38caf28a86f654cadf443893be  chain.raw.json" | sha256sum -c -
```

You must see `chain.raw.json: OK`.

### 4.2 Start the keyless observer

Replace `<YOUR_PUBLIC_IPV4>` with the host's public IPv4.

```sh
IMAGE=ghcr.io/flop-labs/flop-core/node-testnet:v0.1.486@sha256:811c84ccc5c49a5608da8d5aaef16f6b076b70b9b7bc26f7a292445c391711ea
docker pull "$IMAGE"
docker run -d --name flop-testnet-observer --restart unless-stopped --entrypoint zkv-relay \
  -v flop-testnet-data:/data -v "$PWD/chain.raw.json:/spec/chain.raw.json:ro" \
  -p 127.0.0.1:9944:9944 -p 0.0.0.0:30333:30333 "$IMAGE" \
  --chain /spec/chain.raw.json --base-path /data --listen-addr /ip4/0.0.0.0/tcp/30333 \
  --public-addr /ip4/<YOUR_PUBLIC_IPV4>/tcp/30333 \
  --rpc-port 9944 --rpc-external --rpc-methods safe \
  --no-prometheus --no-telemetry --no-mdns --state-pruning archive --blocks-pruning archive
```

`--rpc-external` only applies inside the container. The `127.0.0.1:9944` mapping keeps RPC on host loopback.

> If the Devnet rehearsal node from step 3 is still running on the same host, it also uses ports 30333 and 9944. Stop it first (`docker compose --env-file rpc-pool.env -f docker-compose.rpc.yml stop` in `~/flop-devnet-rpc`) or run the check on another host.

A full sync from genesis takes a few minutes. Follow the log:

```sh
docker logs -f --tail=50 flop-testnet-observer
```

### 4.3 Run the five checks

Define a helper:

```sh
rpc() { curl -s -H 'content-type: application/json' -d "{\"id\":1,\"jsonrpc\":\"2.0\",\"method\":\"$1\",\"params\":${2:-[]}}" http://127.0.0.1:9944 | jq -r .result; }
ref() { curl -s -H 'content-type: application/json' -d "{\"id\":1,\"jsonrpc\":\"2.0\",\"method\":\"$1\",\"params\":${2:-[]}}" https://testnet.flop.network/ | jq -r .result; }
```

1. **Genesis** must equal `0x918abd58fb16306b30ef3886514cfaebffecb4de43e82b6f8ec4795c43cfd800`:

   ```sh
   rpc chain_getBlockHash '[0]'
   ```

2. **Health** must show peers and `isSyncing: false`:

   ```sh
   curl -s -H 'content-type: application/json' -d '{"id":1,"jsonrpc":"2.0","method":"system_health","params":[]}' http://127.0.0.1:9944 | jq .result
   ```

3. **Block hash match** at a height a few blocks below your finalized head:

   ```sh
   FIN=$(rpc chain_getFinalizedHead)
   FIN_HEX=$(rpc chain_getHeader "[\"$FIN\"]" | jq -r .number)   # hex, e.g. 0x1a2b
   H=$(( FIN_HEX - 5 ))
   echo "height=$H UTC=$(date -u +%FT%TZ)"
   echo "local: $(rpc chain_getBlockHash "[$H]")"
   echo "ref:   $(ref chain_getBlockHash "[$H]")"
   ```

   The two hashes must be identical. Save the height, both hashes and the UTC time for your evidence.

4. **Restart with the same peer ID:**

   ```sh
   PEER_BEFORE=$(rpc system_localPeerId); echo "$PEER_BEFORE"
   docker restart flop-testnet-observer
   sleep 30
   PEER_AFTER=$(rpc system_localPeerId); echo "$PEER_AFTER"
   test "$PEER_BEFORE" = "$PEER_AFTER" && echo "peer ID unchanged"
   ```

   Then repeat check 3 at a **higher** height.

5. **Reachability from another network** (run on a different machine):

   ```sh
   nc -vz <YOUR_PUBLIC_IPV4> 30333
   ```

   It must connect.

### 4.4 Post the evidence

On your registration issue, post:

- image digest (`sha256:811c84cc...`)
- genesis hash
- both height + hash pairs with UTC times
- peer ID before and after the restart
- reachability result
- provider and region

**Never** post seeds, keystores or node-key files.

---

## Step 5: Wait for seat confirmation

The six founders completed the genesis ceremony. New applicants go through the later admission process: seats are confirmed and activated **one at a time**.

While waiting:

- Keep the observer synced.
- Do **not** generate session keys, sign anything, or run `validators.register`.
- Watch the [Testnet overview](https://docs.flop.network/networks/testnet) and [Testnet Operator Hub](https://docs.flop.network/operators?network=testnet) for current RPC, bootnodes and release status.

### Verify the release before joining

Before using any downloaded file:

- Verify each file (raw chain spec, Wasm, node archive or pinned image, DA image, bootnodes, joining bundle) against the release's attached SHA-256 and pinned digests. Detached signatures will follow once the FLOP release-signing key is published; verify them too when available.
- Compare block zero with the approved genesis hash and an independent source (for example the public RPC):

  ```sh
  curl -fsS https://testnet.flop.network/ -H 'Content-Type: application/json' \
    -d '{"jsonrpc":"2.0","id":1,"method":"chain_getBlockHash","params":[0]}'
  ```

---

## Step 6: Join after seat confirmation

Only after FLOP confirms your seat.

### 6.1 Get the joining bundle and CLI

- Download `validator-public-testnet-0.5.0-testnet.2.tar.gz` (and its `.sha256`) from the **FLOP Testnet v0.1.0-early.1** release on [flop-labs/network releases](https://github.com/flop-labs/network/releases). Verify and extract it:

  ```sh
  mkdir -p "$HOME/flop-testnet-validator" && cd "$HOME/flop-testnet-validator"
  R=https://github.com/flop-labs/network/releases/download/testnet/v0.1.0-early.1
  curl -fLO "$R/validator-public-testnet-0.5.0-testnet.2.tar.gz" && curl -fLO "$R/validator-public-testnet-0.5.0-testnet.2.tar.gz.sha256"
  sha256sum -c validator-public-testnet-0.5.0-testnet.2.tar.gz.sha256
  tar xzf validator-public-testnet-0.5.0-testnet.2.tar.gz
  ls    # note the extracted bundle directory; read its JOIN.md
  ```

- Install **FLOP CLI 0.10.2 or later**. Earlier versions can stop a sponsored join before its session keys are set. See the [SDK and package references](https://docs.flop.network/docs/sdk-references) for install commands, then check `flop --version`.

### 6.2 Decide on funding

Choose **self-funding** or **reviewed sponsorship** before signing anything.

- A sponsor owns and locks its bond. You control your fee float and sign with your own key.
- **Never run a self-funded `validators.register` before sponsorship.** It locks the account out of the sponsored path permanently.

### 6.3 Stop the observer

The join runs its own Compose node on the same host ports with its own data volume:

```sh
docker rm -f flop-testnet-observer
```

Keep the `flop-testnet-data` volume until the join has synced, then remove it (it is not migrated):

```sh
docker volume rm flop-testnet-data    # only after the join node has synced
```

### 6.4 Run the join

```sh
flop validator join --network testnet \
  --bundle <extracted-bundle-dir> \
  --public-ip <YOUR_PUBLIC_IPV4> \
  --application flop-labs/network#<issue-number> \
  --background
```

Use `--foreground` instead of `--background` if another supervisor (for example systemd) runs the command.

### 6.5 Send the sponsor request (sponsored path)

Once your account is approved for sponsorship, send its request with the bundled `sponsor-request.mjs`. **Dry run first**, exactly as the bundle's `JOIN.md` shows.

### 6.6 If an older CLI stopped your join as `blocked`

1. Stop the join unit.
2. Move `.join-status.json` aside. **Keep** `.validator-join.json`.
3. Install CLI 0.10.2 or later.
4. Rerun the same `flop validator join ...` command.

If any signed submission fails or is partial, stop and contact FLOP operations on your issue. Do not blindly rerun signed actions.

---

## Step 7: Verify activation

"Registered" or "ready" does not mean "active".

1. Confirm funding and registration in **finalized** state. The operator receipt tracks registration and queue status.
2. Wait for promotion and at least one or two session boundaries.
3. Verify active session membership and matching **BABE and Aleph** keys in a finalized session before reporting your seat as active.

Local health and finality checks (run twice, a short interval apart; finalized head must change):

```sh
curl -fsS -H 'content-type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"system_health","params":[]}' \
  http://127.0.0.1:9944 | jq .result
curl -fsS -H 'content-type: application/json' \
  -d '{"jsonrpc":"2.0","id":2,"method":"chain_getFinalizedHead","params":[]}' \
  http://127.0.0.1:9944 | jq -r .result
```

Check your validator on [FLOPScan](https://testnet.flopscan.io/) and the [monitor page](https://docs.flop.network/monitor?network=testnet).

---

## Operation, backups and upgrades

### Monitor

- Free disk space (the archive and DA custody grow continuously)
- DA availability
- Peer count
- Best and finalized heights (finality must keep advancing)
- Node and DA worker logs

Keep metrics private.

### Back up

- account seed
- node keystore (session keys) and persistent volume
- libp2p node key
- DA worker data

Store backups encrypted with controlled access and **test restoration offline**. A chain database snapshot alone does not restore signing or DA custody.

### Upgrade

- Follow the [upgrade manual](https://docs.flop.network/docs/upgrade). A new release never upgrades a node automatically.
- Pin images by digest. Never use `latest`.
- Upgrade one validator at a time and re-check peers and finality after each restart.
- Do not repeat registration or change genesis during an upgrade.

### Never double-sign

**Never run two active processes with the same session keys.** Simultaneous voting can equivocate and is slashable. A standby host must stay keyless until the original has stopped and cannot sign.

### Exit

Follow the network's published exit and unbonding policy before retiring an active validator.

---

## Troubleshooting

| Symptom | Check |
| --- | --- |
| No peers | Reachable `--public-addr`, bootnodes, port 30333 open (provider firewall and host), matching chain spec and genesis |
| Genesis mismatch | Wrong chain spec file. Re-download and re-verify the SHA-256. Stop before any funding or signing. |
| Stuck syncing | Disk I/O, peers, logs (`docker logs flop-testnet-observer`) |
| `nc` cannot connect | Provider security group, host firewall, NAT port forwarding |
| Registered but idle | Promotion, two session boundaries, `babe`/`audi`/`alp0` keys on the local node |
| Best height rises, finality does not | Committee key activation, peers on independent nodes, provider outage |
| DA worker fails | Private seed, connection to its local node, advertised DA endpoint, persistent volume, port 7001 |
| Join stopped as `blocked` | Old CLI. See step 6.6. |
| Port 30333/9944 already in use | Another node (Devnet rehearsal or observer) is still running. Stop it first. |

Ask questions on your registration issue in [flop-labs/network](https://github.com/flop-labs/network/issues), and use the [Testnet opening FAQ](https://docs.flop.network/docs/testnet-and-timeline?network=testnet).

---

## Staking and slashing

From [Staking and slashing](https://docs.flop.network/docs/staking-and-slashing) (draft whitepaper):

- Validator set capped at **1,000**, selected each session as the top 1,000 by bonded self-stake among validators passing an on-chain service-level check (ratified, not yet live; the runtime currently rotates every 30 days on performance).
- Floor: **1,200,000 FLOP**. Stake above the floor buys rank only, not a larger reward share.
- No delegated staking.

| Fault | Consequence |
| --- | --- |
| Liveness (offline) | 1–5% slash |
| Provable fraud, collusion, evidence forgery | 100% slash, ejection, blacklist |
| Publishing a dishonest block | Severe slashing and a permanent ban |
| Failing to serve retained audit data (DA) | Slashed |

---

## Security rules

- Never post or send seeds, keystores, node-key files, `.env` files or session secret keys to anyone, including FLOP staff.
- Keep RPC (9944), metrics (9615) and raw DA (7000) off the public interface.
- Use a validator account that is separate from any miner account.
- Use key-only SSH and encrypted storage.
- Keep Testnet and Devnet data, volumes and accounts separate.
- Never run two signing nodes with the same keys.

---

## Sources

- [FLOP Operator hub](https://docs.flop.network/)
- [Testnet validator prep kit](https://docs.flop.network/testnet-validator-prep/)
- [FLOP Testnet overview (genesis, bootnodes)](https://docs.flop.network/networks/testnet)
- [Run a FLOP validator (devnet manual)](https://docs.flop.network/docs/run-validator)
- [Devnet RPC replica guide (gist)](https://gist.github.com/sv/7c8b93f3868bc15e3b6eabe0578057e3)
- [Staking and slashing](https://docs.flop.network/docs/staking-and-slashing)
- [Upgrade manual](https://docs.flop.network/docs/upgrade)
- [FLOP Network releases](https://github.com/flop-labs/network/releases)

Content was rephrased and reorganized from the official FLOP documentation for readability. Node and verification commands are copied from the official docs; the Ubuntu install and firewall commands are standard examples added by this guide.
