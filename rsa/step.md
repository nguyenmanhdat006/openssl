🔐 PHẦN 2 — RSA (Mã hóa bất đối xứng)
🔑 Bước 1 — Tạo private key
openssl genrsa -out private.key 2048

🔑 Bước 2 — Tạo public key
openssl rsa -in private.key -pubout -out public.key

🔒 Bước 3 — Mã hóa bằng public key
openssl rsautl -encrypt \
-pubin \
-inkey public.key \
-in plain.txt \
-out rsa_cipher.bin

🔓 Bước 4 — Giải mã bằng private key
openssl rsautl -decrypt \
-inkey private.key \
-in rsa_cipher.bin \
-out rsa_decrypted.txt
