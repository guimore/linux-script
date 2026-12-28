# 🐧 Linux Scripts — Administración y Automatización

Colección de scripts de shell para tareas de **SysAdmin** en entornos Linux: monitoreo de disco, limpieza de logs, health check de servicios, backups automáticos y gestión de usuarios.

> 📌 Scripts prácticos y reutilizables, pensados para ejecución manual o programada vía `cron`.

---

## 📂 Scripts incluidos

| Script | Descripción | Riesgo / Nota |
|---|---|---|
| **Disk Space Monitoring** | Monitorea el uso del disco raíz (`/`) y alerta si supera el 80% | Lectura — seguro |
| **Log File Cleanup** | Elimina archivos `.log` con más de 7 días en `/var/log/myapp` | ⚠️ Borrado irreversible |
| **Service Health Check** | Verifica si un servicio (ej. `nginx`) está activo y lo reinicia si no | ⚠️ Requiere `sudo` |
| **Automated Backup** | Comprime `/data` en un `.tar.gz` con fecha en `/backup` | Lectura/escritura — seguro |
| **User Management** | Crea usuario, asigna contraseña y lo agrega al grupo `sudo` | ⚠️ Sensible — usar con cuidado |

---

## 🛠️ Stack

![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnu-bash&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Shell](https://img.shields.io/badge/Shell_Script-121011?style=flat&logo=gnu-bash&logoColor=white)

---

## 📜 Detalle de cada script

### 1. Disk Space Monitoring

```bash
#!/bin/bash
THRESHOLD=80
USAGE=$(df -h / | awk 'NR==2 {print $5}' | sed 's/%//')
if [ "$USAGE" -ge "$THRESHOLD" ]; then
    echo "Disk usage is ${USAGE}%. Please check immediately!"
else
    echo "Disk usage is ${USAGE}%. All good."
fi
