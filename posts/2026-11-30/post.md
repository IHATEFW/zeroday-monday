Un anónimo puede reinstalar tu Drupal en producción desde /core/install.php. Y ya se está explotando.

CVE-2026-132165 (Fail2Install) se parchó el 18/11 en 10.6.22, 11.3.22 y 11.4.13. Al día siguiente ya había explotación en sitios reales. CISA lo sumó al KEV el 24.

Lo ingenioso es el mecanismo. Los primeros chequeos del instalador leen un error de base de datos como "no instalado". Si el atacante hace que la DB rechace esas conexiones y acepte las siguientes (saturándola o agotando puertos), el instalador se abre sobre el sitio vivo. Desde ahí apunta el sitio a su propia base, crea un admin y ejecuta código.

Ojo: CVE-2026-136716 cubre estados de instalación que el parche dejó abiertos, y también se reporta explotado.

🛠️ Hoy haría:
- Parchar y revisar el advisory del segundo CVE. Según el write-up, Drupal 8.9 y 9 (EOL) también caen.
- Bloquear /core/install.php en el servidor web o en el WAF.
- Buscar hits a install.php, cambios en settings.php, admins nuevos y .php raros en web/modules.

📡 También en el radar:
- MONAI Label (CVE-2026-133968): agentes de IA encontraron y explotaron el 0-day en ~11 minutos.
- Idunno.AntiCsrf (CVE-2026-131914): RCE pre-auth con un solo POST, explotado y sin parche.

¿En tus pentests revisas si install.php responde, o lo das por muerto?

Fuentes en el primer comentario 👇

#Drupal #Pentesting #RedTeam

---
**Primer comentario:**

Fuentes:
- Fail2Install (CVE-2026-132165), análisis de StepSecurity: https://www.stepsecurity.io/blog/fail2install-cve-2026-132165
- The Hacker News, Drupal: https://thehackernews.com/2026/11/drupal-warns-of-new-highly-critical.html y https://thehackernews.com/2026/11/drupal-fail2install-exploit-details.html
- NVD: https://nvd.nist.gov/vuln/detail/CVE-2026-132165 | https://nvd.nist.gov/vuln/detail/CVE-2026-136716
- MONAI Label y el ataque con agentes de IA: https://thehackernews.com/2026/11/hackers-exploit-n-able-mailassure-flaw.html | https://nvd.nist.gov/vuln/detail/CVE-2026-133968
- Idunno.AntiCsrf: https://thehackernews.com/2026/11/hackers-exploit-critical-aspnet-anti.html | https://nvd.nist.gov/vuln/detail/CVE-2026-131914
