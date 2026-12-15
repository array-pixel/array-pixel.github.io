# SIMITNU Absen QR (sinkron real-time)

## Cara pakai (langsung jalan)
1. Upload `index.html` (dan file lain di folder ini) ke repo GitHub, di halaman utama repo, bukan di dalam folder.
2. Settings → Pages → branch `main`, folder `/root` → Save.
3. Buka alamat yang muncul:
   - Mahasiswa: `https://USERNAME.github.io/NAMA-REPO/`
   - Dosen: `https://USERNAME.github.io/NAMA-REPO/?dosen`
   - Kelas terpisah: tambahkan `?ruang=tf101` (dosen: `?dosen&ruang=tf101`)

Mahasiswa scan QR di layar dosen, lalu nama, NIM, dan jam langsung muncul di layar dosen.
Mode ini memakai relay publik ntfy.sh tanpa akun, cukup untuk uji coba dan demo.

## Batasan mode langsung jalan
- Siapa pun yang tahu `RELAY_ID` di `index.html` bisa membaca atau mengirim absen. Jangan bagikan file konfigurasinya.
- Server publik ntfy.sh membatasi jumlah pesan per hari per alamat IP.

## Upgrade ke Firebase (lebih aman, tanpa batas pesan harian)
1. Buat proyek Firebase, aktifkan Realtime Database, lalu Authentication (Anonymous dan Email/Password).
2. Tempel isi `database.rules.json` di Realtime Database → Rules → Publish.
3. Buat akun dosen di Authentication, salin UID-nya, lalu tambahkan di Realtime Database: `admins` → `UID_DOSEN` = `true`.
4. Edit baris `<script type="application/json" id="cfg">` di bagian atas `index.html`:
   isi `DB_URL` (alamat Realtime Database) dan `API_KEY` (Web API Key proyek).
5. Commit. Dosen kini login email dan sandi di `?dosen`; hanya dosen terdaftar yang bisa membuka sesi dan membaca daftar hadir.

Disarankan membatasi API key ke `https://USERNAME.github.io/*` di Google Cloud Console → Credentials.

## Catatan
NIM dan nama diambil dari data KTM di aplikasi prototipe dan belum diverifikasi lewat login mahasiswa.
