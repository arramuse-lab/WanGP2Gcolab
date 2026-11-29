# WanGP2Gcolab

![WanGP2Gcolab - AI video generation with WanGP on a Google Colab GPU](assets/hero.webp)

Generate AI video with WanGP on a Google Colab GPU through the Colab CLI, then assemble and caption the result with ffmpeg.

This is useful when built-in AI video generation is blocked for your account or region. WanGP is an open-source video generation program based on the Wan models. It runs on a Colab Tesla T4 GPU, so you only pay in Colab compute units, and the output is a real moving video from a still image.

## What you need

- A Google account with Colab compute units. A fresh account starts near 200 units.
- `google-colab-cli` 0.8.0 or newer.
- `ffmpeg` on the machine that assembles the final video.
- A still image for each scene, plus a short English prompt describing the motion.

## Quick start

```bash
# 1. Install the CLI in a venv (system pip is blocked by PEP 668)
python3 -m venv ~/venvs/colab-cli
~/venvs/colab-cli/bin/pip install google-colab-cli keyrings.alt

# 2. Sign in and check the balance
~/venvs/colab-cli/bin/colab usage

# 3. Create a GPU session (Tesla T4, about 1.24 units per hour)
~/venvs/colab-cli/bin/colab new

# 4. Open an SSH shell to the runtime (one session at a time)
~/venvs/colab-cli/bin/colab ssh -i ~/.ssh/id_ed25519.pub -- "nvidia-smi"
```

## Install WanGP

Run these commands inside the runtime over SSH.

```bash
cd /content
git clone https://github.com/deepbeepmeep/WanGP.git
cd WanGP

# setup.py needs python3.11; the runtime only ships 3.12 and 3.13
pip install -q uv
uv python install 3.11
ln -sf $(uv python find 3.11) /usr/local/bin/python3.11

# T4 is Turing, same generation as RTX 20. Auto profile fails on T4.
python3 setup.py install --env venv --auto --profile RTX_20
```

## Run the server

```bash
cd /content/WanGP
echo '--share' > scripts/args.txt
PYTHONUNBUFFERED=1 setsid nohup bash scripts/run.sh > /content/wangp-share.log 2>&1 < /dev/null &
```

Check it is up from inside the runtime:

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:7860/
```

## Generate video

- Use the Wan 2.1 1.3B image-to-video model on a T4. Do not use a 14B model, the VRAM is not enough.
- The first generation downloads the model from HuggingFace, several gigabytes.
- Generate short clips of 2 to 3 seconds each at 480x832 or 512x896, one clip per scene, from a still image plus a plain English prompt describing the motion.
- Generate with no text inside the AI video. AI video garbles on-screen text. Add all text later with ffmpeg.
- Upload inputs with `colab upload` and download finished clips with `colab download`.

## Assemble and caption

Concatenate the clips in scene order with ffmpeg, scale to 720x1280 at 30 fps, and add banners, pills and price text with ffmpeg drawtext (DejaVu Sans Bold). Keep the text plain, no emoji, no decorative symbols, no em dash. Never copy garbled text from a reference video into the captions. Fix AI typos to the correct words first.

A reusable 12 second vertical ad structure (hook, set showcase, two product close-ups, closing hero) with per-clip prompts is in `references/ad-structure-12s.md`.

## Verify

Check the finished video with ffprobe for duration and resolution, then extract frames at several seconds and read them. Confirm the character is visible, the face is uncovered, the text is readable, and the position changes between frames so the motion is real.

## Known issues

- `colab new` fails with HTTP 411 Length Required. The egress proxy drops Content-Length 0 on empty POSTs. Patch `colab_cli/client.py` so `_post_assignment` passes `data=b"{}"` instead of an empty body. Reapply the patch after any reinstall or upgrade of the package.
- `colab ssh` needs the explicit key flag `-i ~/.ssh/id_ed25519.pub`, otherwise SSH fails with Permission denied. Only one SSH session can be active at a time.
- `colab exec` needs `COLAB_CLI_REQUEST_TIMEOUT=180` for long calls. The default 10 second read timeout is too short.
- Never kill processes with a broad pkill pattern on the runtime. A pattern like `run[.]sh$` also matches Colab's own `/datalab/run.sh` supervisor and restarts the container, wiping `/content` including a finished WanGP install. Kill by exact PID only.
- The runtime is ephemeral. A restart wipes `/content`, so save models and finished clips to Google Drive with `colab drivemount` or download them promptly.
- No browser link is available from this setup. The Gradio share tunnel fails with frpc login failed, the Colab port proxy returns 404 for the port, and `serve_kernel_port_as_window` returns a Javascript object with no printable URL. Generate headless through the Gradio API from inside the runtime and deliver finished video files.

## Costs

A Tesla T4 burns about 1.24 compute units per hour. From 200 units that is roughly 160 hours of GPU time. Each short clip takes a few minutes to generate once the model is downloaded.

## Files

- `SKILL.md` — the full method, written for an AI agent.
- `skill.yaml` — name, title and description for skill search.
- `references/ad-structure-12s.md` — scene plan and per-clip prompts for a 12 second vertical skincare ad.
- `README.md` — this file.

## Bahasa Indonesia

WanGP2Gcolab adalah cara membuat video AI dengan WanGP di GPU Google Colab lewat Colab CLI, lalu merakit dan memberi teks dengan ffmpeg. Cara ini berguna saat pembuatan video AI bawaan diblokir untuk akun atau wilayah pengguna.

### Yang dibutuhkan

- Akun Google dengan compute unit Colab. Akun baru mulai sekitar 200 unit.
- `google-colab-cli` 0.8.0 atau lebih baru.
- `ffmpeg` di mesin yang merakit video akhir.
- Satu foto diam untuk tiap adegan, plus prompt bahasa Inggris singkat yang menjelaskan gerakannya.

### Mulai cepat

```bash
# 1. Pasang CLI di venv (pip sistem diblokir oleh PEP 668)
python3 -m venv ~/venvs/colab-cli
~/venvs/colab-cli/bin/pip install google-colab-cli keyrings.alt

# 2. Masuk dan cek saldo
~/venvs/colab-cli/bin/colab usage

# 3. Buat sesi GPU (Tesla T4, sekitar 1,24 unit per jam)
~/venvs/colab-cli/bin/colab new

# 4. Buka shell SSH ke runtime (satu sesi dalam satu waktu)
~/venvs/colab-cli/bin/colab ssh -i ~/.ssh/id_ed25519.pub -- "nvidia-smi"
```

### Pasang WanGP

Jalankan perintah ini di dalam runtime lewat SSH.

```bash
cd /content
git clone https://github.com/deepbeepmeep/WanGP.git
cd WanGP

# setup.py butuh python3.11; runtime hanya membawa 3.12 dan 3.13
pip install -q uv
uv python install 3.11
ln -sf $(uv python find 3.11) /usr/local/bin/python3.11

# T4 itu Turing, seangkatan dengan RTX 20. Profil Auto gagal di T4.
python3 setup.py install --env venv --auto --profile RTX_20
```

### Menjalankan server

```bash
cd /content/WanGP
echo '--share' > scripts/args.txt
PYTHONUNBUFFERED=1 setsid nohup bash scripts/run.sh > /content/wangp-share.log 2>&1 < /dev/null &
```

Cek server sudah jalan dari dalam runtime:

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:7860/
```

### Membuat video

- Pakai model Wan 2.1 1.3B image-to-video di T4. Jangan pakai model 14B karena VRAM tidak cukup.
- Generate pertama mengunduh model dari HuggingFace, beberapa gigabyte.
- Buat klip pendek 2 sampai 3 detik tiap adegan, 480x832 atau 512x896, satu klip per adegan, dari foto diam plus prompt bahasa Inggris sederhana yang menjelaskan gerakannya.
- Generate tanpa teks di dalam video AI. Video AI membuat teks jadi rusak. Semua teks ditambahkan belakangan dengan ffmpeg.
- Upload input dengan `colab upload` dan unduh klip jadi dengan `colab download`.

### Merakit dan memberi teks

Gabungkan klip sesuai urutan adegan dengan ffmpeg, ubah ukuran ke 720x1280 pada 30 fps, lalu tambahkan banner, pill dan teks harga dengan ffmpeg drawtext (DejaVu Sans Bold). Teks dibuat polos, tanpa emoji, tanpa simbol dekoratif, tanpa em dash. Jangan pernah menyalin teks rusak dari video referensi ke caption. Perbaiki dulu typo AI menjadi kata yang benar.

Struktur iklan vertikal 12 detik yang bisa dipakai ulang (hook, showcase set, dua close up produk, closing hero) beserta prompt per klip ada di `references/ad-structure-12s.md`.

### Memeriksa hasil

Periksa video jadi dengan ffprobe untuk durasi dan resolusi, lalu ekstrak frame di beberapa detik dan baca frame tersebut. Pastikan karakter terlihat, wajah tidak tertutup, teks terbaca, dan posisi berubah antar frame sehingga gerakannya nyata.

### Masalah yang sudah diketahui

- `colab new` gagal dengan HTTP 411 Length Required. Proxy egress membuang Content-Length 0 pada POST kosong. Perbaiki `colab_cli/client.py` supaya `_post_assignment` mengirim `data=b"{}"` bukan body kosong. Terapkan lagi perbaikan ini setelah reinstall atau upgrade paket.
- `colab ssh` butuh flag key eksplisit `-i ~/.ssh/id_ed25519.pub`, kalau tidak SSH gagal dengan Permission denied. Hanya satu sesi SSH yang bisa aktif dalam satu waktu.
- `colab exec` butuh `COLAB_CLI_REQUEST_TIMEOUT=180` untuk panggilan lama. Batas baca bawaan 10 detik terlalu pendek.
- Jangan pernah mematikan proses dengan pola pkill yang luas di runtime ini. Pola seperti `run[.]sh$` ikut mengenai supervisor Colab sendiri `/datalab/run.sh` dan me-restart container, menghapus `/content` termasuk install WanGP yang sudah selesai. Matikan hanya dengan PID yang persis.
- Runtime bersifat sementara. Restart menghapus `/content`, jadi simpan model dan klip jadi ke Google Drive dengan `colab drivemount` atau unduh segera.
- Tidak ada link browser yang bisa dibuat dari setup ini. Tunnel share Gradio gagal dengan frpc login failed, port proxy Colab mengembalikan 404 untuk port tersebut, dan `serve_kernel_port_as_window` mengembalikan objek Javascript tanpa URL yang bisa dibagikan. Generate tanpa tampilan lewat Gradio API dari dalam runtime dan kirim file video yang sudah jadi.

### Biaya

Tesla T4 memakai sekitar 1,24 compute unit per jam. Dari 200 unit itu sekitar 160 jam waktu GPU. Tiap klip pendek butuh beberapa menit untuk di-generate setelah model terunduh.

## License

MIT. WanGP and the Wan models keep their own licenses. See the WanGP repository for details.
