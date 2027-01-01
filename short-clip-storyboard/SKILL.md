# Short Clip Storyboard — Gemini + Google Vids (vids.new)

Metode membuat short clip edukasi/konten 15 detik tanpa kelas berbayar:
Gemini (gratis, berbatas) membuat storyboard teks lalu gambar 3D storyboard,
Google Vids di `vids.new` menganimasikannya jadi klip portrait 1080p
maksimal 15 detik per generate, dirangkai 4x15 detik untuk 60 detik.

## Kebenaran batas gratis (cek ulang sebelum produksi)

Diverifikasi 1 Jan 2027 dari halaman resmi Google. Batas berubah-ubah;
angka di akun pengguna yang menang, bukan angka di skill ini.

- `vids.new` adalah Google Vids, editor video Google. Perlu login akun
  Google/Workspace. Bukan situs pihak ketiga.
- Promo musiman: sampai 31 Jan 2027 akun Google pribadi/Workspace bisa
  generate sampai 25 video AI tanpa biaya. Setelah itu kembali ke jatah
  normal: pengumuman Google menyebut sampai tiga video 15 detik per bulan
  tanpa biaya; halaman bantuan menyebut 60 detik klip AI per bulan untuk
  akun pribadi (setara empat klip 15 detik). Rencanakan 3-4 klip penuh
  per bulan di luar promo. Reset awal bulan waktu Pasifik.
- Spesifikasi generate terverifikasi: durasi 3-15 detik, portrait 9:16
  atau landscape 16:9, 720p/1080p, 24fps, reference image/ingredients
  didukung. Animasi dari satu gambar diam bisa dibatasi 3-10 detik di
  sebagian jalur; jalur generate dengan reference + prompt yang memberi
  15 detik. Cek slider durasi di akun sebelum membakar jatah.
- Vids dibuat untuk browser desktop. Di HP, menu bisa sempit/tidak
  lengkap; mode desktop di Chrome HP adalah jalan darurat, bukan jaminan.
- Gemini app gratis: batas compute-based, refresh tiap 5 jam sampai cap
  mingguan, tidak ada jumlah gambar tetap yang dipublikasikan. Generate
  gambar menguras jatah lebih cepat dari teks. Perlu akun login, fitur
  dan model tergantung umur akun, negara, dan bahasa.
- Klaim penghasilan orang lain (mis. "teman dapat 5 figs dari konten
  Roblox") adalah klaim belum terverifikasi. Jangan jadikan janji,
  jangan tulis di caption/promo sebagai hasil yang akan didapat.

## Hak pakai dan risiko brand

- Google tidak mengklaim kepemilikan konten orisinal yang digenerate,
  tetapi itu bukan lisensi komersial bebas risiko: pengguna bertanggung
  jawab atas pemakaian, hak pihak ketiga tetap berlaku, output bisa mirip
  untuk orang lain, dan watermark SynthID tidak boleh dihapus/diakali.
  Halaman bantuan Vids pernah menyebut klip generate untuk dipakai di
  dalam Vids; sebelum monetisasi, baca syarat yang tampil di akun dan
  aturan platform tujuan (label AI, konten sintetis, monetisasi).
- Gaya "Roblox" membawa risiko IP: nama, logo, bentuk avatar khas, item
  dan karakter game tertentu adalah milik Roblox/pengembangnya. Untuk
  konten monetisasi, pakai gaya aman: "blocky 3D toy diorama, generic
  cube-headed toy figures, original characters, no logos, no brand
  names". Jangan pakai logo Roblox, nama game, skin/karakter terkenal,
  atau tokoh nyata berhak cipta. Menyebut Roblox di judul untuk menarik
  klik memperbesar risiko trademark dan penolakan monetisasi.
- Fakta sejarah/edukasi wajib dicek sumber tepercaya. AI storyboard
  sering menyederhanakan sampai salah sebab-akibat.

## Workflow lengkap

### 1. Intake topik
Catat: topik, penonton (umur/bahasa), tujuan (edukasi/hiburan/jualan),
durasi target (15/30/45/60 detik), gaya visual, bahasa VO, platform.
Satu klip 15 detik = satu ide. Kalau ide butuh lebih dari 3 fakta,
pecah jadi seri atau 60 detik.

### 2. Riset fakta dulu
Tulis 3-5 fakta terverifikasi + sumbernya sebelum prompt apa pun.
Bedakan sebab jangka panjang, pemicu, dan akibat. Tandai yang
penyederhanaan. Contoh WWII di bawah.

### 3. Script kata per detik
VO Inggris santai sekitar 2,2-2,6 kata/detik; Indonesia sekitar
2-2,4 kata/detik. Anggaran aman 15 detik: 32-38 kata Inggris.
Bagi 4 beat: hook 0-3, fakta 1 di 3-7, fakta 2 di 7-11, penutup 11-15.
Kalimat pendek, satu fakta per beat, angka diucapkan jelas.

### 4. Storyboard tabel timestamp
Kolom: Time | Scene & environment | Character action | Camera & VFX |
Voiceover | On-screen text (maks 5 kata). Tiap beat satu aksi yang
terbaca dalam 1 detik, satu gerakan kamera, teks layar besar.

### 5. Prompt Gemini — storyboard teks
Template siap copy di bawah. Minta tabel saja, tanpa janji viral.

### 6. Prompt Gemini — gambar 3D storyboard
Satu gambar grid 2x2, tiap panel satu beat, label waktu kecil,
karakter konsisten antar panel, teks layar hanya kata kunci besar.
Gambar ini reference untuk Vids, bukan poster final: yang penting
komposisi, warna, posisi karakter, properti kunci terbaca.
QC gambar: teks typo, jari/tangan cacat, logo brand, panel tertukar.
Generate ulang panel yang cacat, jangan berharap Vids memperbaikinya.

### 7. Prompt vids.new
Buka vids.new, login, Create AI videos, upload storyboard sebagai
reference/ingredients, pilih Portrait 9:16, 1080p, durasi 15 detik,
tempel prompt Vids + timestamp + VO persis. Satu generate = satu klip;
simpan jatah: storyboard dan prompt harus final sebelum generate.
Kalau durasi mentok 10 detik di jalur animasi gambar, pakai jalur
generate dengan reference, atau terima 10 detik dan potong script.

### 8. Continuity 4x15 = 60 detik
Rancang 4 klip sebagai satu rantai: frame akhir klip N = frame awal
klip N+1 (posisi karakter, kamera, cahaya, properti sama), kalimat VO
tidak putus di tengah, beat terakhir tiap klip membuka pertanyaan
untuk klip berikut. Simpan "continuity card": nama/deskripsi karakter
persis, palet warna, gaya, kamera, suara VO. Tempel kartu yang sama
di keempat prompt. Di luar promo, 4 klip bisa menghabiskan jatah
sebulan; buat 15 detik dulu, buktikan bagus, baru rantai.

### 9. VO, subtitle, caption
VO harus kata-per-kata sama dengan script; kalau model mengubah kata,
generate ulang atau ganti VO di editor dan matikan audio bawaan.
Subtitle: maks 2 baris, 5-7 kata per baris, kata kunci di-highlight.
Caption posting: hook 1 baris, ringkasan jujur, label AI sesuai
platform, tanpa janji penghasilan/viral, tanpa nama brand yang tidak
dimiliki. Hashtag secukupnya.

### 10. QC sebelum posting
- Fakta: tiap klaim VO cocok sumber; tanggal/angka benar.
- Visual: karakter konsisten, tangan/wajah logis, tidak ada logo,
  teks layar terbaca di HP dan tidak typo.
- Audio: VO persis script, tidak ada kata hilang/berubah arti.
- Teknis: 9:16, 1080p bila tersedia, subtitle tidak tertutup UI
  platform (jaga area aman bawah/kanan).
- Hak: gaya generik/original, label AI tercentang, syarat Vids dan
  platform tujuan sudah dibaca hari itu.

## Template prompt siap copy

### A. Gemini — storyboard teks
```text
Buat storyboard klip vertikal 15 detik tentang [TOPIK] untuk penonton
[UMUR/BAHASA]. Fakta yang boleh dipakai hanya ini: [FAKTA TERVERIFIKASI].
Bagi 4 beat: 0-3, 3-7, 7-11, 11-15 detik. Voiceover total 32-38 kata
bahasa [BAHASA], satu fakta per beat, hook di beat pertama.
Output tabel saja: Time | Scene & Environment | Character Action |
Camera & VFX | Voiceover | On-Screen Text (maks 5 kata).
Gaya visual: [GAYA GENERIK, mis. blocky 3D toy diorama, original
characters, no logos, no brand names]. Jangan tambah fakta baru,
jangan janji viral.
```

### B. Gemini — gambar 3D storyboard
```text
Turn this storyboard into ONE 3D storyboard image, 2x2 grid, vertical
panels. Same original characters, same colors and props in all 4 panels.
Panel labels only: 0-3s, 3-7s, 7-11s, 11-15s. Big readable on-screen
keyword per panel: [KATA KUNCI 1-4]. Style: [GAYA GENERIK]. Clean toy
diorama lighting, simple background, no logos, no brand names, no real
people, no extra text, no watermark text. Composition must read clearly
at phone thumbnail size.
[paste tabel storyboard]
```

### C. vids.new — generate klip
```text
Create a 15-second vertical 9:16 video from the attached storyboard
reference image. Follow the 4 panels in order and keep the same original
characters, colors, props and style in every second.
0-3s: [AKSI + KAMERA]. On-screen text: "[TEKS]".
3-7s: [AKSI + KAMERA]. On-screen text: "[TEKS]".
7-11s: [AKSI + KAMERA]. On-screen text: "[TEKS]".
11-15s: [AKSI + KAMERA]. On-screen text: "[TEKS]".
Voiceover, exact words, [BAHASA], clear young narrator:
"[SCRIPT VO PERSIS]"
No logos, no brand names, no extra characters, no gibberish text.
End on a clean freeze frame that can continue into the next clip.
```

### D. Continuity klip berikutnya
```text
Continuity card (keep identical): [DESKRIPSI KARAKTER PERSIS], palette
[WARNA], style [GAYA], camera [GAYA KAMERA], narrator voice [SUARA].
This clip starts exactly where the previous clip ended: [FRAME AKHIR].
Then: [4 BEAT BARU + TIMESTAMP + TEKS LAYAR].
Voiceover exact words: "[SCRIPT]". End frame: [FRAME UNTUK KLIP BERIKUT].
```

## Contoh kering: Causes of WWII (fakta dicek)

Penyederhanaan jujur: perang tidak disebabkan satu hal. Rantai yang
aman untuk 15 detik: Perjanjian Versailles 1919 menimbulkan kemarahan
di Jerman; Depresi Besar dan krisis membantu Nazi naik kuasa 1933;
agresi dan appeasement gagal menghentikan ekspansi; invasi Jerman ke
Polandia 1 Sep 1939 memicu deklarasi perang Inggris-Prancis 3 Sep 1939.
Jangan tulis "Versailles menyebabkan WWII" sebagai sebab tunggal, dan
jangan hapus peran Nazi/agresi.

Script VO Inggris 36 kata:
"World War Two did not start from one cause. Versailles left Germany
angry. Depression helped extremists rise. Aggression went unchecked.
Then Germany invaded Poland in 1939, and Britain and France declared war."

Storyboard:
| Time | Scene | Action | Camera/VFX | VO | Text |
|---|---|---|---|---|---|
| 0-3 | Meja peta Eropa mainan, gulungan perjanjian | Figur toy menunjuk gulungan, domino pertama goyang | Zoom cepat | World War Two did not start from one cause. | NOT ONE CAUSE |
| 3-7 | Kota toy retak, bata DEBT jatuh | Figur tertimbun bata lalu bangkit marah | Guncangan kamera | Versailles left Germany angry. Depression helped extremists rise. | ANGER + CRISIS |
| 7-11 | Peta Eropa, panah merah meluas | Figur pemimpin toy mendorong panah, yang lain diam | Orbit rendah | Aggression went unchecked. | NO ONE STOPPED IT |
| 11-15 | Garis perbatasan Polandia, tank toy menyeberang | Tank lewat garis merah, tanda 1939 jatuh | Tracking shot | Then Germany invaded Poland in 1939, and Britain and France declared war. | POLAND 1939 |

Paket prompt contoh = template A/B/C di atas diisi tabel ini, gaya
"blocky 3D toy diorama, generic cube-headed toy figures, original
characters, no logos, no brand names, no real uniforms/insignia".
Hindari simbol Nazi, wajah Hitler, dan logo apa pun; cukup figur
pemimpin toy generik dan panah peta.

## Variasi gaya selain blocky toy
Claymation diorama, paper-cut collage, low-poly 3D, anime chibi
original, felt puppet, miniature museum diorama, comic panel 3D.
Prinsip sama: karakter original konsisten, properti besar, teks sedikit.

## Checklist HP
- [ ] Fakta + sumber tertulis sebelum prompt
- [ ] Script 32-38 kata, dibaca keras pakai timer 15 detik
- [ ] Storyboard 4 beat final
- [ ] Gambar storyboard QC: panel urut, teks tidak typo, tanpa logo
- [ ] Jatah Vids dicek di akun hari itu (promo/batas berubah)
- [ ] Portrait 9:16, 1080p, durasi 15 detik terlihat sebelum generate
- [ ] Satu generate dulu, QC, baru lanjut rantai
- [ ] Subtitle area aman, label AI, caption tanpa janji hasil

## Troubleshooting
- Durasi mentok 10 detik: jalur animasi gambar; pindah jalur generate
  dengan reference, atau potong script ke 24-28 kata.
- Karakter berubah antar beat: kecilkan jumlah karakter, ulangi
  deskripsi persis, pakai satu gambar grid yang konsisten.
- Teks layar typo: kurangi teks jadi 2-3 kata, atau kosongkan teks di
  generate dan tambah subtitle di editor.
- VO berubah kata: pendekkan kalimat, eja angka sebagai kata, atau
  rekam/TTS VO terpisah di editor.
- Jatah habis: berhenti, jangan buat akun ganda untuk mengakali batas;
  lanjut bulan depan atau pakai editor non-AI.
- Menu Vids sempit di HP: mode desktop Chrome, landscape, atau
  komputer; jangan janji semua fitur ada di HP.
- Hasil ditolak filter: buang simbol/tokoh nyata/brand, buat generik.
