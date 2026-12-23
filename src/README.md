# Source Code

Folder ini disiapkan untuk source Luau. Struktur mengikuti pemisahan server, client, dan shared agar sistem multiplayer lebih mudah dirawat.

- `server/`: logika otoritatif di server.
- `client/`: input, kamera, UI, dan efek lokal.
- `shared/`: module/config yang aman dipakai bersama.

Claude: isi file source secara bertahap. Jangan menaruh validasi penting hanya di client.
