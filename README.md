<p align="center">
  <img src="banner.png" alt="Brian Gabriel Sierra · Administrador de Sistemas (SysAdmin)" width="100%">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/brian-gabriel-sierra/"><img src="https://img.shields.io/badge/LinkedIn-brian--gabriel--sierra-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <img src="https://img.shields.io/badge/Buenos%20Aires-Argentina-1f2937?style=flat-square" alt="Buenos Aires, Argentina">
  <img src="https://img.shields.io/badge/Rol-SysAdmin%20Windows-1f6feb?style=flat-square" alt="SysAdmin Windows">
</p>

## Sobre mí

Administrador de sistemas especializado en entornos Windows. Administro de punta a punta la infraestructura IT de **IntelliHelp S.A.**, empresa de Servicios IT con 16 años en el mercado: el dominio Windows Server 2025, la red corporativa que diseñé desde cero, la VPN, los servicios autohospedados, los respaldos y la documentación.

Empecé en la mesa de ayuda N1, pasé a N2 con foco en networking y hoy estoy a cargo de los sistemas de la empresa. Estudio la Tecnicatura Superior en Redes Informáticas en Teclab.

## Qué hago

- **Windows Server y Active Directory:** AD DS, DNS, DHCP, GPO, SMB y Hyper-V. OUs por área, grupos por rol y políticas de contraseña granulares (FGPP).
- **Redes:** MikroTik y switch Huawei de capa 3 con VLANs, ruteo inter-VLAN, DHCP por VLAN y DHCP snooping. Impresoras, telefonía y cámaras aisladas del resto de la red, y copia diaria automática de la configuración del switch por SFTP.
- **VPN corporativa:** Headscale propio con clientes Tailscale, ACL por grupo y SSO con Google Workspace.
- **Hardening:** auditoría en 16 etapas con rollback, Defender con reglas ASR en bloqueo, firma LDAP obligatoria y auditoría avanzada.
- **Respaldo y automatización:** respaldo completo del servidor (estado del sistema, GPO, carpetas, SQL Server y contenedores) con retención y prueba de restauración; consolas de PowerShell para administración remota y auditoría.
- **Servicios autohospedados:** Docker Compose detrás de Caddy con TLS (Outline, AdGuard Home).
- **Seguridad electrónica:** CCTV y control de acceso Hikvision, Dahua y Suprema.

## Sistemas internos en producción

Los diseñé y llevé a producción dirigiendo el desarrollo con IA, con revisión de código y pruebas. Todos se usan a diario en IntelliHelp.

| Sistema | Qué resuelve | Stack |
|---|---|---|
| [**ITHub**](https://github.com/bsierra4262/ithub-portal) | Portal único con SSO: proveedor OpenID Connect propio, permisos por aplicación y cierre de sesión en todas las apps a la vez. | PHP 8.2 · MariaDB · OIDC |
| [**Tareas**](https://github.com/bsierra4262/tareas-intellihelp) | Gestor de tableros propio que reemplazó a Planka: API compatible, ingreso con ITHub, avisos por correo y backup diario automático. | PHP 8.2 · MariaDB |
| [**GLPI + ITHub**](https://github.com/bsierra4262/glpi-ithub) | Plugin propio para que el personal entre a la mesa de ayuda GLPI 12 con la sesión única. | PHP 8.2 |
| [**CRM comercial**](https://github.com/bsierra4262/crm-intellihelp) | Reemplazó a Zoho CRM y Calendly: embudo de ventas, agenda con Google Meet y campañas de correo desde el servidor. | PHP · MariaDB |
| [**Asset Vault**](https://github.com/bsierra4262/inventario) | Inventario de activos IT multiempresa, con historial de cambios e integración con Google Drive. | PHP · MySQL |
| [**ITHOS**](https://github.com/bsierra4262/ithos) | Asistente de IA sobre la mesa de ayuda: tickets, SLA y base de conocimiento. | Python |
| [**Remitos y comprobantes**](https://github.com/bsierra4262/remitos) | Remitos, facturas y notas con CAE mediante los web services de ARCA. | PHP · SOAP |
| [**Rendición con OCR**](https://github.com/bsierra4262/rendicion-tickets) | Digitaliza facturas y tiques desde una foto: QR de ARCA y OCR en el navegador. | PHP · JavaScript |
| [**Portal de RRHH**](https://github.com/bsierra4262/rrhh.intellihelp.tech) | Vacaciones, licencias y ausencias con aprobación, legajo electrónico y recibos de sueldo. | PHP · MariaDB |
| [**Pulsemail**](https://github.com/bsierra4262/pulsemail) | App de escritorio de campañas de correo; su motor de envío ya se integró al CRM. | Python · Flet |
| [**Sitio institucional**](https://github.com/bsierra4262/WEB-ITH) | www.intellihelp.tech, con agenda de reuniones conectada al CRM. | HTML · PHP · WordPress |

## Stack

![Windows Server](https://img.shields.io/badge/Windows%20Server-0078D4?style=flat-square&logo=windows&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active%20Directory-0078D4?style=flat-square&logo=microsoft&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white)
![Hyper-V](https://img.shields.io/badge/Hyper--V-0078D4?style=flat-square&logo=microsoft&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![MikroTik](https://img.shields.io/badge/MikroTik-293239?style=flat-square&logo=mikrotik&logoColor=white)
![Huawei](https://img.shields.io/badge/Huawei-FF0000?style=flat-square&logo=huawei&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=flat-square&logo=tailscale&logoColor=white)
![GLPI](https://img.shields.io/badge/GLPI-ITIL-1f6feb?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)

## Certificaciones

Zyxel ZCNA · Cisco Networking Academy (Networking Basics, Introduction to Cybersecurity) · Hikvision HCSA · Dahua DHCA · Suprema ICS · Sangoma Asterisk Certified Essentials · Grandstream Specialist

## Cómo trabajo

Seguridad desde el diseño, medir antes de cambiar y documentar todo.
