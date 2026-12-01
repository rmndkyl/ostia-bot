# Ostia Bot — Rome Protocol TestNet Farmer + Faucet Sniper

**Versi:** 1.1.0 · **Harga:** Rp 80.000 (~$5) · **Kontak pembelian:** [@rmndkyl](https://t.me/rmndkyl)

Bot untuk **Ostia TestNet** — chain EVM ZK milik Rome Protocol yang settle di Canton Network.
Chain ID `770101`, coin `tROME`. Repo ini dokumentasi produk; source dijual terpisah lewat
[@OG_LYID_bot](https://t.me/OG_LYID_bot).

## Proof it runs

Setiap gambar di bawah adalah output nyata bot ini di mesin ini — bukan mockup. Nama wallet disamarkan; angka dan tx hash tidak diubah, dan semuanya bisa dicek di explorer Ostia.

**Faucet Ostia dilindungi `pagePass`. Token Turnstile harus dipecahkan dengan `cData` yang sama, dari cookie dan proxy yang sama. Dua wallet baru, dua-duanya masuk antrean pada percobaan pertama.**

![Faucet Ostia dilindungi `pagePass`. Token Turnstile harus dipecahkan dengan `cData` yang sama, dari cookie dan proxy yang sama. Dua wallet baru, dua-duanya masuk antrean pada percobaan pertama.](docs/screenshots/sniper.png)

**Misi on-chain lengkap dalam satu jalan: Ostia Pass NFT, dua Ostia Items, wrap tROME jadi WtROME, approve, lalu swap ke CC lewat router Uniswap V2 resmi. Semua `status=1`.**

![Misi on-chain lengkap dalam satu jalan: Ostia Pass NFT, dua Ostia Items, wrap tROME jadi WtROME, approve, lalu swap ke CC lewat router Uniswap V2 resmi. Semua `status=1`.](docs/screenshots/missions.png)

**Screenshot adalah klaim, jadi setiap hash di kartu sebelumnya dibaca ulang langsung dari RPC: `status=1`, block, dan gas nyata. Delapan belas dari delapan belas transaksi lolos.**

![Screenshot adalah klaim, jadi setiap hash di kartu sebelumnya dibaca ulang langsung dari RPC: `status=1`, block, dan gas nyata. Delapan belas dari delapan belas transaksi lolos.](docs/screenshots/receipt.png)

---

## Kenapa proyek ini tipis informasinya

Postingan yang beredar cuma "coba swap / add LP / bridge" tanpa detail apa pun. Tidak ada
dokumentasi endpoint, tidak ada penjelasan kontrak, tidak ada angka. Semua yang ada di bot ini
hasil bongkar langsung: RPC, API explorer, ABI kontrak, dan source faucet di repo publik mereka.

## Yang jujur harus dikatakan lebih dulu

Rome **belum punya token, belum punya poin, dan belum menjanjikan airdrop**. Yang dikerjakan bot
ini satu hal saja: meninggalkan jejak on-chain di kontrak resmi mereka. Kalau ada yang menjual
"airdrop Ostia" dengan janji angka, itu mengarang.

Test token di sini juga tidak punya nilai uang.

## Fitur

| Fitur | Detail |
|---|---|
| Misi on-chain | `mint()` Ostia Pass NFT (cap 2470), `mint(id,1)` Items #1 & #2, `deposit()` WtROME, `approve`, `swapExactTokensForTokens` WtROME→CC |
| Perencanaan gas | Dihitung dari sisa langkah yang belum dikerjakan, bukan ambang saldo tetap |
| Sniper faucet | Round-robin multi-wallet, token Turnstile per wallet, tembus proteksi `pagePass` |
| Sebar Sepolia | Satu wallet sumber → semua wallet → `bridgeAsset` ke Ostia (lane AggLayer, network 0→75) + klaim otomatis |
| WETH jadi gas | `WETH --swap--> WtROME --withdraw()--> tROME`, jadi wallet tidak pernah kehabisan gas |
| Multi-wallet | `wallets.json`, proxy per wallet, `--dry` untuk simulasi |

## Sniping faucet: bagian yang paling mahal kalau salah

Faucet Ostia dilindungi `pagePass` sejak Des 2026. Tiga syarat, semuanya wajib, dan kalau satu
meleset hasilnya `403 Open the faucet page and try again` selamanya:

1. `pagePass` harus diambil lewat **IP/proxy yang sama** dengan pengiriman
2. harus dipakai dalam **satu sesi cookie**
3. harus dikirim sebagai **`cData`** saat memecahkan Turnstile

Poin ketiga tidak kelihatan dari luar. Sumbernya ada di `explorer/server/faucet.ts`:

> *"A plain request is accepted only with a pass that is signed by this faucet, younger than
> `pagePassSeconds`, never used, and equal to the cData the check says its token carried."*

Token Turnstile yang valid tetap ditolak kalau cData-nya bukan pagePass itu. Ini yang membuat
banyak orang gagal dan menyimpulkan "faucetnya rusak".

## Bukti eksekusi nyata

Bukan klaim — semua bisa dicek di explorer Ostia.

### 4 wallet produksi, 6 transaksi masing-masing

```
ostia_pass       ok=True   0x4f08a444…
ostia_item_1     ok=True   0x16a49f08…
ostia_item_2     ok=True   0x9726d1dc…
wrap             ok=True   0xdb1fc1c5…
approve_wtrome   ok=True   0x9b2ef1a3…
swap_wtrome_cc   ok=True   0xcf6ce443…
```

Saldo akhir keempat wallet: Ostia Pass = 1, Items = 1&2, WtROME = 0.005, CC > 0.

### 7 deposit bridge diklaim semua

| count | wallet | WETH | tx |
|---|---|---|---|
| 220927 | 1 | 0.25 | 0x50bb18f6…b4eb7 |
| 220936 | 2 | 0.12 | 0x9ed95c0d…703f1b |
| 220934 | 3 | 0.12 | 0xc0824335…9783e8 |
| 220935 | 4 | 0.12 | 0x53c91be7…3038 |
| 220924 | 3 | 0.12 | 0x0ba7af38…cfb4d |
| 220925 | 4 | 0.12 | 0xdc176b05…1002a |
| 220926 | 2 | 0.12 | 0xe4f6d911…dc76b |

### Sniper diuji dengan 3 wallet baru

```
SniperTest1  tiket 35d945b26f392d1ac367c539  attempt=1  → 0.3 tROME
SniperTest2  tiket 2977d272c654d25918a8141e  attempt=1  → 0.3 tROME
SniperTest3  tiket c63fab5a0ef6d74d4eed14dc  attempt=1  → 0.3 tROME
```

3 dari 3 dapat, semuanya pada attempt pertama. Saldo terverifikasi on-chain
(`300000000000000000` wei per wallet).

### WETH diubah jadi gas

```
0.074 tROME + 0.02 WETH  →  swap  →  1.154 WtROME  →  withdraw()  →  1.163 tROME
```

Ini yang membuka 3 klaim terakhir setelah semua wallet mentok di 0.005 tROME.

## Pitfall yang sudah ditemukan

Delapan temuan dari uji langsung. Satu saja salah, transaksi gagal tanpa pesan jelas.

1. **`pagePass` wajib jadi `cData` Turnstile.** Tanpa itu `403 page-pass` selamanya.
2. **RPC menolak tip di bawah 400 gwei**, padahal base fee cuma 7-8 wei. `eth_gasPrice` membalas
   400 gwei — itu tip, bukan base+tip.
3. **Faucet membatasi 1 request per IP per 90 hari** (`perIpSeconds` = 7776000), bukan per 24 jam.
   Satu IP hanya bisa melayani satu wallet seumur periode → proxy per wallet itu wajib.
4. **WETH di Ostia adalah gateway token, bukan WETH9.** `deposit()`/`withdraw()` revert.
   Jalan keluarnya lewat `WtROME.withdraw()`.
5. **`TestToken.mint` milik deployer.** tETH/tUSD tidak bisa dicetak sendiri.
6. **Klaim bridge: penerima ada di `args.destinationAddress`**, bukan field `to` (itu alamat
   kontrak bridge). Salah baca = klaim tidak pernah jalan.
7. **`estimateGas` klaim ~176k.** Memberi 500k manual justru membuat wallet ditolak karena
   dianggap saldo tidak cukup.
8. **Pool CC/WtROME sangat tipis** (189 CC). Swap ke CC dibatasi 0,005 tROME supaya pool tidak
   habis.

## Kebutuhan

| Item | Detail |
|---|---|
| Runtime | Python 3.10+ |
| Paket | `eth-account`, `eth-abi`, `eth-utils`, `pycryptodome` |
| Wallet | EVM, satu atau banyak, di `wallets.json` |
| Captcha | `CAPSOLVER_API_KEY` untuk sniper (Turnstile) |
| Gas | Faucet testnet (sekali per alamat) atau ETH Sepolia untuk bridge |
| Modal | Rp 0 — semua testnet |

## Risiko yang harus dibaca sebelum beli

- Tidak ada token, tidak ada poin, tidak ada TGE. Ini murni jejak on-chain.
- Test token tidak punya nilai uang.
- Faucet rebutan global (100 request/jam). Kalau kuota habis, harus tunggu jendela berikutnya.
- Bridge butuh ETH Sepolia nyata kalau jatah faucet per alamat sudah terpakai.
- Pola transaksi yang terlalu rapi bisa dianggap tidak wajar oleh proyek. Bot memakai jeda
  acak, tapi itu bukan jaminan.

## Pembayaran

E-Wallet: DANA / GoPay / ShopeePay · Bank: BCA / Seabank · Crypto: hubungi untuk alamat wallet.

Pembeli menghubungi [@rmndkyl](https://t.me/rmndkyl), kirim bukti transfer, lalu terima license key
dan link download dari [@OG_LYID_bot](https://t.me/OG_LYID_bot).

Lisensi terikat 1 device (HWID), update gratis dalam versi yang sama.

Channel: [t.me/layerairdrop](https://t.me/layerairdrop)
