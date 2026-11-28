# 🚀 DEPLOY.md — Panduan Deploy ke Testnet

Dokumen ini dipakai Vincent (Smart Contract / Web3 Lead) untuk men-deploy
`SIEMLogger` ke testnet, lalu menyerahkan hasilnya ke **Yasin** (backend) dan
**Joseph** (frontend).

> Ringkasnya: **Remix IDE → MetaMask → network testnet → Deploy → catat Contract
> Address → bagikan.**

---

## ✅ v4.0 — LIVE di Sepolia (redeploy 29 Nov 2026)

| Item | Nilai |
|---|---|
| Contract Address | `0xB18DA38f4d54e342178C0fC23218FF1b8fCb645f` |
| Versi | `4.0.0` (registry aset + RBAC 3 role) |
| Tx deploy | `0x3f4c0a86f10679827eace097ae445edc2618ba2d88c37715224c29f4033c6299` |
| Blok / waktu | 12231670 · 29 Nov 2026 01:18:36 WIB |
| Setting compile | solc **0.8.26** · optimizer **ON runs 200** · EVM **paris** · viaIR OFF (runtime **12.717 byte** — sama dengan `npx hardhat compile` di repo) |
| Role terpasang | ADMIN `0x6BBd…e9297` · SOC_ANALYST `0x0725…3437` + AUDITOR `0x0EB6…0dd9` (kelompok pengaudit eksternal) |
| Uji CRUD di testnet | `ASSET-001`: create (`0xd4901c89…`, 1.199.323 gas) → update (`0x985c80fc…`, 67.925) → delete (`0x6675f71b…`, 107.056) → create ulang (`0xd84df06b…`, 1.019.706); `getAssetCount` = 1 |

**Riwayat deploy sebelumnya (tidak dipakai lagi):**

| Alamat | Tanggal | Catatan |
|---|---|---|
| `0x08129667d39d7e380Ac08d1359FeB5AD85b796e9` | 11 Nov 2026 | v4.0.0, tapi di-deploy dari Remix dengan **optimizer OFF + solc 0.8.34 + EVM default** → runtime 19.377 byte (tidak cocok dengan build repo, gas deploy 30,7 juta). Digantikan 29 Nov 2026. |
| `0x1E6b3BFb571910e05080dDD16ecc2AC0f760BbBd` | 10 Okt 2026 | v3.0 — belum punya registry aset. |

⚠️ **Pelajaran penting:** kalau deploy dari Remix, set eksplisit solc `0.8.26`, `Enable optimization` + `runs 200`, dan EVM `paris`. Default Remix (solc terbaru, optimizer off) menghasilkan bytecode yang tidak bisa diverifikasi ulang dari repo. Cek hasilnya: `eth_getCode` harus **12.717 byte** dan metadata CBOR-nya berakhir `…64736f6c634300081a0033` (solc 0.8.26).

**Sisa yang masih terbuka:**

- Role Yasin `0x78ab…88a0` **belum** didaftarkan di kontrak 29 Nov — jalankan `addAnalyst` saat backend diarahkan ke Sepolia.
- Alamat **Nat (#6)** → `addAuditor(<alamat Nat>)`.
- (opsional) Verifikasi di Etherscan · deploy ke Amoy.

Bagian 0-10 di bawah tetap berlaku kalau nanti perlu deploy lagi (Amoy, mainnet, atau
redeploy berikutnya) — langkahnya tidak berubah, hanya network-nya.

### Kalau perlu redeploy lagi (referensi)

Catatan penting saat deploy ulang: **role tidak ikut pindah**. Kontrak baru hanya
mengenal deployer sebagai `ADMIN`, jadi Yasin/Nat harus didaftarkan ulang lewat
bagian 7. Verifikasi cepat dari Remix: `VERSION()` → `4.0.0` ·
`getRoleName(0x78ab…)` → `SOC_ANALYST` · `getAssetCount()` → `0`.
Sementara belum di-deploy, semua fitur v4.0 bisa dicoba lokal:
`docker compose --profile local up -d --build` (lihat README bagian 🐳).

### Lama (sudah dikerjakan)

Berikut konteks historisnya: kontrak yang dulu live masih v3.0 (`0x1E6b…0BbBd`) —
versi v4.0 menambahkan registry aset (`createAsset` / `updateAsset` / `deleteAsset`)
sehingga kontrak itu harus di-deploy ulang. Compile wajib sama: **Solidity 0.8.26 +
optimizer 200 + EVM paris** supaya ABI/bytecode identik dengan hasil `npm test`.

Langkahnya sama seperti deploy biasa (bagian 3-5 di bawah), dengan dua catatan:

1. Compile tetap **Solidity 0.8.26 + optimizer 200 + EVM paris** — sama seperti Remix
   selama ini, supaya ABI/bytecode tetap identik dengan hasil `npm test`.
2. **Role tidak ikut pindah.** Setelah deploy baru, kontrak yang baru hanya mengenal
   deployer sebagai `ADMIN`. Jalankan lagi (bagian 7):

| Akun | Fungsi yang dipanggil |
|---|---|
| Vincent (deployer) | otomatis `ADMIN` |
| Yasin `0x78ab74A8d8AA1490ECB3F806fE1e25f40DcF88a0` | `addAnalyst(...)` |
| Nat (alamat menyusul) | `addAuditor(...)` |

Lalu perbarui:
- [`deployments.json`](deployments.json) → alamat + tx hash + tanggal baru;
- `.env` server (kalau collector/API dijalankan terpisah);
- `HANDOVER.md` → alamat kontrak + status role.

Verifikasi cepat dari Remix setelah deploy ulang:
`VERSION()` → `4.0.0` · `getRoleName(0x78ab…)` → `SOC_ANALYST` ·
`getAssetCount()` → `0`.

Sementara belum di-deploy ke Sepolia, semua fitur v4.0 bisa dicoba lokal:
`docker compose --profile local up -d --build` (lihat README bagian 🐳).

---

## 0. Yang harus disiapkan dulu

| Kebutuhan | Keterangan |
|---|---|
| MetaMask | extension browser, sudah dibuat |
| Saldo testnet | didapat dari faucet (gratis) — lihat langkah 2 |
| Remix IDE | https://remix.ethereum.org (tanpa install apa pun) |
| File kontrak | `contracts/SIEMLogger.sol` dari repo ini |

---

## 1. Tambahkan network testnet ke MetaMask

Buka **MetaMask → pilih network di atas → Add network → Add a network manually**.

### Pilihan A — Ethereum Sepolia (disarankan: paling banyak tooling)

| Field | Nilai |
|---|---|
| Network name | `Sepolia` |
| RPC URL | `https://ethereum-sepolia-rpc.publicnode.com` |
| Chain ID | `11155111` |
| Currency symbol | `ETH` |
| Block explorer | `https://sepolia.etherscan.io` |

> Biasanya Sepolia sudah bawaan MetaMask — aktifkan lewat
> **Settings → Advanced → Show test networks**.

### Pilihan B — Polygon Amoy

| Field | Nilai |
|---|---|
| Network name | `Polygon Amoy Testnet` |
| RPC URL | `https://rpc-amoy.polygon.technology/` |
| Chain ID | `80002` |
| Currency symbol | `POL` |
| Block explorer | `https://amoy.polygonscan.com` |

> ⚠️ Gas token Amoy sekarang **POL**, bukan MATIC. Jangan pilih network
> "Mumbai" — sudah dimatikan sejak April 2024.

---

## 2. Ambil token testnet dari faucet (gratis)

Pilih salah satu (kalau gagal, coba berikutnya — faucet sering kena rate-limit):

**Sepolia**
| Faucet | Link | Catatan |
|---|---|---|
| Google Cloud Web3 | https://cloud.google.com/application/web3/faucet/ethereum/sepolia | paling stabil, perlu login Google, ±0.05 ETH / 24 jam |
| Chainlink | https://faucets.chain.link/sepolia | connect wallet, ±0.1 ETH |
| Alchemy | https://www.alchemy.com/faucets/ethereum-sepolia | perlu akun Alchemy |
| PoW Faucet | https://sepolia-faucet.pk910.de | mining di browser, tanpa login |

**Polygon Amoy**
| Faucet | Link |
|---|---|
| Polygon (official) | https://faucet.polygon.technology/ |
| QuickNode | https://faucet.quicknode.com/polygon/amoy |
| Chainlink | https://faucets.chain.link/polygon-amoy |

Cara pakai: **copy alamat wallet MetaMask kamu** (yang `0x...`, dari tombol
*Receive*) → tempel di faucet → Request.

> 🔒 Aturan penting: faucet hanya butuh **alamat publik**. Jangan pernah
> memasukkan *seed phrase* atau *private key* ke situs mana pun, termasuk faucet.

Cek saldo sudah masuk di MetaMask (ikon mata di sebelah network).

---

## 3. Compile di Remix IDE

1. Buka https://remix.ethereum.org
2. Buat file baru di folder `contracts/` bernama **`SIEMLogger.sol`**,
   lalu copy-paste isi file `contracts/SIEMLogger.sol` dari repo ini.
3. Tab **Solidity Compiler** (ikon "S" di sidebar kiri), set:
   - **Compiler** : `0.8.26`
   - **Advanced Configurations → Enable optimization** : ✅ centang, **runs = 200**
   - **EVM Version** : `paris`
4. Klik **Compile SIEMLogger.sol**.
   Harus muncul tanda hijau ✅ dan **tidak ada error**.

> Setting optimizer/EVM ini HARUS sama dengan `hardhat.config.js` di repo,
> supaya ABI + bytecode yang dipakai tim identik.

---

## 4. Deploy

1. Tab **Deploy & Run Transactions** (ikon Ethereum).
2. **ENVIRONMENT** → pilih **`Injected Provider - MetaMask`**.
   → MetaMask akan terbuka; approve koneksinya.
   → Pastikan di bawahnya tertulis **Custom (11155111) network** (Sepolia)
   atau **Custom (80002)** (Amoy).
3. Di dropdown **CONTRACT**, pilih **`SIEMLogger - contracts/SIEMLogger.sol`**.
4. Constructor tidak punya parameter → langsung klik **Deploy**.
5. MetaMask muncul → klik **Confirm** (ini butuh sedikit gas testnet).
6. Setelah sukses, kontrak muncul di bagian **Deployed Contracts** (kiri bawah).

---

## 5. Catat Contract Address + copy ABI

**Contract Address** ada di dua tempat di Remix:

- di daftar **Deployed Contracts** (klik ikon copy di sebelah nama kontrak), atau
- di **terminal Remix** bagian bawah, baris:
  `[vm] from:0x... to:SIEMLogger.(constructor) value:0 wei data:0x... hash:0x...`
  → address-nya juga tercatat di riwayat MetaMask (Activity → transaksi
  *Contract Deployment* → copy alamat kontrak).

Formatnya seperti ini (contoh):

```
Contract Address : 0x5FbDB2315678afecb367f032d93F642f64180aa3
Deploy tx hash   : 0x9c1b...  (lihat di explorer)
Network          : Sepolia (chainId 11155111)
```

**ABI** untuk tim:

- **Sudah tersedia** (hasil compile terverifikasi) di
  [`contracts/SIEMLogger.json`](contracts/SIEMLogger.json) — file ini isinya
  persis array JSON yang dikeluarkan tombol "ABI" di Remix.
- Kalau mau ambil langsung dari Remix: tab **Solidity Compiler** → scroll ke
  bawah → klik tombol **ABI** (akan tercopy ke clipboard) → tempel ke
  `contracts/SIEMLogger.json`.
- Bytecode-nya juga tersedia di `contracts/SIEMLogger.bytecode.txt`.

---

## 6. (Opsional tapi bagus untuk nilai) Verifikasi kontrak di explorer

Supaya sumber kode bisa dibaca publik:

1. Buka `https://sepolia.etherscan.io/address/<CONTRACT_ADDRESS>`
   (atau `https://amoy.polygonscan.com/address/<CONTRACT_ADDRESS>`).
2. Tab **Contract** → **Verify and Publish**.
3. Isi: Compiler `0.8.26`, Optimization `Yes` runs `200`, EVM `paris`,
   Contract name `SIEMLogger`.
4. Paste isi file `.sol` → Verify.
5. Kalau berhasil, muncul tab **Read Contract** / **Write Contract** —
   ini cara paling gampang buat Yasin/Joseph ngetes tanpa Remix.

---

## 7. Set role untuk akun tim (RBAC 3 role)

Kontrak membatasi akses berdasarkan role. Setelah deploy, **akun yang deploy
(owner) otomatis jadi `ADMIN`**. Akun lain belum punya akses apa pun.

Di Remix, buka **Deployed Contracts → SIEMLogger** lalu pakai fungsi berikut
(semua transaksi ini harus dikirim dari akun owner):

| Tujuan | Fungsi di Remix | Nilai |
|---|---|---|
| Akun server Yasin boleh menulis log | `addAnalyst` | `0x<alamat MetaMask Yasin>` |
| Auditor boleh membaca & audit | `addAuditor` | `0x<alamat auditor>` |
| Naikkan jadi admin penuh | `addAdmin` | `0x<alamat>` |
| Cabut seluruh akses tulis | `removeRole` | `0x<alamat>` |

Cek hasilnya: `getRoleName(0x<alamat>)` → harus mengembalikan
`"ADMIN"` / `"SOC_ANALYST"` / `"AUDITOR"` / `"NONE"`.

Matriks izin:

```
Role          tulis log   verify(+alarm)   verify view (gratis)   kelola role
ADMIN             ✅            ✅                 ✅                  ✅
SOC_ANALYST       ✅            ✅                 ✅                  ❌
AUDITOR           ❌            ❌                 ✅                  ❌
NONE / publik     ❌            ❌                 ✅                  ❌
```

> 💡 Praktisnya: Yasin kirim transaksi dari akun yang sudah di-`addAnalyst`.
> Kalau Yasin belum punya akun khusus, pakai `addAdmin` ke akun MetaMask Yasin
> dulu supaya dia bisa langsung kerja; perbaiki rolenya di akhir proyek.

---

## 8. Serahkan ke tim — APA yang dikirim

Isi [`deployments.json`](deployments.json) di root repo (sumber tunggal alamat
kontrak), lalu bagikan 3 hal ini ke grup:

### 📤 Ke Yasin (Backend Log Collector)

```
1. Contract Address : 0x................................
2. Network          : Sepolia (chainId 11155111)
3. RPC URL          : https://ethereum-sepolia-rpc.publicnode.com   (atau endpoint Alchemy sendiri)
4. ABI              : contracts/SIEMLogger.json
5. Akun pengirim tx : alamat MetaMask yang sudah kamu jadikan admin
                      (butuh saldo testnet untuk gas)
```

Yang perlu Yasin lakukan di skripnya:
- `recordLogHash(logId, sha256(logFile))` saat log baru pertama kali dicatat.
- `verifyLogIntegrity(logId, sha256(logFile))` → kalau `return false`,
  artinya **log sudah diubah/dihapus** → kirim alert.
- **Role akun Yasin** harus sudah di-set dulu (langkah 7): `addAnalyst(<alamat
  akun server>)` supaya dia boleh `recordLogHash` / `verifyLogIntegrity`.

### 📤 Ke Joseph (Frontend dApp)

```
1. Contract Address : 0x................................
2. Network + chainId: Sepolia / 11155111
3. ABI              : contracts/SIEMLogger.json
4. Alamat & ABI event TamperingDetected(...)
```

Yang perlu Joseph lakukan di UI:
- `getLogStatus(logId)` / `getLogEntry(logId)` untuk menampilkan status log.
- `verifyLogIntegrityView(logId, hashSaatIni)` → pengecekan **gratis** (view,
  tanpa gas) untuk menampilkan badge 🟢 AMAN / 🔴 TAMPERED.
- `contract.on("TamperingDetected", (logId, expected, actual) => { ... })`
  → **ini yang bikin alarmnya real-time**: begitu backend menandai tamper,
  semua browser yang membuka web langsung menerima event dan bisa memunculkan
  notifikasi/merah.

> Catatan: `TamperingDetected` tidak muncul sendiri. Backend-lah yang
> memicunya lewat transaksi `verifyLogIntegrity`. Artinya cron/loop di sisi
> Yasin tetap perlu jalan (mis. tiap 1 menit baca log → hash → verify).

---

## 9. Kalau ada masalah

| Gejala | Penyebab & solusi |
|---|---|
| `NotAdmin` waktu kelola role / `NotOperator` waktu `recordLogHash` | akun MetaMask yang connect rolenya kurang. `NotOperator` = perlu `SOC_ANALYST` atau `ADMIN`; `NotAdmin` = perlu `ADMIN` (untuk kelola role). Minta owner memanggil `addAnalyst` / `addAdmin`. |
| `CannotChangeOwner` | kamu mencoba mengubah/mencabut role akun owner. Owner memang tidak bisa dicabut — pakai akun lain. |
| `SameRole` | role yang kamu set sama dengan role sekarang, atau `removeRole` pada akun yang sudah `NONE`. |
| `LogAlreadyExists` | logId itu sudah pernah didaftarkan. logId bersifat *immutable* — pakai logId baru (mis. `auth.log#2026-10-09`). |
| `LogNotFound` | logId belum pernah didaftarkan. Panggil `recordLogHash` dulu. |
| Deploy jalan terus tapi saldo 0 | faucet belum masuk, atau masih di network Mainnet. Cek network MetaMask. |
| Remix bilang `Contract not found` | file belum di-compile, atau nama kontrak di dropdown beda. Compile ulang. |
| `insufficient funds for gas` | saldo testnet habis, ambil faucet lagi. |
| MetaMask tidak muncul saat Deploy | Environment belum diubah ke `Injected Provider - MetaMask`. |

---

## 10. Setelah mainnet? (opsional, untuk cerita laporan)

Alur deploy-nya sama, hanya network-nya diganti ke Ethereum Mainnet / Polygon.
Kontrak yang sama bisa dipakai, tapi **gas jadi uang nyata** — di situ argumen
"gas optimization" di `CHANGELOG.md` jadi relevan untuk dijelaskan di laporan.
