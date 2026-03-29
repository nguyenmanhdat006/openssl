# 🧾 AES (Mã hóa đối xứng)

## 🧾 Bước 1 — Tạo file plaintext

```bash
echo hello world > plain.txt
```

🔑 Bước 2 — Tạo key AES (256 bit)
openssl rand -out key.bin 32

🔒 Bước 3 — Mã hóa file
openssl enc -aes-256-cbc -salt \
-in plain.txt \
-out cipher.bin \
-pass file:key.bin

🔓 Bước 4 — Giải mã file
openssl enc -aes-256-cbc -d \
-in cipher.bin \
-out decrypted.txt \
-pass file:key.bin
