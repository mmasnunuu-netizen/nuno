---
name: code-to-video
description: Membuat video vertikal bergaya animasi storytelling (karakter stick-figure berbadan kacang 2D di atas latar 3D, subtitle satu kata per layar, potongan cepat) sepenuhnya lewat kode, meniru video referensi. Gunakan skill ini setiap kali pengguna meminta "code to video", membuat video dari kode/script, video animasi TikTok/Reels/Shorts bergaya penjara-bank-tunnel, video penjelasan dengan beberapa karakter dan POV, atau video yang disinkronkan dengan narasi mp3 (misalnya dari ElevenLabs), walaupun pengguna tidak menyebut gaya atau format secara eksplisit.
---

# Code to Video

Skill ini menghasilkan video **9:16 berdurasi ±60–75 detik** dengan gaya yang sama dengan video referensi: karakter 2D sederhana (kepala bulat putih, badan seperti kacang, tangan-kaki garis tipis) yang bermain di dalam latar bergaya 3D, diceritakan lewat narasi suara dan subtitle satu kata per layar. Seluruh frame dibuat dengan kode, lalu dirangkai dengan ffmpeg.

## 0. Aturan "100% sama"

Yang harus identik dengan referensi: format video, gaya karakter, palet warna, gaya subtitle (posisi, font, outline, ritme per kata), ritme potongan, jenis sudut kamera, struktur cerita, dan karakter audio.

Yang **tidak** boleh ikut disalin: watermark TikTok, nama akun (`@user...`) di pojok kanan bawah, dan end card TikTok hitam di ujung video (kedua hal itu ditambahkan platform saat video diunduh, bukan bagian konten). Video berakhir tepat di beat cerita terakhir.

Kalau ada bagian yang tidak bisa dicapai persis (mis. render 3D fotorealistis), pakai fallback di bagian 7 dan katakan kepada pengguna apa yang berbeda. Jangan diam-diam menurunkan kualitas.

## 1. Spesifikasi teknis output

| Parameter | Nilai |
|---|---|
| Resolusi | 576×1024 (9:16). Boleh render 1080×1920 selama proporsi dan posisi relatif sama |
| Frame rate | 30 fps (constant) |
| Durasi | ±71 detik (rentang aman 60–75 detik), mengikuti panjang narasi |
| Video codec | H.264 (`libx264`, `yuv420p`), bitrate ±0,9 Mbps pada 576×1024 |
| Audio codec | AAC, 44,1 kHz, stereo |
| Level audio | rata-rata ±−13 dB (`mean_volume`), puncak 0 dB. Suara terdengar keras dan padat |
| Jumlah potongan | ±24 shot dalam 71 detik (rata-rata ±3 detik per shot) |

## 2. Gaya visual

### 2.1 Karakter (2D, di atas latar 3D)

- **Kepala:** lingkaran putih besar, outline hitam tebal. Wajah minimalis: mata titik atau garis, alis, mulut garis atau terbuka. Ekspresi ekstrem diperbolehkan (mata tertutup `> <` saat tertawa, mulut menganga saat kaget).
- **Badan:** bentuk kacang/telur berwarna solid dengan satu resleting dan satu saku dada.
- **Anggota gerak:** garis hitam tipis (tangan dan kaki), tanpa tangan berjari. Tangan memegang properti lewat menempel pada properti.
- **Outline:** hitam, tebal dan konsisten pada semua karakter.
- **Gerak:** goyang ringan (bobbing), squash and stretch kecil, kepala miring saat bereaksi. Karakter boleh ditumpuk (satu berdiri di atas kepala yang lain).

Peran karakter di referensi (gunakan sebagai pola, ganti sesuai topik):

| Peran | Ciri khas |
|---|---|
| Tokoh utama | Baju oranye, rambut jambul runcing oranye. Saat beraksi memakai topeng mata hitam dan lampu kepala |
| Sipir/penjaga | Topi biru dongker dengan lencana bintang emas, kacamata hitam bingkai emas, kumis, seragam gelap |
| Detektif/bos | Topi cokelat, jas cokelat, dasi merah |
| Figuran | Topi/beanie abu-abu, kacamata bulat |

Setiap karakter punya warna dan atribut yang dipertahankan di seluruh video agar penonton bisa membedakan POV dengan cepat.

### 2.2 Latar (bergaya 3D, pencahayaan realistis)

Latar punya perspektif, tekstur, dan bayangan nyata, sehingga kontras dengan karakter yang datar. Lokasi di referensi:

1. **Sel penjara:** ranjang susun, lantai merah-oranye, ember oranye, sekop, rak buku kecil, cahaya jendela dari samping.
2. **Penampang bawah tanah (cutaway samping):** lapisan tanah oranye, fosil dinosaurus, permata dan tulang kecil, terowongan menyala oranye terang.
3. **Brankas bank:** pintu bundar emas besar dengan pengukur di atasnya, karung uang bertanda `$`, troli hijau, loker deposit hijau gelap, tumpukan uang.
4. **Koridor penjara:** lorong abu-abu panjang, jeruji, toilet di sel.
5. **Monitor CCTV:** layar tabung dengan teks `CAM 24` dan `● REC`.
6. **Ruang scanner:** conveyor, kotak biru-hijau, monitor dengan tulisan `CLEAN`.
7. **Halaman penjara:** tembok bata krem, daun maple oranye menjuntai, rak merah berisi peti warna-warni.

Tekstur sederhana dibolehkan, tetapi pencahayaan (arah cahaya, bayangan, gradasi) wajib terlihat.

### 2.3 Palet

Dominan **oranye hangat** (baju, tanah, lantai sel) berlawanan dengan **abu-biru dingin** (dinding, koridor) dan **emas** (brankas). Brankas dan bagian bawah tanah lebih gelap dan kontras tinggi. Ruang scanner dan halaman lebih terang.

## 3. Subtitle (paling penting untuk dibuat persis)

- **Satu kata per layar.** Tidak pernah dua kata sekaligus. Kata berganti mengikuti ucapan narator.
- **Huruf kapital semua** (`TEROWONGAN`, bukan `Terowongan`).
- **Font:** sans-serif bulat, tebal (Baloo 2 ExtraBold, Lilita One, atau Fredoka Bold sebagai pengganti terdekat).
- **Warna:** isi putih, outline hitam tebal (±4 px pada lebar 576), sedikit bayangan jatuh.
- **Posisi:** rata tengah horizontal, **vertikal ±75% tinggi layar** (y ≈ 770–780 dari 1024). Tidak berpindah antar shot.
- **Ukuran:** tinggi huruf kapital ±28 px pada 576×1024 (skala proporsional kalau resolusi berubah). Kata panjang tidak boleh keluar dari 90% lebar layar.
- **Timing:** ±0,35–0,6 detik per kata, muncul tepat saat kata diucapkan, tanpa animasi masuk yang mencolok (boleh pop-scale 1,0→1,08 dalam 3 frame).
- Subtitle tampil terus selama narasi dan tidak ditutupi elemen apa pun.

## 4. Struktur cerita dan ritme

Cerita bergerak sebagai rangkaian aksi visual berturut-turut, tanpa jeda, tanpa judul, tanpa intro logo.

1. **Hook (0–3 detik):** langsung aksi tokoh utama dalam close-up (di referensi: tokoh membawa sekop di selnya).
2. **Setup (3–15 detik):** tunjukkan tujuan dan caranya lewat visual (penampang tanah, tujuan akhir yang megah seperti brankas).
3. **Aksi dan pelaksanaan (15–40 detik):** hasil aksi, reaksi karakter lain, hampir ketahuan, trik penyamaran.
4. **Tegangan (40–60 detik):** sudut pandang karakter lawan (sipir), CCTV, pemeriksaan, close-up ekstrem wajah.
5. **Penutup (60–71 detik):** hasil akhir dan karakter baru atau lokasi baru yang menutup cerita. Berhenti tegas di kalimat terakhir.

Aturan ritme:

- Potong ke shot baru setiap **2–4 detik**; sesekali shot sangat pendek (0,4–1,5 detik) untuk dampak, dan paling lama ±7 detik.
- Setiap potongan harus berganti sesuatu yang terlihat: lokasi, sudut kamera, atau karakter.
- Kalimat narasi dan aksi visual dicocokkan: kata kunci (mis. "merampok", "sekop", "penjara") muncul bersamaan dengan visual yang menunjukkannya.
- Gunakan beberapa **POV karakter** secara bergantian (tokoh utama, sipir, kamera CCTV). Tiap pergantian POV diberi potongan jelas.

## 5. Bahasa kamera

Siapkan fungsi untuk setiap tipe shot dan variasikan berurutan agar tidak monoton:

| Shot | Isi |
|---|---|
| Wide | Seluruh ruangan, karakter kecil di tengah (brankas, halaman, penampang tanah) |
| Medium two-shot | Dua karakter berdiri berdampingan bereaksi |
| Close-up ekstrem | Wajah memenuhi 60–80% lebar layar (sipir, bandit bertopeng) |
| Low/high angle | Dari lubang di lantai, dari atas ranjang |
| POV orang pertama | Ujung sekop atau jeruji dari mata karakter |
| Dolly | Bergerak maju di koridor, push-in perlahan |
| Cutaway samping | Penampang tanah, terowongan, benda terkubur |
| Monitor-in-scene | Tampilan CCTV atau layar scanner dalam adegan |

Gerak kamera selalu halus: push-in 3–8%, pan pelan, atau parallax antar lapisan. Tidak ada shake kecuali untuk benturan.

## 6. Audio

- Narasi suara **terus-menerus** dengan hampir tanpa jeda (di referensi hanya ±1 jeda panjang). Gaya bercerita energik, bahasa Indonesia santai.
- Jika pengguna memberi file narasi (mp3, mis. dari ElevenLabs), **pakai file itu apa adanya** sebagai sumber waktu. Durasi video mengikuti durasi mp3 (+0,3 detik di akhir), bukan sebaliknya.
- Normalisasi akhir: kompresi ringan dan limiter agar rata-rata ±−13 dB, tanpa clipping di atas 0 dB.
- Efek suara dan musik latar hanya ditambahkan bila pengguna memintanya. Hasil analisis belum bisa memastikan ada tidaknya musik di referensi.

## 7. Alur kerja code-to-video

Prinsip utama: **renderer deterministik**. `render_frame(t)` selalu menghasilkan frame yang sama untuk waktu `t` yang sama. Jangan menyimpan state antar frame.

### Langkah

1. **Terima input:** topik/naskah, daftar karakter, dan (opsional) narasi mp3. Bila topik ada tetapi naskah belum, tulis narasi pendek (±150–190 kata untuk ±70 detik) dalam bahasa pengguna.
2. **Dapatkan waktu per kata:**
   - Ada mp3: jalankan transkripsi dengan timestamp per kata (Whisper atau forced alignment) bila tersedia.
   - Alat tidak tersedia: alokasikan waktu proporsional dengan jumlah huruf per kata di antara jeda yang terdeteksi `ffmpeg -af silencedetect=noise=-35dB:d=0.3`, lalu laporkan bahwa timing adalah perkiraan.
3. **Tulis shot list** (JSON) yang memetakan rentang kata ke shot: lokasi, kamera, karakter, aksi, durasi 2–4 detik, memenuhi ritme bagian 4.
4. **Bangun aset:** fungsi `draw_character(name, pose, expression)`, fungsi tiap lokasi (bagian 2.2), dan kumpulan properti.
5. **Render frame** per shot ke PNG (30 fps) lalu tumpuk subtitle sebagai lapisan paling atas.
6. **Rangkai** dengan ffmpeg dan tempel audio.
7. **QA** memakai daftar periksa di bawah.

### Opsi teknologi (pilih yang tersedia di lingkungan)

- **Python + Pillow/pycairo + numpy** untuk karakter 2D dan subtitle; latar 3D dibuat dengan proyeksi perspektif sederhana atau `three.js` yang di-screenshot lewat Playwright. Pilihan paling portabel.
- **HTML/CSS/SVG + Playwright**: satu halaman per shot, atur `t` lewat JS, screenshot tiap frame.
- **Remotion (React)** bila Node dan jaringan tersedia.

**Fallback latar 3D:** bila 3D asli tidak mungkin, gunakan lantai berperspektif (garis menuju titik hilang), gradasi cahaya, bayangan lembut di bawah karakter, dan vignette. Tetap gelap-kontras di brankas dan terang di ruang scanner.

### Skema shot list

```json
{
  "fps": 30,
  "size": [576, 1024],
  "audio": "narasi.mp3",
  "shots": [
    {
      "id": 1,
      "start": 0.0,
      "end": 2.5,
      "location": "cell",
      "camera": {"type": "closeup", "move": "push_in", "amount": 0.05},
      "characters": [{"name": "prisoner", "pose": "hold_shovel", "expression": "determined"}],
      "words": [{"w": "TEROWONGAN", "t0": 0.3, "t1": 0.9}]
    }
  ]
}
```

### Subtitle satu kata (potongan kode)

```python
from PIL import Image, ImageDraw, ImageFont

W, H = 576, 1024
FONT = ImageFont.truetype("Baloo2-ExtraBold.ttf", 56)  # ganti ke font bulat tebal yang tersedia

def draw_word(frame, word):
    d = ImageDraw.Draw(frame)
    word = word.upper()
    cx, cy = W // 2, int(H * 0.755)
    # kecilkan font bila melewati 90% lebar
    size = 56
    while d.textlength(word, font=FONT.font_variant(size=size)) > W * 0.9:
        size -= 2
    f = FONT.font_variant(size=size)
    d.text((cx + 2, cy + 3), word, font=f, anchor="mm", fill=(0, 0, 0, 160))      # bayangan
    d.text((cx, cy), word, font=f, anchor="mm", fill="white",
           stroke_width=4, stroke_fill="black")
    return frame

def word_at(words, t):
    for w in words:
        if w["t0"] <= t < w["t1"]:
            return w["w"]
    return None
```

### Perakitan ffmpeg

```bash
ffmpeg -y -framerate 30 -i frames/%05d.png -i narasi.mp3 \
  -c:v libx264 -pix_fmt yuv420p -b:v 900k -r 30 \
  -c:a aac -ar 44100 -ac 2 -af "loudnorm=I=-14:TP=-0.5,alimiter=limit=0.95" \
  -shortest -movflags +faststart output.mp4
```

## 8. Daftar periksa QA (wajib sebelum menyerahkan)

- [ ] 9:16, 30 fps, H.264 + AAC 44,1 kHz stereo.
- [ ] Durasi sesuai narasi (±0,3 detik), tidak ada frame hitam di awal atau akhir.
- [ ] Rata-rata 2–4 detik per shot; tidak ada shot statis lebih dari ±7 detik.
- [ ] Subtitle: satu kata, kapital, putih dengan outline hitam, di ±75% tinggi, selalu sinkron dengan ucapan.
- [ ] Tidak ada watermark atau username platform di video, dan tidak ada end card.
- [ ] Karakter konsisten (warna dan atribut sama sepanjang video), setiap POV jelas.
- [ ] Ada variasi shot: minimal satu wide, satu close-up ekstrem, satu POV, satu cutaway, dan satu monitor-in-scene.
- [ ] Ambil 8–12 frame sampel, lihat langsung, dan cocokkan dengan bagian 2–3 sebelum dikirim.

## 9. Cara melaporkan hasil ke pengguna

Sebutkan singkat: file keluaran, durasi, jumlah shot, apakah timing kata berasal dari alignment sungguhan atau perkiraan, dan bagian mana yang menggunakan fallback. Jangan mengklaim hasil identik piksel dengan referensi bila ada bagian yang menggunakan fallback.

## 10. Batas analisis referensi

Spesifikasi di atas diambil dari analisis video referensi (metadata, deteksi potongan, sampel frame setiap 2 detik, dan satu frame penuh untuk gaya subtitle). Yang belum bisa dipastikan: transkrip suara persis (audio tidak ditranskripsi), nama font asli, dan ada tidaknya musik latar. Untuk pengguna yang menginginkan kemiripan lebih tinggi, minta mereka menyediakan transkrip narasi atau nama font yang dipakai.
