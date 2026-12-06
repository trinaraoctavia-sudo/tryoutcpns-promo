# 🎛️ Panel Promo TryOut CPNS — edit lewat HP, tanpa update aplikasi!

File **promo.json** di repo ini adalah "remote control" iklan promosi di
aplikasi TryOut CPNS 2027 Terbaru. Mengubah file ini = mengubah iklan di
SEMUA HP pengguna dalam ±5 menit — **tanpa upload AAB baru**.

## Cara edit (lewat HP/browser)
1. Buka repo ini di github.com → ketuk **promo.json**
2. Ketuk ikon **pensil ✏️** (kanan atas) → ubah nilainya
3. Scroll bawah → **Commit changes**
4. Selesai — perubahan aktif di aplikasi dalam ≤5 menit (cache GitHub).

## Arti tiap baris
| Baris | Isi | Catatan |
|---|---|---|
| `aktif` | `true` = iklan tampil, `false` = mati total | kunci ON/OFF |
| `judul` | Judul di kartu promo | bebas |
| `pesan` | Kalimat promosi | singkat & jujur |
| `video` | Link YouTube (watch/youtu.be/shorts) | video tampil sebagai gambar ▶ |
| `link_instal` | Link Play Store aplikasi yang dipromosikan | WAJIB link Play Store milik sendiri |

## Aturan aman (kebijakan Play Store)
- Hanya promosikan **aplikasi milik sendiri** yang juga ada di Play Store.
- Jangan promosikan APK luar/store lain (melanggar kebijakan Play).
- Tombol Tutup selalu ada di aplikasi — tidak bisa dihilangkan dari sini.
