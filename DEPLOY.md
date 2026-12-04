# Deploy Gov-CSIRT Bank (Vuln Bank)

Aplikasi bank yang sengaja rentan (Flask + PostgreSQL), sudah diterjemahkan ke
bahasa Indonesia dan di-rebrand sebagai Gov-CSIRT Bank.

## 1. Jalankan cepat dengan Docker Compose

Prasyarat: Docker + Docker Compose.

```bash
cp .env.example .env
docker compose up -d
curl http://127.0.0.1:8085/healthz
```

- Aplikasi: `http://<ip>:8085`
- Admin: `admin` / `admin123`
- Akun peserta: daftar sendiri lewat halaman **Daftar**

## 2. Appliance VM Linux (x86_64)

Mac Apple Silicon menghasilkan image arm64. Untuk VM server x86_64, bangun amd64:

```bash
# di Mac / mesin build
docker buildx build --platform linux/amd64 -t gov-csirt-bank-web:1.0 --load .
docker tag gov-csirt-bank-web:1.0 gov-csirt-bank-xss-cleaner:1.0
docker pull --platform linux/amd64 postgres:13
docker pull --platform linux/amd64 willfarrell/autoheal:latest

docker save -o gov-csirt-bank-images.tar \
  gov-csirt-bank-web:1.0 \
  gov-csirt-bank-xss-cleaner:1.0 \
  postgres:13 \
  willfarrell/autoheal:latest
```

Buat bundle:

```
gov-csirt-bank-appliance/
├── docker-compose.yml     # pakai image: gov-csirt-bank-web:1.0, dst (tanpa build:)
├── .env
├── gov-csirt-bank-images.tar
├── static/uploads/
├── install.sh
└── README.md
```

Di VM Ubuntu Server (22.04/24.04):

```bash
sudo apt update
sudo apt install -y docker.io docker-compose-v2
sudo systemctl enable --now docker

scp -r gov-csirt-bank-appliance user@<ip>:/opt/
cd /opt/gov-csirt-bank-appliance
docker load -i gov-csirt-bank-images.tar
docker compose up -d
curl http://127.0.0.1:8085/healthz
```

Catatan:
- Jangan publish port database (5432) ke publik; cukup `127.0.0.1:5432:5432`.
- Hanya buka port 8085.

### Autostart saat boot (systemd)

```ini
# /etc/systemd/system/gov-csirt-bank.service
[Unit]
Description=Gov-CSIRT Bank
Requires=docker.service
After=docker.service network-online.target

[Service]
Type=oneshot
RemainAfterExit=yes
WorkingDirectory=/opt/gov-csirt-bank-appliance
ExecStart=/usr/bin/docker compose up -d
ExecStop=/usr/bin/docker compose down

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now gov-csirt-bank
```

### Firewall

```bash
sudo ufw default deny incoming
sudo ufw allow from <subnet-lab> to any port 8085 proto tcp
sudo ufw enable
```

## 3. Jadikan template VM

| Platform | Cara |
|---|---|
| VMware | Shutdown → Export OVF/OVA |
| Proxmox | `qm template <vmid>` lalu clone |
| KVM | `virt-sysprep` → copy qcow2 |

Sebelum template: `docker compose down -v && docker compose up -d && docker compose down`
agar volume berisi data bersih (hanya admin).

## 4. Backup & reset

```bash
docker compose exec -T db pg_dump -U postgres vulnerable_bank > backup.sql
docker compose down -v
docker compose up -d
```

## 5. Ekspos ke internet (sementara)

Tidak disarankan tanpa pelindung. Untuk demo singkat bisa pakai Cloudflare Quick Tunnel:

```bash
cloudflared tunnel --url http://127.0.0.1:8085
```

Gunakan VPN atau Cloudflare Access untuk produksi.
