# Mesin game Kirana (kode sumber perubahan)

Kirana menjalankan versi ubahan dari [Horizon](https://github.com/horizon-rust/horizon)
(Minecraft Java Edition 26.3 dalam Rust, GNU LGPL-3.0-or-later) sebagai program terpisah.
Repo ini berisi **semua perubahan Kirana pada mesin itu**, sebagai patch (`git format-patch`) di
atas commit upstream `239cc6ff` (2026-12-15, lihat `BASE`), di bawah lisensi yang sama (LGPL-3.0-or-later, lihat
`LICENSE`). Launcher Kirana sendiri adalah program lain dan bukan bagian dari repo ini.

This is the source of Kirana's changes to its game engine, a modified build of Horizon
(LGPL-3.0-or-later): the patches in `patches/` apply on top of upstream commit `239cc6ff` (see `BASE`).

## Build

```sh
git clone https://github.com/horizon-rust/horizon kirana-engine && cd kirana-engine
git checkout -b kirana 239cc6ff && git am ../kirana-mesin/patches/*.patch
# game polos tanpa tambahan Horizon; RAM dibatasi supaya laptop 16 GB tidak hang
RUSTFLAGS="-C debuginfo=0" systemd-run --user --scope -p MemoryHigh=10G -p MemoryMax=11G \
  nice cargo build --locked --release -j 4 -p horizon-game --no-default-features --features audio,controllers
```

Hasilnya `target/release/horizon-client` (di Kirana bernama `kirana-mesin`).

## Isi

Judul dan merek Kirana, menu jeda dan pengaturan video sendiri, HUD yang bisa dipindah (panel
sistem, bar musik, minimap), zoom, pengaturan detail jauh otomatis, dan penyesuaian kecil agar
mesin bisa dipanggil dari launcher. Tidak ada berkas permainan Minecraft di sini: data game
dibuat di komputer pemain dari salinan Minecraft miliknya sendiri.

Kirana adalah proyek penggemar, tidak terkait dengan Mojang Studios atau Microsoft.
