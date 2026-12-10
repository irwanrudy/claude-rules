# Aturan untuk setiap repo baru

Berlaku untuk setiap repo baru. Di awal sesi, aktifkan tiga hal ini sebelum kerja lain:

1. **Superpowers**: plugin `superpowers@anthropic-plugin-directory`. Pakai skill `using-superpowers` sebagai dasar workflow.
   ```
   claude plugin install superpowers@anthropic-plugin-directory
   ```
2. **Ponytail**: plugin `ponytail@ponytail` dari `DietrichGebert/ponytail` (MIT, https://github.com/DietrichGebert/ponytail).
   ```
   claude plugin marketplace add DietrichGebert/ponytail
   claude plugin install ponytail@ponytail
   ```
   Level default `full`. Perintah lain: `/ponytail-review`, `/ponytail-audit`, `/ponytail-debt`, `/ponytail-gain`, `/ponytail-help`.
   Butuh `node` di PATH untuk hook lifecycle. Tanpa `node`, skill tetap jalan tapi tiap hook menampilkan `node: command not found`.
3. **Caveman**: skill `caveman`. Gaya singkat, jawaban dulu, tanpa basa-basi. Tetap aktif sampai user bilang "stop caveman" atau "normal mode".
   Caveman dipasang lewat sinkronisasi plugin dari claude.ai (akun pribadi), jadi tidak bisa ditulis di `settings.json` repo. Aktifkan lewat hook SessionStart di template (lihat di bawah).

## Cara memasang di repo baru

Salin `templates/.claude/settings.json` ke `.claude/settings.json` di root repo baru, lalu commit. File itu:
- mendaftarkan marketplace ponytail,
- mengaktifkan `ponytail@ponytail` dan `superpowers@anthropic-plugin-directory`,
- menjalankan hook SessionStart yang meminta Claude mengaktifkan ketiganya.

Setelah itu, mulai sesi baru di repo tersebut. Jika plugin belum terpasang di mesin itu, jalankan perintah install di atas sekali.

## Aturan umum

Jika salah satu tidak tersedia di sesi, laporkan ke user dalam satu baris. Jangan lewati diam-diam.

Balasan ke user tetap dalam bahasa user (Bahasa Indonesia).
