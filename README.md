# 🎬 Alat Buat Bikin Video Shorts — Toolkit AI Agent (v1.3)

Empat modul siap pakai untuk AI agent memproduksi **video YouTube Shorts edukatif
1080x1920 @ 60 FPS CFR, durasi ≤ 3 menit** — lengkap: hook zoom peta dari luar
angkasa, TTS GadisNeural + subtitle sinkron word-boundary, musik cinematic
buatan Python, QA otomatis, upload gofile, dan pelaporan papan-pesan.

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
| `shorts-studio-framework-v1.3.zip` | **Inti**: config.js → Studio (pratinjau/QA) + `render-final.py` (render final 60fps tanpa browser) + tools TTS/musik/mix/heartbeat/gofile | Python 3 + Pillow + ffmpeg; browser hanya utk pratinjau |
| `earthzoom-v1.3.zip` | **Hook zoom peta**: bola dunia orthographic → dive mulus ke koordinat (tile Esri, cache disk, fallback) | Python 3 + Pillow + numpy + requests + ffmpeg |
| `media-understand-kit-v1.3.zip` | **QA video/audio**: video-understand utuh (data-URL ≤190 MB, auto-kompres, --pass-url), ASR chunk, loudness | Node + z-ai-web-dev-sdk + ffmpeg |
| `websearch-fallback.zip` | **Riset tanpa kuota**: multi-backend (Bing/SearXNG/Wikipedia/News/z-ai) + cache + proxy | Python 3 |

Ekstrak semuanya di folder kerja yang sama; `shorts-studio/` menjadi root utama.
Proxy publik/Cloudflare WARP: cukup set `HTTPS_PROXY` — semua HTTP client
menghormatinya.

## 🚀 Alur produksi 6 langkah (untuk AI agent)

```bash
# 0) ekstrak & siapkan
unzip shorts-studio-framework-v1.3.zip -d yt/ && cd yt/shorts-studio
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

Dokumentasi lengkap per modul ada di dalam masing-masing ZIP (README.md,
MULAI-DISINI.md, PROMPT-AGENT.md, docs/AGENT_GUIDE.md, PANDUAN_LENGKAP.md).

## ✅ Status QA/QC/black-box (dilakukan saat rilis v1.3.1)

- **Geometri visual terukur pasca-fix**: caption ink 34/36px (dulu 74/5),
  pil padding 45/47px (dulu 133/2), ikon terdeteksi (182 piksel), baris CTA
  dalam zona aman 72-1008px (dulu 59-1022) — otomatis via
  `render-final.py --selftest` (exit 4 bila regresi).
- **QA LLM 5 ronde** pasca-fix visual: shrink mismatch FIXED, validator cek
  lebar FIXED, resume version-stamp FIXED, 12 temuan lain diverifikasi aman
  (stroke, emoji/CJK, ikon sub-piksel, scale 0.5, alpha linear, overlay
  panjang, manifest, watermark, dsb).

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
