# raya-wallet-service

Layanan dompet digital Bank Raya (simulasi PoC aplikasi ke-135 sesuai SOP SDLC)

> **Standar SOP SDLC Bank Raya**  
> **Tech Stack:** Java + OpenShift  
> **Owner / Squad:** `group:default/squad-raya-dev`


---

## 1. Pre-requirement

- **Java (JDK)** versi **17 / 21 LTS**
- **Maven** atau **Gradle**
- **PostgreSQL** versi **15**
- **OpenShift CLI (`oc`)** & akses ke cluster OpenShift


---

## 2. How to Install (Lokal)

1. Clone repositori `raya-wallet-service`.
2. Salin konfigurasi environment lokal:
   ```bash
   cp .env.example .env
   ```
3. Unduh dependency dan jalankan aplikasi secara lokal.
4. Pastikan endpoint health check (`/healthz`) merespons `200 OK`.

---

## 3. Checklist Komite Deployment (KomDep)

Sebelum pengajuan rilis ke produksi, pastikan seluruh syarat berikut telah ditautkan pada `catalog-info.yaml`:

- [ ] PRD & FSD (Confluence) telah disetujui
- [ ] Tiket Change Request / KomDep (Jira) berstatus *Approved*
- [ ] Hasil scan SonarQube memenuhi Quality Gate (*Passed*)
- [ ] Dashboard Monitoring Grafana & Alerting telah aktif
- [ ] Prosedur deployment dan rollback telah diuji di staging

---

## 4. Troubleshooting Singkat

- **Gagal koneksi database:** pastikan service database aktif dan kredensial `.env` sudah benar.
- **Health check gagal / pod crash:** periksa log aplikasi dan pastikan seluruh ConfigMap/Secret sudah terpasang.
