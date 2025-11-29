# Lab 1.5: Users and Services Management

## ✅ Tasks Completed

- Creación y configuración de usuarios y grupos personalizados  
- Administración de permisos y configuración de sudo  
- Instalación y control de servicios con **systemctl**  
- Creación de un servicio personalizado administrado por systemd  
- Análisis de logs del sistema con **journalctl**  
- Monitoreo de recursos con **htop**, **df**, **ss** y **neofetch**  
- Automatización mediante scripts para gestión y monitoreo del sistema  

## ⚙️ Services Configured

- **Apache2 web server:** instalado, habilitado y probado con `curl localhost`  
- **Custom simple-service:** servicio creado manualmente con script y unit file  
- **SSH service:** analizado mediante `systemctl status ssh`  
- **Systemd dependencies:** exploradas con `systemctl list-dependencies`  

El servicio personalizado (`simple-service.service`) genera registros periódicos en `/tmp/simple-service.log`, demostrando la ejecución continua y reinicio automático tras fallos.

---

## 🔐 Security Measures Implemented

- Configuración de grupo **developers** con permisos específicos sobre `/shared/projects`  
- Configuración de grupo **testers** con permisos sobre `/shared/testing`  
- Reglas de sudoers personalizadas que permiten a los developers reiniciar servicios web sin contraseña  
- Creación de usuarios con shells seguras y expiración de cuenta para usuarios temporales  
- Uso de `chmod` y `chgrp` para aplicar el principio de mínimo privilegio  

---

## 📊 System Monitoring and Analysis

- Análisis de logs del sistema con `journalctl`, `last` y `lastlog`  
- Revisión de servicios activos y dependencias mediante `systemctl`  
- Evaluación del rendimiento y consumo de recursos con `htop`, `df`, y `free -h`  
- Generación automática de reporte de rendimiento con `system-performance.sh`, que incluye CPU, memoria, disco y procesos principales  

El reporte final se guardó como `performance-report.txt` dentro de la carpeta `logs/`.

---

## 🧠 Key Learnings

- Comprensión práctica del manejo de usuarios y grupos en sistemas Linux  
- Uso de **systemd** como herramienta moderna para administrar servicios  
- Importancia del control de permisos y políticas sudo para la seguridad  
- Procedimientos de diagnóstico ante fallos de configuración en servicios  
- Automatización de tareas administrativas mediante scripts Bash  

---

## 🧰 Scripts Implemented

- **user-creation-script.sh:** automatiza la creación de usuarios y grupos con validaciones  
- **service-monitoring.sh:** supervisa el estado de servicios críticos  
- **system-performance.sh:** genera reportes de rendimiento detallados  
- **cleanup-script.sh:** elimina usuarios y servicios de prueba de forma segura  

---

## 🧾 Reports Generated

- `user-management-report.md`: estructura de usuarios y grupos  
- `service-configuration.md`: servicios configurados y pruebas realizadas  
- `system-analysis.md`: análisis de rendimiento y logs  
- `troubleshooting-log.md`: procedimientos de resolución de errores  

---
