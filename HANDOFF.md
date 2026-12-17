# Handoff: Linux shortcut fixes (issue #417)

> **Hapus file ini sebelum membuka PR.** File ini hanya catatan kerja dan ada
> di commit terpisah (`chore: handoff notes`) supaya mudah di-drop:
> `git rebase -i` lalu drop commit itu, atau `git rm HANDOFF.md && git commit`.

Issue: https://github.com/ShayanAbbas1/dbdelve/issues/417
Branch: `fix/linux-previous-connection-chord` (dibuat dari `origin/main` di
`bb086f0`)

## Status singkat

| Masalah | Status |
| --- | --- |
| Ctrl+Shift+\` (Previous Connection) tidak berfungsi di Linux | **Kode sudah diubah, BELUM di-build dan BELUM dites** |
| Chord `Ctrl+K W` / `Ctrl+K D` tidak berfungsi | **Belum ada bug yang terbukti.** Perlu dites ulang manual (lihat bawah) |

## 1. Ctrl+Shift+\` → Previous Connection

### Penyebab (sudah dipastikan dari source)

GPUI Linux (`gpui-pre-linux` 0.3.9, `src/linux/platform.rs`, fungsi
`keystroke_from_xkb`) membuang Shift untuk tombol simbol:

```rust
if modifiers.shift {
    // we only include the shift for upper-case letters by convention,
    // so don't include for numbers and symbols, but do include for
    // tab/enter, etc.
    if key.chars().count() == 1 && key.to_lowercase() == key.to_uppercase() {
        modifiers.shift = false;
    }
}
```

Di layout US, Shift+\` menghasilkan keysym `asciitilde`, jadi keystroke-nya
menjadi `ctrl-~`. Default `ctrl-shift-\`` tidak akan pernah cocok di Linux.
Ini juga terlihat di editor shortcut Settings: merekam Ctrl+Shift+\`
menghasilkan `ctrl-~`.

Crate ini tidak di-vendor di repo, jadi source-nya ada di
`~/.cargo/registry/src/*/gpui-pre-linux-0.3.9/` setelah `cargo fetch`.

### Perubahan

- `src/keybindings.rs`
  - `previous_profile` sekarang punya dua default: `["ctrl-shift-\`", "ctrl-~"]`,
    mengikuti pola `zoom_editor_in` (`secondary-+` dan `secondary-=`).
  - Doc comment `KeybindingSpec::defaults` diperbarui; sebelumnya menyebut
    hanya `zoom_editor_in` yang punya lebih dari satu default.
- `src/workspace/e2e.rs`
  - Test baru `previous_connection_answers_the_keystroke_linux_reports_for_ctrl_shift_backtick`
    (tepat setelah `the_close_all_chord_empties_the_strip`): tiga profil
    SQLite `a`, `b`, `c` dengan `a` di depan; `ctrl-~` harus pindah ke `c`,
    lalu `ctrl-shift-\`` harus pindah ke `b`. AGENTS.md mewajibkan test e2e
    untuk perubahan keyboard.

### Yang harus dicek saat build

- `no_shipped_default_collides_with_another` (di `src/keybindings.rs`) harus
  tetap lolos: `ctrl-~` tidak boleh bentrok dengan binding lain.
- Test baru di atas belum pernah dijalankan. Hal yang mungkin perlu
  disesuaikan:
  - apakah urutan profil setelah launch memang `a, b, c` dan `cycle_profile`
    berputar di grup yang sama (tanpa `[[projects]]` semua profil seharusnya
    satu grup);
  - apakah window punya fokus setelah `launch_connections` + `settle`. Kalau
    keystroke tidak sampai, lihat AGENTS.md bagian "A window with nothing
    focused has no dispatch path".
- Palette menampilkan hint shortcut dari default pertama. Di Linux hint-nya
  tetap `ctrl-shift-\``, yang juga benar untuk tombol fisiknya, jadi
  dibiarkan.

## 2. Chord `Ctrl+K W` / `Ctrl+K D`

Belum ada perubahan kode. Temuan sejauh ini:

- Editor shortcut di Settings **hanya merekam satu keystroke**: interceptor di
  `src/workspace/mod.rs` (sekitar baris 1004, `cx.intercept_keystrokes`)
  langsung memanggil `apply_rebind` pada tombol pertama. Jadi "yang terekam
  hanya ctrl-k" adalah batasan editor, bukan bukti chord rusak. Ini bisa
  jadi issue/feature terpisah ("merekam chord multi-stroke di Settings").
- Jalur keyboard Wayland GPUI (`src/linux/wayland/client.rs`, event
  `wl_keyboard::Event::Key` dan `zwp_text_input_v3::Event::CommitString`)
  meneruskan tombol `w` sebagai keystroke biasa, termasuk dari IME. Tidak
  ditemukan kode yang memutus chord.
- Kecurigaan paling sederhana: Ctrl masih ditahan saat menekan W, sehingga
  terkirim `ctrl-k ctrl-w`, yang bukan binding apa pun.

Tes manual yang perlu dilakukan (di mesin Linux/Wayland + fcitx5 asal):

1. Di jendela utama (bukan Settings): Ctrl+K, **lepas Ctrl**, lalu W.
2. Kalau gagal: matikan fcitx (`fcitx5-remote -e`), buka ulang dbdelve, ulangi.
3. Kalau masih gagal: jalankan lewat XWayland (`WAYLAND_DISPLAY= dbdelve`),
   ulangi.

Tulis hasilnya sebagai komentar di issue #417. Kalau ternyata berhasil di
langkah 1, issue bagian chord bisa ditutup sebagai bukan bug.

## Cara melanjutkan di device lain

```sh
git clone git@github.com:randijulio13/dbdelve.git
cd dbdelve
git remote add upstream git@github.com:ShayanAbbas1/dbdelve.git
git fetch upstream
git switch fix/linux-previous-connection-chord
git rebase upstream/main          # kalau main sudah maju
```

Toolchain: repo mengunci **Rust 1.99.0** (`rust-toolchain.toml`), karena 1.100
membuat `turso_core` gagal compile. Pakai rustup (otomatis membaca file itu)
atau `mise exec rust@1.99.0 -- cargo ...`.

Dependency build Linux: lihat CONTRIBUTING.md (`libxkbcommon-dev`,
`libwayland-dev`, dll.).

Build pertama berat: di laptop 15 GB RAM / 8 core build dihentikan karena RAM
habis. Kalau RAM terbatas, pakai `-j 2`.

```sh
# test yang relevan saja
cargo test --bin dbdelve -- keybindings:: previous_connection_answers the_close_all_chord

# checklist sebelum PR (CONTRIBUTING.md)
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
```

Tes manual: jalankan `cargo run`, buat dua atau tiga koneksi, tekan
Ctrl+Shift+\` di Linux dan pastikan berpindah ke koneksi sebelumnya.

## PR

Setelah semua lolos dan `HANDOFF.md` dihapus:

- Judul (format `type(scope): summary`, scope `palette` mencakup keybindings):
  `fix(palette): bind Previous Connection to the keystroke Linux reports`
- Isi: jelaskan penyebab (`keystroke_from_xkb` membuang Shift untuk simbol),
  perubahan (default kedua `ctrl-~`), test yang ditambahkan, dan
  `Refs #417`. Jangan `Fixes #417`, karena bagian chord di issue itu belum
  selesai.
- PR di-squash-merge oleh maintainer, jadi judul PR menjadi commit di `main`.
