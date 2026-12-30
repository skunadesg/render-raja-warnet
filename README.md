# Render paralel Raja Warnet (STOK — jangan posting)

Paket render untuk repo publik `skunadesg/render-raja-warnet`:

- `render-raja-warnet-paket.zip` berisi `render.mjs`, `film.json` (17175 frame, 158 shot), `audio.m4a` (voice master tertanam + musik/SFX -6 dB, 572,5 dtk), `web/` (mesin animation-2-5d landscape + story/world + subs.json), dan `.github/workflows/render-paralel.yml`.
- Workflow: 12 bagian, maksimal 4 runner bersamaan (bagian kecil supaya tidak timeout; laju lokal kecil 0,1 fps), frame terbagi tepat sekali 0-17174. Tiap bagian diverifikasi lengkap; job gabung memverifikasi 17175 frame `00000.jpg`-`17174.jpg` lalu menggabung FFmpeg 1920x1080 30fps + `audio.m4a` menjadi `output/raja-warnet-paralel-1920x1080.mp4`.
- Bila satu bagian gagal, rerun hanya job yang gagal, jangan mengulang bagian yang sukses.
- Hasil render STOK. Dilarang posting sampai Raffi menyetujui video final. Jangan kirim ke budi.
