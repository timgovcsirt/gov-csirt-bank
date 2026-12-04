# Gov-CSIRT Bank

Platform pembelajaran **VAPT (Vulnerability Assessment & Penetration Testing)**:
aplikasi perbankan web + API yang sengaja dibuat rentan, berbahasa Indonesia.
Cocok untuk latihan OWASP Top 10, API security, dan simulasi eksploitasi.

## Teknologi

Flask (Python) + PostgreSQL. Fitur: transfer, pinjaman, kartu virtual,
pembayaran tagihan, GraphQL analytics, AI chat, dan merchant payment API.

## Topik latihan

- RBAC / privilege escalation (mass assignment, JWT lemah)
- IDOR / BOLA
- Rate limiting (brute force PIN reset)
- File upload bypass (stored XSS)
- SQLi, XSS, CSRF, SSRF, race condition, dan lainnya

---

## Instalasi di Linux Server (Docker)

Prasyarat: Docker + Docker Compose.

```bash
# 0. login ke GitHub Container Registry (sekali, token butuh izin read:packages)
echo "<TOKEN_GITHUB>" | docker login ghcr.io -u <username-github> --password-stdin

# 1. jalankan (image di-pull otomatis, termasuk PostgreSQL)
docker compose -f docker-compose.release.yml up -d
```

Image akan di-pull otomatis dari GitHub Container Registry, termasuk PostgreSQL.

Setelah siap:

- **Aplikasi**: http://<ip-server>:8085
- Health check: `curl http://localhost:8085/healthz`

### Akun

| Username | Password | Keterangan |
|---|---|---|
| `admin` | `admin123` | Admin |

Peserta dapat mendaftar sendiri lewat halaman **Daftar**.

### Reset ke kondisi awal

```bash
docker compose -f docker-compose.release.yml down -v
docker compose -f docker-compose.release.yml up -d
```

---

## Build dari source (opsional)

```bash
cp .env.example .env
docker compose up -d --build
```

---

## Panduan latihan

- `TUTORIAL-4-MODUL.md` — tutorial step-by-step 4 modul
- `TUTORIAL-4-MODUL.pdf` — versi PDF tutorial
- `SKENARIO-4-MODUL.md` — skenario + rubrik instruktur
- `DEPLOY.md` — appliance VM, systemd, template VM

---

## Keamanan

Aplikasi ini **sengaja rentan**. Jangan buka ke internet tanpa pelindung
(VPN/Cloudflare Access). Batasi akses ke jaringan lab.

Lisensi: **MIT**.
