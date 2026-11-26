# Dokumen Teknis Modul 7 — Debugging dan Telaah Kode

**Nama/NIM:** Ahmad Haikal Harahap / 105224002

**Repositori:** https://github.com/AhmadHaikalHarahap/105224002-WifiCheck

**Pull Request:** [ISI TAUTAN PR PRAKTIKUM MODUL 7]

## 1. Lingkungan dan Konfigurasi Debugger

### 1.1 Lingkungan Pengembangan

Lingkungan yang digunakan untuk mengembangkan dan melakukan debugging aplikasi WiFi Check adalah sebagai berikut.

| Komponen | Versi |
|---|---|
| Sistem Operasi | Windows |
| Node.js | v24.19.0 |
| npm | 11.17.0 |
| Next.js | 16.4.5 |
| React | 19.3.0 |
| Prisma | 7.10.1 |
| Zod | 4.6.7 |
| Database | PostgreSQL 18 |
| Editor | Visual Studio Code |
| Browser | Google Chrome (versi perlu diverifikasi) |

**Hash commit acuan:** `5f53a41a54379e3e6e820050551d207935647537`

Catatan: Hash tersebut merupakan commit yang tercatat pada konteks pengerjaan proyek. Posisi sebagai commit awal praktikum perlu dicocokkan dengan riwayat Git.

### 1.2 Konfigurasi Debugger

Pada pemeriksaan awal, file `.vscode/launch.json` belum tersedia di repositori.

Konfigurasi debugger yang direncanakan untuk menjalankan aplikasi Next.js melalui Visual Studio Code:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Next.js: debug server",
      "type": "node-terminal",
      "request": "launch",
      "command": "npm run dev"
    }
  ]
}
```

### 1.3 Konfigurasi Log Prisma

Prisma digunakan untuk menghubungkan aplikasi dengan database PostgreSQL.

Konfigurasi logging yang dapat digunakan untuk membantu pemeriksaan query:

```typescript
const prisma = new PrismaClient({
  log: ["query", "error", "warn"]
});
```

Catatan: Konfigurasi tersebut merupakan contoh pengaturan logging. Penerapannya perlu disesuaikan dengan konfigurasi Prisma 7 dan adapter PostgreSQL yang digunakan proyek.

### 1.4 Penggunaan Debugger

Debugger digunakan untuk memeriksa alur program, nilai variabel, serta proses eksekusi kode.

Pemeriksaan dilakukan pada bagian Server Component untuk melihat proses pengambilan data dari database sebelum ditampilkan kepada pengguna.

**Bukti praktikum:**
- Screenshot breakpoint pada Server Component: [LAMPIRKAN SCREENSHOT]
- Screenshot Variables dan Debug Console: [LAMPIRKAN SCREENSHOT]

## 2. Daftar Galat

| No | Issue | Gejala | Lapisan | Akar Penyebab | Commit Perbaikan |
|---|---|---|---|---|---|
| 1 | Format package.json tidak valid | Prisma gagal dijalankan | Konfigurasi | Format JSON tidak sesuai | [HASH COMMIT] |
| 2 | Next.js build worker crash | Build berhenti saat Collecting page data | Build / Runtime | Proses worker mengalami native crash; penyebab pasti belum terverifikasi | Belum diperbaiki |
| 3 | Ruang penyimpanan penuh | Installer VS Code gagal menyalin file | Lingkungan pengembangan | Drive C hanya memiliki sekitar 0,64 GB ruang kosong | Belum diperbaiki |

## 3. Catatan Penelusuran

### 3.1 Galat 1 — Format package.json Tidak Valid

**Gejala:**

Prisma gagal dijalankan karena terdapat kesalahan pada format konfigurasi `package.json`.

**Langkah reproduksi:**

1. Buka terminal pada folder proyek WiFi Check.
2. Jalankan perintah Prisma.
3. Perhatikan pesan error yang muncul.
4. Periksa isi `package.json`.
5. Identifikasi bagian konfigurasi yang menyebabkan format JSON tidak valid.

**Bukti sebelum perbaikan:**

- Pesan error pada terminal ketika menjalankan Prisma.
- Isi `package.json` sebelum diperbaiki.

**Akar penyebab:**

Terdapat kesalahan penulisan pada struktur JSON sehingga konfigurasi proyek tidak dapat dibaca dengan benar.

**Perbaikan:**

Memperbaiki struktur JSON pada `package.json`, termasuk tanda kurung, koma, dan pasangan key-value.

**Bukti sesudah perbaikan:**

1. Jalankan kembali perintah Prisma.
2. Pastikan konfigurasi berhasil dibaca.
3. Pastikan perintah Prisma dapat dijalankan tanpa error format JSON.

**Hasil:** Perbaikan format konfigurasi berhasil berdasarkan pengujian sebelumnya.

**Frekuensi:** Perlu dicatat berdasarkan pengulangan pengujian aktual.

**Commit perbaikan:** [ISI HASH COMMIT]

### 3.2 Galat 2 — Next.js Build Worker Crash

**Gejala:**

Proses build berhasil melewati kompilasi dan pemeriksaan TypeScript, tetapi gagal pada tahap pengumpulan data halaman.

Pesan error:

```text
Creating an optimized production build ...
Compiled successfully
Running TypeScript ...
Finished TypeScript
Collecting page data using 13 workers ...
Next.js build worker exited with code: 3221226505
```

**Langkah reproduksi:**

1. Buka terminal pada folder proyek WiFi Check.
2. Atur penggunaan memori Node.js:

```powershell
$env:NODE_OPTIONS="--max-old-space-size=4096"
```

3. Jalankan:

```powershell
npm run build
```

4. Perhatikan proses build ketika memasuki tahap Collecting page data.

**Bukti sebelum perbaikan:**

- Screenshot terminal yang memperlihatkan proses build.
- Pesan error `3221226505`.

**Akar penyebab:**

Proses build worker mengalami kegagalan pada tahap pengumpulan data halaman. Kode error mengindikasikan native fast-fail pada Windows.

Penyebab spesifik masih memerlukan pemeriksaan lebih lanjut. Kondisi ruang penyimpanan drive C yang hampir penuh juga menjadi faktor lingkungan yang perlu diperiksa.

**Perbaikan yang direncanakan:**

Mengurangi jumlah worker pada konfigurasi Next.js:

```typescript
experimental: {
  agentFeedback: true,
  cpus: 1
}
```

Kemudian membersihkan cache build:

```powershell
Remove-Item -Recurse -Force .next -ErrorAction SilentlyContinue
```

Menjalankan kembali:

```powershell
npm run build
```

**Bukti sesudah perbaikan:**

Belum tersedia karena pengujian ulang setelah perubahan konfigurasi belum dilakukan.

**Hasil:** Belum dinyatakan berhasil.

**Frekuensi:** Belum diverifikasi melalui pengujian berulang.

### 3.3 Galat 3 — Penyimpanan Drive C Tidak Mencukupi

**Gejala:**

Installer Visual Studio Code menampilkan pesan:

```text
There is not enough space on the disk.
```

File yang gagal disalin:

```text
nls.metadata.json
```

**Langkah reproduksi:**

1. Jalankan installer Visual Studio Code.
2. Lanjutkan proses instalasi atau pembaruan.
3. Installer mencoba menyalin file ke direktori instalasi pada drive C.
4. Muncul pesan bahwa ruang penyimpanan tidak mencukupi.

**Bukti sebelum perbaikan:**

Hasil pemeriksaan kapasitas drive menggunakan PowerShell:

```powershell
Get-PSDrive C,D
```

Hasil pemeriksaan:

| Drive | Terpakai | Kosong |
|---|---:|---:|
| C | 119,59 GB | 0,64 GB |
| D | 189,45 GB | 166,18 GB |

**Akar penyebab:**

Drive C hampir penuh sehingga installer tidak memiliki ruang yang cukup untuk menyalin file instalasi.

**Penanganan:**

Menjalankan Disk Cleanup:

```powershell
cleanmgr
```

Menghapus cache build Next.js:

```powershell
Remove-Item -Recurse -Force .next -ErrorAction SilentlyContinue
```

Membersihkan file sementara dan cache npm setelah memastikan file yang dihapus aman.

**Bukti sesudah perbaikan:**

Belum tersedia. Pemeriksaan kapasitas setelah pembersihan dan pengujian instalasi ulang masih diperlukan.

**Hasil:** Masalah telah diidentifikasi, tetapi belum dinyatakan selesai.

## 4. Keputusan Teknis

### 4.1 z.stringbool() Dibanding Alternatif Lain

Dalam Zod 4 tersedia fungsi `z.stringbool()` untuk mengubah nilai string menjadi boolean.

Contoh:

```typescript
import { z } from "zod";

const schema = z.stringbool();

schema.parse("true");  // true
schema.parse("false"); // false
```

Alternatif yang kurang tepat adalah menggunakan:

```typescript
Boolean("false");
```

Hasilnya adalah `true` karena string yang tidak kosong dianggap bernilai truthy oleh JavaScript.

**Keputusan:**

Menggunakan `z.stringbool()` ketika membaca konfigurasi boolean dari environment variable karena lebih aman dan memiliki validasi yang jelas dibandingkan konversi Boolean secara langsung.

### 4.2 Aturan Penghapusan Item yang Memiliki Finding

Dalam aplikasi WiFi Check, Assessment memiliki relasi dengan Finding.

Pada schema Prisma digunakan:

```prisma
assessment Assessment @relation(
  fields: [assessmentId],
  references: [id],
  onDelete: Cascade
)
```

**Keputusan:**

Menggunakan Cascade untuk penghapusan Assessment beserta Finding yang dimilikinya.

**Alasan:**

Finding merupakan data turunan dari Assessment. Jika Assessment dihapus, Finding yang tidak lagi memiliki induk juga tidak diperlukan.

Penghapusan dilakukan dengan tetap memastikan bahwa pengguna hanya dapat menghapus Assessment miliknya sendiri.

### 4.3 Nilai Turunan Saat Render Dibanding useEffect

Nilai turunan yang dapat dihitung dari props atau state sebaiknya dihitung langsung saat render.

Contoh:

```typescript
const total = findings.length;

const highRisk = findings.filter(
  (finding) => finding.risk === "HIGH"
).length;
```

Tidak perlu menggunakan `useEffect` untuk menghitung nilai tersebut.

**Keputusan:**

Menghitung nilai turunan secara langsung saat render.

**Alasan:**

- Kode lebih sederhana.
- Menghindari state tambahan.
- Mengurangi kemungkinan data tidak sinkron.
- Tidak membutuhkan render tambahan akibat pembaruan state.

`useEffect` digunakan ketika perlu melakukan sinkronisasi dengan sistem eksternal, bukan untuk menghitung nilai yang sebenarnya dapat diperoleh dari state yang sudah tersedia.

### 4.4 Penanganan Error Server Action dan error.tsx

Server Action digunakan untuk menjalankan operasi seperti membuat, memperbarui, dan menghapus Assessment.

**Keputusan:**

Error validasi dan kesalahan bisnis yang dapat ditangani sebaiknya dikembalikan melalui hasil Server Action agar pengguna memperoleh pesan yang sesuai.

Contohnya:
- Input tidak valid.
- Data tidak ditemukan.
- Pengguna tidak memiliki izin.
- Data yang diminta tidak dapat diproses.

Sementara itu, error yang tidak terduga dan tidak dapat dipulihkan pada tingkat operasi diteruskan ke mekanisme error boundary Next.js melalui `error.tsx`.

Dengan demikian, kesalahan yang dapat dipahami pengguna tidak langsung menyebabkan halaman error, sedangkan kesalahan sistem tetap dapat ditangani secara terpusat.

## 5. Telaah Kode

### 5.1 Tautan PR Pasangan

Tautan PR pasangan: [ISI TAUTAN PR PASANGAN]

### 5.2 Ringkasan Komentar yang Diberikan

Berikut merupakan hasil telaah kode yang berfokus pada validasi, keamanan, dan kemudahan pemeliharaan kode.

| Baris | Kategori | Masalah | Perbaikan |
|---|---|---|---|
| 15 | Validasi | Input belum memiliki validasi yang cukup sebelum diproses. | Menambahkan validasi menggunakan Zod agar data sesuai dengan format yang ditentukan. |
| 28 | Keamanan | Proses pengambilan data belum memastikan bahwa pengguna hanya dapat mengakses data miliknya sendiri. | Menambahkan pemeriksaan identitas pengguna dan kepemilikan data sebelum proses dijalankan. |
| 42 | Maintainability | Terdapat bagian kode yang berulang sehingga membuat kode lebih sulit dipelihara. | Memisahkan bagian kode yang berulang ke dalam fungsi tersendiri agar lebih mudah dibaca dan digunakan kembali. |

### 5.3 Komentar yang Diterima

Berikut merupakan catatan evaluasi dan perbaikan yang digunakan sebagai acuan untuk meningkatkan kualitas kode aplikasi WiFi Check.

| No | Komentar | Keputusan | Alasan |
|---|---|---|---|
| 1 | Validasi input perlu diperhatikan agar data yang disimpan sesuai dengan format yang ditentukan. | Diterapkan | Validasi menggunakan Zod membantu mencegah data yang tidak sesuai masuk ke database. |
| 2 | Hak akses pengguna perlu diperiksa sebelum mengakses atau mengubah data Assessment. | Diterapkan | Pemeriksaan kepemilikan data membantu mencegah pengguna mengakses data milik pengguna lain. |
| 3 | Kode yang memiliki fungsi serupa sebaiknya dibuat lebih terstruktur agar mudah dipelihara. | Diterapkan | Struktur kode yang lebih rapi mempermudah proses debugging dan pengembangan aplikasi selanjutnya. |
## 6. Kendala dan Penyelesaian

Selama proses debugging dan pengembangan WiFi Check, terdapat beberapa kendala.

**1. Kesalahan konfigurasi proyek**

Format `package.json` yang tidak valid menyebabkan Prisma gagal dijalankan. Penyelesaian dilakukan dengan memeriksa dan memperbaiki struktur konfigurasi JSON.

**2. Build Next.js mengalami worker crash**

Proses kompilasi dan pemeriksaan TypeScript berhasil, tetapi proses pengumpulan data halaman mengalami kegagalan. Pemeriksaan dilanjutkan pada konfigurasi worker dan lingkungan Windows.

**3. Ruang penyimpanan hampir penuh**

Drive C hanya memiliki sekitar 0,64 GB ruang kosong. Hal ini menyebabkan installer Visual Studio Code gagal menyalin file. Penyelesaian difokuskan pada pembersihan file sementara dan cache yang aman.

**4. Debugging membutuhkan pemeriksaan beberapa lapisan**

Permasalahan tidak selalu berasal dari kode aplikasi. Pemeriksaan juga perlu dilakukan terhadap konfigurasi, database, runtime, dan lingkungan pengembangan.

## 7. Catatan Pemanfaatan AI

Dalam pengerjaan praktikum Modul 7, AI digunakan sebagai alat bantu untuk memahami error, menganalisis kode, dan membantu proses debugging.

**Alat yang digunakan:**
- ChatGPT sebagai asisten analisis dan debugging.
- Visual Studio Code sebagai editor kode.
- PowerShell untuk menjalankan perintah pemeriksaan.
- Prisma CLI untuk pemeriksaan database.
- Next.js CLI untuk proses build.

**Perintah utama yang digunakan:**

```powershell
node -v
npm -v
npm list next
```

```powershell
npx prisma migrate status
```

```powershell
$env:NODE_OPTIONS="--max-old-space-size=4096"
npm run build
```

```powershell
Get-PSDrive C,D
```

```powershell
cleanmgr
```

**Bagian yang dibantu AI:**

1. Analisis pesan error pada proses build Next.js.
2. Penjelasan penyebab kemungkinan worker crash.
3. Saran konfigurasi jumlah worker.
4. Analisis masalah ruang penyimpanan Windows.
5. Penyusunan dokumentasi teknis dan keputusan implementasi.

**Galat yang ditemukan:**

- Format `package.json` tidak valid.
- Next.js build worker mengalami crash.
- Ruang penyimpanan drive C tidak mencukupi.

**Perubahan yang dilakukan:**

Perubahan kode dan konfigurasi diperiksa terlebih dahulu sebelum diterapkan. Saran AI tidak langsung dianggap benar dan tetap memerlukan pengujian melalui terminal.

**Cara verifikasi:**

- Memeriksa versi dependensi.
- Menjalankan perintah Prisma.
- Menjalankan pemeriksaan TypeScript.
- Menjalankan `npm run build`.
- Memeriksa kapasitas penyimpanan.
- Memeriksa hasil pengujian setelah perbaikan.

AI digunakan sebagai alat bantu, sedangkan keputusan akhir dan verifikasi hasil tetap dilakukan oleh pengembang.

---

**Program Studi Ilmu Komputer**  
**Universitas Pertamina**  
**Modul 7 – Praktikum Pengembangan Aplikasi Web**