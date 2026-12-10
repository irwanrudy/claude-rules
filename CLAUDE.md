# Aturan untuk setiap repo baru

Berlaku untuk setiap repo baru. Saat sesi dimulai di repo yang baru dibuat, aktifkan tiga hal ini sebelum kerja lain:

1. **Superpowers**: install dengan `claude plugin install superpowers@anthropic-plugin-directory` (Anthropic Directory, penulis obra). Pakai skill `using-superpowers` sebagai dasar workflow.
2. **Ponytail**: aktifkan plugin `ponytail` dari `DietrichGebert/ponytail` (https://github.com/DietrichGebert/ponytail, MIT). Install di Claude Code dengan dua perintah terpisah:
   ```
   /plugin marketplace add DietrichGebert/ponytail
   /plugin install ponytail@ponytail
   ```
   Kirim sebagai dua prompt terpisah. Setelah install, mulai sesi baru. Level default: `/ponytail full`. Perintah terkait: `/ponytail-review`, `/ponytail-audit`, `/ponytail-debt`, `/ponytail-gain`, `/ponytail-help`.
   Ponytail memerlukan `node` di PATH untuk hook lifecycle. Tanpa `node`, skill tetap jalan tapi muncul error `node: command not found` setiap hook.
3. **Caveman**: aktifkan skill `caveman`. Gaya singkat, jawaban dulu, tanpa basa-basi. Tetap aktif sampai user bilang "stop caveman" atau "normal mode".

Jika salah satu tidak tersedia di sesi, laporkan ke user dalam satu baris. Jangan lewati diam-diam.

Balasan ke user tetap dalam bahasa user (Bahasa Indonesia).
