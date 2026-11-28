# 🤝 HANDOVER — dari #1 (Smart Contract) ke Tim

Dokumen serah terima. Ditulis oleh **Vincent (#1 — Smart Contract Developer / Web3 Lead)**.
Terakhir diperbarui: 2026-11-29 (kontrak v4.0 **di-redeploy ke Sepolia dengan setting compile yang benar**, role kelompok pengaudit terpasang, CRUD aset teruji ulang).

> **Status v4.0:** kontrak v4.0 di-redeploy ke Sepolia pada **29 Nov 2026**
> (`0xB18DA38f4d54e342178C0fC23218FF1b8fCb645f`, blok 12.231.670). Alamat 11 Nov (`0x08129667d39d7e380Ac08d1359FeB5AD85b796e9`) sudah tidak
> dipakai karena bytecode-nya tidak cocok dengan build repo (optimizer OFF di Remix).
> Selalu baca alamat terbaru dari [`deployments.json`](deployments.json).

Tujuannya: supaya **Yasin (#2 backend)** dan **Joseph (#5 frontend)** langsung paham
apa yang sudah jadi, apa yang mereka terima, dan dari mana mereka mulai.

---

## 1. Kontrak sudah LIVE di Sepolia ✅

| Item | Nilai |
|---|---|
| Contract Address | `0xB18DA38f4d54e342178C0fC23218FF1b8fCb645f` |
| Network | Sepolia (chainId `11155111`) |
| RPC yang dipakai | `https://ethereum-sepolia-rpc.publicnode.com` |
| Explorer | https://eth-sepolia.blockscout.com/address/0xB18DA38f4d54e342178C0fC23218FF1b8fCb645f (source terverifikasi di sini) |
| ABI | [`contracts/SIEMLogger.json`](contracts/SIEMLogger.json) |
| Versi kontrak | `4.0.0` |
| Tx deploy | `0x3f4c0a86…c6299` (blok 12231670, 29 Nov 2026 01:18 WIB) |
| Sumber tunggal alamat | [`deployments.json`](deployments.json) |

Owner / **ADMIN** = akun deployer (`0x6bbd8f8c13df812fbdeb6e13145e82f7c74e9297`).
Selalu baca alamat terbaru dari `deployments.json`, jangan hardcode di banyak tempat.

---

## 2. Apa yang diterima tiap orang

### Yasin (#2 — Cryptographic & Backend Engineer)

Terima: Contract Address, chainId `11155111`, RPC URL, ABI, dan **role SOC_ANALYST**.
⚠️ Per 29 Nov 2026 role Yasin **belum** didaftarkan di kontrak baru — minta Vincent menjalankan
`addAnalyst(0x78ab74A8d8AA1490ECB3F806fE1e25f40DcF88a0)` saat bagian backend diarahkan ke Sepolia.
Titik mulai: [`integration/backend/`](integration/backend/) — `logCollector.js`, `merkleCollector.js`, `.env.example`, `sample/auth.log`.

Ada **dua** skrip backend, pilih salah satu per `logId` (jangan dicampur):

| Skrip | `logHash` yang dikirim | Butuh MongoDB |
|---|---|---|
| `logCollector.js` | SHA-256 seluruh file log | ❌ |
| `merkleCollector.js` | Merkle Root (hash per baris) | ✅ |

Catatan operasional:

- Kedua skrip membaca `integration/backend/.env` **relatif ke lokasi skrip**, jadi
  boleh dijalankan dari root repo dan tidak wajib meng-`export` env di shell.
- `ethers` ada di `dependencies` (bukan dev), jadi server yang memakai
  `npm ci --omit=dev` / `NODE_ENV=production` tetap bisa menjalankan collector.
- Jalur Merkle mensyaratkan **MongoDB menyala** — tanpa itu `merkleCollector.js`
  berhenti dengan `ECONNREFUSED 127.0.0.1:27017`. Detail:
  [`integration/backend/README_MERKLE.md`](integration/backend/README_MERKLE.md).

Mode di luar `record`/`watch` (sudah ada di `main`):

- `prove <fileLog> <logId> [indexBaris]` — **bukti kriptografis per baris**
  (Merkle proof → Merkle Root on-chain). Hanya-baca: tidak perlu `PRIVATE_KEY`,
  tidak perlu MongoDB — cocok dipakai auditor (#6 Nat).
- `batch <manifest.txt>` — banyak `logId` dalam **satu** transaksi
  `recordLogHashBatch` (hemat ~17% gas/log); ada di kedua skrip.
- `collectorService.js` (`npm run collector`) — daemon yang merekam batch baru
  dari log-shipper (#3) dan mengecek integritasnya berkala; inilah yang dipakai
  stack `docker compose` gabungan, jadi tidak perlu jalan manual per file.

Dashboard SOC (#5) sekarang aplikasi **React + Vite** di `integration/frontend/`
(bukan lagi satu file HTML) dan jalan sebagai container nginx di stack gabungan;
ia juga bisa memverifikasi Merkle proof per baris di browser, jadi auditor (#6)
tidak perlu menjalankan CLI untuk melihat bukti.

**Bisa mulai SEKARANG tanpa role.** Uji di node lokal (`npx hardhat node`) — di situ akunmu
otomatis admin, jadi `recordLogHash` / `verifyLogIntegrity` bisa langsung dicoba. Role
SOC_ANALYST baru diperlukan saat transaksi ke kontrak **Sepolia** milik Vincent.
Sebelum role di-set, panggilan tulis ke Sepolia akan gagal dengan error `NotOperator`.

### Joseph (#5 — Frontend SOC Dashboard)

Terima: Contract Address, chainId, ABI, nama event `TamperingDetected`.
Titik mulai: [`integration/frontend/index.html`](integration/frontend/index.html).

**Tidak butuh role.** Dashboard hanya *membaca* (`getLogStatus`, `getLogEntry`,
`verifyLogIntegrityView`) dan *mendengarkan* event `TamperingDetected` — semuanya publik
dan gratis (0 gas). Tidak ada fungsi tulis yang dipanggil dari frontend.

---

## 3. Status role (on-chain)

| Akun | Alamat publik | Role | Status |
|---|---|---|---|
| Vincent (#1, owner/deployer) | `0x6BBd8F8c13dF812fbDEB6E13145E82F7c74e9297` | ADMIN | ✅ otomatis saat deploy |
| Yasin (#2, backend) | `0x78ab74A8d8AA1490ECB3F806fE1e25f40DcF88a0` | SOC_ANALYST | ⏳ **belum didaftarkan di kontrak 29 Nov** (menyusul saat backend dipakai) |
| Kelompok pengaudit (matkul) | `0x0725f41186fB0c2fc99893b303f74d0421d23437` | SOC_ANALYST | ✅ terpasang (blok 12231682) |
| Kelompok pengaudit (matkul) | `0x0EB6a47d5284390BF37B924386547F970b2b0dd9` | AUDITOR | ✅ terpasang (blok 12231683) |
| Nat (#6, auditor) | — | AUDITOR | ⏳ menunggu alamat (akan menggantikan akun uji di atas) |

Yang masih pending:

- [ ] `addAnalyst(0x78ab74A8d8AA1490ECB3F806fE1e25f40DcF88a0)` — role Yasin di kontrak 29 Nov.
- [ ] Alamat **Nat (#6)** → `addAuditor(<alamat Nat>)` (sekarang AUDITOR dipegang kelompok pengaudit, bukan akun uji Vincent).
- [ ] (opsional) Verifikasi kontrak di Etherscan agar bisa dibaca/ditulis dari explorer
      — source kontrak 29 Nov sudah terverifikasi di Blockscout & Sourcify.

Cara minta role: kirim **alamat publik** ke Vincent — format `0x...` (42 karakter),
diambil dari bagian **Ethereum** di MetaMask (bukan Bitcoin/Solana/Tron/Stellar).

> ⚠️ Hanya alamat publik. **Jangan pernah** mengirim seed phrase atau private key ke siapa pun,
> termasuk ke Vincent.

Setelah di-set, cek sendiri dari Remix: `getRoleName(0x<alamatmu>)` harus mengembalikan
`"SOC_ANALYST"` / `"AUDITOR"` / `"ADMIN"` / `"NONE"`.

---

## 4. Fungsi & event yang akan kamu pakai (ringkas)

| Fungsi | Akses | Gas | Kegunaan |
|---|---|---|---|
| `recordLogHash(logId, logHash)` | SOC_ANALYST, ADMIN | ~208k | Kunci hash log on-chain (sekali per `logId`) |
| `verifyLogIntegrity(logId, currentHash)` | SOC_ANALYST, ADMIN | ~46k | Bandingkan; kalau beda → `isTampered=true` + emit `TamperingDetected` |
| `verifyLogIntegrityView(logId, currentHash)` | siapa saja | **0** | Cek integritas gratis (untuk UI/polling) |
| `getLogStatus(logId)` | siapa saja | 0 | `(hash asli, timestamp, isTampered)` |
| `getLogEntry(logId)` | siapa saja | 0 | Semua field entri log |
| `recordLogHashBatch(ids, hashes)` | SOC_ANALYST, ADMIN | ~169k/log | Impor banyak log dalam 1 transaksi |

| Event | Kapan | Dipakai |
|---|---|---|
| `LogRecorded(logId, logHash, timestamp)` | hash dikunci | Yasin (konfirmasi) |
| `LogVerified(logId, currentHash, isMatch, timestamp)` | tiap verifikasi | Joseph (log aktivitas) |
| **`TamperingDetected(logId, expectedHash, actualHash)`** | **hash server ≠ on-chain** | **Joseph → 🔴 ALARM** |

> `logId` pada event **tidak di-index** (sengaja), supaya isinya bisa dibaca langsung dari
> payload event. Kalau di-index, dashboard tidak akan tahu log mana yang bermasalah.

---

## 5. Uji seluruh alur dulu secara lokal (tanpa testnet, tanpa MetaMask)

```bash
# terminal 1
npm install && npx hardhat node

# terminal 2
npx hardhat run scripts/deploy.js --network localhost
export RPC_URL=http://127.0.0.1:8545
export CONTRACT_ADDRESS=<alamat hasil deploy>
export PRIVATE_KEY=0xac0974bec39a17e36ba4a6b4d238ff944bacb478cbed5efcae784d7bf4f2ff80
node integration/backend/logCollector.js record integration/backend/sample/auth.log "auth.log#2026-10-10"
node integration/backend/logCollector.js watch  integration/backend/sample/auth.log "auth.log#2026-10-10" 5 1
```

Detail lengkap: [`integration/README.md`](integration/README.md).

---

## 6. Cara berkontribusi (alur Git & branch)

`main` **dilindungi** — tidak ada yang boleh push langsung ke sana. Semua perubahan lewat
**branch + Pull Request**. Ini supaya kesalahan di branch tidak merusak `main`.

**Prasyarat (sekali saja):**

1. Undangan collaborator sudah **diterima** (cek email / notifikasi GitHub). Kalau belum
   di-accept, `git push` akan gagal (403 Forbidden).
2. Set identitas git di komputermu:

```bash
git config --global user.name "Nama Kamu"
git config --global user.email "email@kamu.com"
```

**Alurnya:**

```bash
# 1. clone (sekali saja)
git clone https://github.com/Yenmau/tamper-proof-siem-dapp.git
cd tamper-proof-siem-dapp

# 2. ambil main terbaru, lalu buat branch kerja
git checkout main
git pull origin main
git checkout -b feat/<nama-pekerjaan>

# 3. kerja ... lalu commit
git add <file-yang-diubah>
git commit -m "feat: deskripsi singkat"

# 4. kirim BRANCH-nya (bukan main)
git push -u origin feat/<nama-pekerjaan>
```

Lalu buka **Pull Request** ke `main` di GitHub (klik "Compare & pull request") — minta Vincent
review & merge. Setelah di-merge, sinkronkan lagi: `git checkout main && git pull origin main`.

Aturan main:

- Satu branch = satu pekerjaan (jangan campur backend + frontend dalam satu branch).
- Jangan push langsung ke `main` (diblokir otomatis oleh ruleset).
- Vincent (#1) yang merge ke `main`.
- Lakukan `git pull origin main` dulu sebelum mulai, biar branch-nya tidak basi.

Branch yang disarankan:

| Orang | Branch | Isi |
|---|---|---|
| Yasin (#2, backend) | `feat/backend-logcollector` | `integration/backend/` |
| Joseph (#5, frontend) | `feat/frontend-dashboard` | `integration/frontend/` |

## 7. Yang JANGAN dilakukan

- ❌ Mengubah signature 3 fungsi inti (`recordLogHash`, `verifyLogIntegrity`, `getLogStatus`) —
  dokumen backend & frontend sudah mengacu ke situ.
- ❌ Commit file `.env` (sudah ditutup `.gitignore`).
- ❌ Deploy kontrak baru lalu lupa memperbarui `deployments.json`.
- ❌ Meminta/mengirim private key atau seed phrase.

---

*Pertanyaan soal kontrak / ABI / event → tanya Vincent (#1).*
*Backend Merkle/DB → Yasin. Dashboard/React → Joseph.*
