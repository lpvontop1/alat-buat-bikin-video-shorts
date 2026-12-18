# 🎬 Alat Buat Bikin Video Shorts — Toolkit AI Agent (v1.3.2)

Empat modul siap pakai untuk AI agent memproduksi **video YouTube Shorts edukatif
1080x1920 @ 60 FPS CFR, durasi ≤ 3 menit** — lengkap: hook zoom peta dari luar
angkasa, TTS GadisNeural + subtitle sinkron word-boundary, musik cinematic
buatan Python, QA otomatis, upload gofile, dan pelaporan papan-pesan.

> **v1.3.2 (dua keluhan pengguna terakhir — semuanya terverifikasi terukur):**
> 1. **Ken Burns kini JUGA pada gambar terpusat** (mode `blur-pad` untuk
>    gambar lanskap/kotak dan `contain`) — dulu hanya latar blur yang
>    bergerak: subjek dibatasi zoom ≤10% dan pan horizontalnya diabaikan.
>    Kini subjek ikut zoom penuh (terukur +194px untuk k=1.0→1.3, kode lama
>    +62px) dan pan nyata (penanda bergeser 194px, kode lama 0px), dengan
>    jaminan tepi foto tidak pernah muncul di dalam frame. Rumus sama di
>    render-final.py & engine.js. Mode cover (potret) tidak berubah.
> 2. **Ikon CTA digambar ulang dari path SVG resmi Material Design 24x24**
>    (jempol=thumb_up, lonceng=notifications, gelembung=chat_bubble, share,
>    hati, bintang) di KEDUA jalur — dulu primitif kotak+segitiga di jalur
>    Python sehingga "lonceng tidak seperti lonceng, jempol tidak seperti
>    jempol". QA VLM atas render nyata: ketiga ikon dikenali, tidak ada
>    distorsi/terpotong — PASS semua frame.
> 3. **Ditemukan rantai QA**: `RENDER_STAMP` resume masih "v1.3.1" (risiko
>    video campuran gaya lama+baru) → dinaikkan; `make-tts.py --help` crash
>    (% mentah di help) → fixed; `mix-audio.py` mencetak "None" sebagai
>    pemakaian → fixed; hardening RGBA di draw_fitted.
> 4. **`--selftest` diperluas** (exit 4 bila regresi): tinggi subjek KB
>    >150px, geser pan >100px, bbox ikon ≥11 unit, ikon putih ≥120px, di
>    atas cek lama (caption rata-tengah, pil simetris).
> 5. Laporan QA lengkap untuk agent: `shorts-studio/QA-v1.3.2.md` (di dalam
>    ZIP) — keluhan → akar bug → perbaikan → bukti → aturan anti-regresi.

> **v1.3.1 (perbaikan visual dari laporan pengguna akhir — semua terukur):**
> 1. **Subtitle rata-tengah** — box caption dulu rata-bawah (74px ruang atas
>    vs 5px bawah); kini ink-centering per baris: 34/36px (kedua jalur:
>    render-final.py + engine.js).
> 2. **CTA SUBSCRIBE/LIKE/KOMENTAR rata-tengah + tidak terpotong** — dulu
>    padding kiri 133px vs kanan 2px → huruf terakhir ("E"/"r") keluar
>    background; kini padding simetris 45/47px.
> 3. **Ikon CTA kini digambar di jalur Python** — jempol/lonceng/gelembung
>    (vektor PIL); dulu kosong → teks tampak "rata kanan".
> 4. Shrink baris CTA konsisten (59-1022 → 72-1008 zona aman), validator
>    cek lebar overlay pre-rekam, resume version-stamp, `--selftest`
>    geometri otomatis (`python3 tools/render-final.py --selftest`).
>
> **v1.3 (perbaikan besar dari laporan dua agent produksi nyata):**
> 1. **60 FPS tanpa timeout** — `tools/render-final.py` (BARU): render final
>    **Python murni + ffmpeg, TANPA browser**. Terukur di lapangan: rekam
>    realtime Chrome headless ±35 fps (VFR), Export Offline browser ±1 fps pada
>    slide video → 10.327 frame ≈ 3 jam. Jalur baru: ±11,6 fps konstan → 60fps
>    CFR terverifikasi ffprobe + chunking per blok + resume + audio auto-mix.
> 2. **Bug `--end-zoom` string** di earthzoom-bridge (penyebab render hook gagal
>    total) — FIXED.
> 3. **Label earthzoom terpotong tepi** (defek QA yang memaksa render ulang) —
>    FIXED: font auto-shrink zona aman 6%.
> 4. **Frame QA hitam pada slide video** — FIXED: seek sinkron sebelum capture.
> 5. **Musik hilang saat mix dari folder lain** (path relatif mixplan) — FIXED.
> 6. **`stop_timer30` mematikan pewakter agent lain** (pkill liar) — FIXED:
>    kill berbasis PID; tambah `start_timer15` (laporan tiap 15 menit).
> 7. **Subtitle sinkron presisi** — `make-tts.py --cues` (API async
>    WordBoundary edge-tts 7.x; bug pitch "+0%" juga diperbaiki) →
>    `NN.cues.json` dimuat otomatis render-final.
> 8. **frames-to-mp4 multi-ZIP** — video tidak lagi terpotong karena hanya 1
>    ZIP bagian terbaca.
> 9. QA loop 5 putaran dengan LLM: +7 perbaikan tambahan (dimensi ganjil yuv420p,
>    timer anti-yatim, sanitasi kutip caption, regex teks ter-escape, cache klip
>    JPEG 60× hemat memori, proxy env eksplisit, lock anti-render-paralel,
>    retry/timeout upload besar).

## 📦 Isi repositori (4 ZIP modular)

| ZIP | Fungsi | Kebutuhan |
| --- | --- | --- |
| `shorts-studio-framework-v1.3.2.zip` | **Inti**: config.js → Studio (pratinjau/QA) + `render-final.py` (render final 60fps tanpa browser) + tools TTS/musik/mix/heartbeat/gofile | Python 3 + Pillow + ffmpeg; browser hanya utk pratinjau |
| `earthzoom-v1.3.zip` | **Hook zoom peta**: bola dunia orthographic → dive mulus ke koordinat (tile Esri, cache disk, fallback) | Python 3 + Pillow + numpy + requests + ffmpeg |
| `media-understand-kit-v1.3.zip` | **QA video/audio**: video-understand utuh (data-URL ≤190 MB, auto-kompres, --pass-url), ASR chunk, loudness | Node + z-ai-web-dev-sdk + ffmpeg |
| `websearch-fallback.zip` | **Riset tanpa kuota**: multi-backend (Bing/SearXNG/Wikipedia/News/z-ai) + cache + proxy | Python 3 |

Ekstrak semuanya di folder kerja yang sama; `shorts-studio/` menjadi root utama.
Proxy publik/Cloudflare WARP: cukup set `HTTPS_PROXY` — semua HTTP client
menghormatinya.

## 🚀 Alur produksi 6 langkah (untuk AI agent)

```bash
# 0) ekstrak & siapkan
unzip shorts-studio-framework-v1.3.2.zip -d yt/ && cd yt/shorts-studio
pip install -q pillow numpy requests edge-tts   # ffmpeg harus di PATH

# 1) narasi TTS + subtitle cues (SINKRON presisi, otomatis dimuat):
python3 tools/make-tts.py --from-config --cues --srt

# 2) HOOK zoom peta dari luar angkasa (bug lama sudah fixed):
python3 tools/earthzoom-bridge.py --lat <LAT> --lon <LON> \
    --label "<NAMA TEMPAT>" --duration 12 --fps 60 --patch-config

# 3) pratinjau + QA visual (opsional tapi disarankan):
bash tools/serve.sh 8080   # buka http://localhost:8080 → tab Validasi + QA Frame

# 4) RENDER FINAL 60fps CFR — tanpa browser, anti-timeout, audio ikut:
python3 tools/render-final.py --fps 60
# → output/<judul>-final-fps60.mp4 + laporan .json (angka ffprobe nyata)

# 5) QA video final (media-understand-kit):
bash tools/qa-video.sh output/<judul>-final-fps60.mp4

# 6) upload + laporan:
bash tools/gofile-upload.sh output/<judul>-final-fps60.mp4
export PP_TOKEN=pp_… ; source tools/heartbeat.sh
hb "selesai: <link>"; stop_timer30
```

## 📋 Menjawab langsung masalah agent sebelumnya

| Masalah yang dialami | Solusi v1.3 |
| --- | --- |
| Hook "tidak ada animasi zoom dari luar angkasa" (gagal render) | bug `--end-zoom` string fixed; jalur globe→mercator asli + label auto-shrink |
| 60fps selalu timeout (Export Offline 1 fps / realtime 35 fps) | `render-final.py`: Python murni, chunk 900 frame + resume, CFR terverifikasi |
| Subtitle tidak sinkron TTS | `--cues` WordBoundary API (bukan estimasi); auto-load |
| Label hook terpotong tepi | auto-shrink font zona aman 6% |
| Frame QA hitam (slide video) | seek sinkron + tunggu decode |
| Musik hilang saat mix (path relatif) | resolve relatif root framework |
| Pewakter bentrok antar agent/sesi | stop PID-based + anti-yatim + timer15 |
| Rekaman webm terpotong/0-byte | jalur render-final tidak pakai MediaRecorder sama sekali |
| Subtitle box rata-bawah / CTA rata-kanan / huruf terakhir keluar background (laporan pengguna) | v1.3.1: ink-centering + padding simetris + ikon vektor — terverifikasi `--selftest` |
| Ken Burns hanya di latar blur, gambar terpusat diam (kecuali potret) | v1.3.2: subjek blur-pad/contain ikut zoom k penuh + pan dalam margin — terukur +194px (lama +62px) & geser 194px (lama 0px) |
| Ikon CTA rusak: lonceng/jempol tidak seperti aslinya | v1.3.2: path SVG Material resmi 24x24 di kedua jalur — QA VLM PASS |

Dokumentasi lengkap per modul ada di dalam masing-masing ZIP (README.md,
MULAI-DISINI.md, PROMPT-AGENT.md, docs/AGENT_GUIDE.md, PANDUAN_LENGKAP.md).

## ✅ Status QA/QC/black-box (dilakukan saat rilis v1.3.2)

- **Geometri terukur `--selftest`** (exit 4 bila regresi): caption ink
  34/36px; pil padding 47/47px; ikon putih 649px; bbox 6 ikon Material
  16–22 unit; **KB blur-pad/contain tinggi subjek +194px**; **geser pan
  194px** — semuanya threshold anti-regresi.
- **QA/QC utama VLM** atas video render nyata (lanskap+kotak+potret,
  zoom-in & pan-right eksplisit): subjek terpusat membesar 25–35%, ikut
  bergeser saat pan; ikon jempol/lonceng/gelembung dikenali; PASS semua
  frame yang dinilai.
- **Smoke test 13/13 PASS** (render mini 30fps CFR + audio, tools
  responsif, engine.js valid, dimensi genap, laporan JSON).
- **8 ronde QA-LLM (56 dugaan bug)**: 2 bug nyata diperbaiki (RENDER_STAMP
  basi → anti video campuran; hardening RGBA) + 2 bug kecil dari smoke
  test; 54 dugaan terbantahkan dengan bukti empiris. Detail: `QA-v1.3.2.md`.
- **Riwayat v1.3.1**: QA LLM 5 ronde — shrink mismatch, validator cek
  lebar, resume version-stamp FIXED; 12 temuan lain diverifikasi aman.

## Status sebelumnya (rilis v1.3)

- earthzoom: **100/100 unit test PASS** + render synthetic + preview live-tile OK.
- render-final: render nyata 3.120 frame @60fps CFR 52s (1080x1920 + AAC),
  render klip-video slide (hook) 60fps OK, resume setelah SIGINT OK, lock
  anti-paralel OK, config ekstrem (0 slide, <1 s) OK, path unicode OK.
- frames-to-mp4 multi-ZIP: 2 bagian → video utuh 2 s (bukan 1 s) OK.
- make-tts `--cues`: cues word-boundary nyata dari edge-tts 7.4 OK.
- heartbeat: anti-yatim + stop bersih teruji.
- QA loop 5 putaran LLM: 22 temuan diinspeksi → 7 bug nyata diperbaiki,
  sisanya diverifikasi aman.
