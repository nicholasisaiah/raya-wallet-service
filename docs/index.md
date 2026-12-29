# raya-wallet-service

Layanan dompet digital Bank Raya (simulasi PoC aplikasi ke-135 sesuai SOP SDLC)

> **Owner:** `group:default/squad-raya-dev`  
> **Lifecycle:** `experimental`  
> **Tech Stack:** `Java + OpenShift`


Dokumentasi ini mengikuti format *Docs-as-Code* sebagai bagian dari pemenuhan standar SOP SDLC dan persyaratan **Komite Deployment (KomDep)** Bank Raya.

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
4. Verifikasi endpoint health check (`/healthz`) merespons `200 OK`.

---

## 3. How to Deploy & Rollback (Syarat KomDep)

### Checklist Wajib Sebelum KomDep

- [ ] **PRD & FSD** telah disetujui di Confluence
- [ ] **Tiket Change Request / KomDep** berstatus *Approved* di Jira
- [ ] **SonarQube Quality Gate** berstatus **Passed** (0 Critical/Blocker vulnerability)
- [ ] **UAT & Regression Test** selesai dan dilampirkan pada tiket Jira
- [ ] **Rencana Rollback** telah diuji di environment staging
- [ ] **Dashboard Grafana & Alerting** siap dipantau saat rilis

### Prosedur Rollback

Jika ditemukan insiden P1/P2 selama observasi pasca-deploy, lakukan rollback ke revisi stabil sebelumnya (`oc rollout undo`), verifikasi seluruh pod berstatus `Ready`, lalu dokumentasikan kronologi serta RCA pada tiket Jira.

---

## 4. Troubleshooting Singkat

| Gejala / Error | Kemungkinan Penyebab | Langkah Penanganan |
| --- | --- | --- |
| `connection refused` ke database | Service database belum berjalan atau `.env` salah | Pastikan database aktif dan periksa kredensial `DB_*` |
| Pod berstatus `CrashLoopBackOff` | ConfigMap/Secret kurang atau migrasi belum jalan | Cek log pod dan pastikan seluruh konfigurasi terpasang |
| Latency meningkat tiba-tiba | Connection pool penuh atau query lambat | Pantau dashboard Grafana dan periksa query lambat |
