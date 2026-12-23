# pr.social Shift Safety

Skill buat agent AI biar garap tugas pr.social tetap aman. Intinya simpel:
keamanan akun di atas kecepatan. Agent cek log sebelumnya sebelum jalan,
jaga sesi browser biar nggak ke-logout, kerja pakai jeda yang rapi, berhenti
di tanda limit/warning/block/verifikasi pertama, dan laporin tiap batch
sekalian sama penghasilan dan saldonya dalam satu ringkasan.

Skill ini bukan bot dan bukan jalan pintas. Ini aturan main biar agent lu
nggak asal gas sampai akun lu yang kena.

## Cara pakai

### 1. Siapkan akun lu sendiri dulu

- Login pr.social dan akun sosmed yang mau dipakai **sendiri**. Agent nggak
  login, nggak linking akun, dan nggak ganti alamat payout buat lu — langkah
  itu tetap di tangan pemilik akun.
- Pastikan akun sosmed yang terhubung di pr.social memang akun yang mau
  digarap, dan statusnya normal (nggak kena verifikasi/limit).
- Tentuin aturan main lu sendiri sebelum mulai:
  - ukuran batch (berapa tugas per batch),
  - jeda antar-tugas,
  - jadwal/jam kerja agent,
  - threshold withdraw (saldo berapa baru boleh ditarik).

Skill ini sengaja nggak nentuin angka-angka itu. Tiap akun beda riwayatnya,
jadi pace yang aman buat orang lain belum tentu aman buat lu.

### 2. Pasang skill-nya ke agent lu

Ambil file [`SKILL.md`](SKILL.md) dari repo ini, lalu:

- **Muse:** simpan sebagai skill custom, misalnya di
  `~/workspace/custom-skills/pr-social-shift-safety/SKILL.md`, atau kirim
  link repo ini ke Muse lu dan bilang buat install skill-nya.
- **Agent lain:** copy `SKILL.md` ke folder skills agent lu, atau arahin
  agent lu baca file itu sebelum mulai garap pr.social.

### 3. Kasih perintahnya

Contoh kalimat ke agent lu:

> Install skill pr.social Shift Safety dari repo ini, terus garap pr.social
> pakai aturan di situ. Batch 30 tugas, jeda 2 menit antar-tugas, ambil
> nominal terbesar dulu. Kalau kena limit/warning/verifikasi, berhenti dan
> lapor ke gw, jangan maksa. Withdraw cuma kalau saldo Wallet sudah
> nyentuh threshold yang gw tentuin. Laporin tiap batch: tugas selesai,
> gagal, penghasilan batch, dan saldo terakhir.

Ganti angka batch, jeda, dan threshold-nya sesuai aturan lu sendiri.
Mulai dari pace pelan dulu, naikin cuma kalau akun lu terbukti aman.

### 4. Baca laporannya, jangan cuma saldonya

Tiap batch selesai, agent laporin tugas yang dicoba, yang selesai, yang
gagal, penghasilan batch, dan saldo setelahnya — termasuk saldo itu dibaca
dari halaman mana. Kalau ada selisih saldo yang nggak jelas, agent harus
nunjukin, bukan nutup-nutupin. Shift yang ke-skip total (0 tugas, nggak ada
insiden) cukup dicatat di log, nggak perlu laporan.

## Aturan safety intinya

- Cek log shift/batch sebelumnya sebelum jalan. Kalau log sebelumnya
  berhenti karena limit/warning/block/verifikasi, shift berikutnya skip
  sampai lu sendiri yang konfirmasi akun sudah normal.
- Satu tab permanen pr.social dan satu tab profil per platform, biar sesi
  nggak drop. Jangan buka platform yang lagi digarap dari chat/window lain
  di profil browser yang sama — risikonya dobel sesi.
- Jangan jalanin dua worker di akun yang sama sekaligus.
- Ambil tugas nominal terbesar dulu, refresh daftar tugas di dalam jeda,
  dan jeda nggak boleh dipersingkat gara-gara refresh.
- Follow yang ditolak terus jangan dipaksa, bisa kena suspend. Pindah
  tugas lain dan catat penolakannya.
- Berhenti seketika dan lapor saat itu juga kalau muncul limit, warning,
  block, verifikasi, atau akun terkunci. Jangan nunggu laporan akhir shift.
- Withdraw cuma di threshold yang lu tentuin, ke tujuan payout yang sudah
  terhubung. Cek riwayat withdraw dulu biar nggak dobel.

## Yang skill ini nggak lakukan

- Nggak ada CAPTCHA solver, anti-detect browser, atau fingerprint spoofing.
- Nggak ada trik multi-akun buat nambah kapasitas. Akun kedua justru
  membahayakan dua-duanya.
- Nggak login, nggak linking akun, nggak ganti tujuan payout buat pemilik
  akun. Itu tetap lu sendiri yang pegang.
- Nggak ngejar ranking/prize event dengan naikin pace atau motong jeda.

Pacing yang rapi itu ngurangin risiko, bukan jaminan akun nggak akan kena
limit. Kalau akun lu sudah kena tanda bahaya, berhenti itu bukan kalah —
itu cara akun lu tetap hidup buat garap besoknya.
