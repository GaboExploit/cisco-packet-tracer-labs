# Laboratorio 01: Configuración de Servicios Cliente-Servidor |     Lab 01: Client-Server Services Configuration

![Topología / Topology](topologia.png)

---

### [ES] Descripción y Configuración
* **Objetivo:** Implementar una red local bajo el modelo cliente-servidor, conectando cinco servidores dedicados a través de un switch central y configurando servicios de red esenciales para los equipos cliente.
* **Equipos:** 1 Router 2901, 1 Switch 2960, 5 Servidores (HTTP, DNS, DHCP, SMTP-POP, FTP) y 3 PCs cliente.
* **Configuración realizada:**
  1. Interconexión física de los servidores, router y equipos cliente mediante un switch central (red `192.168.50.0/24`, Gateway `192.168.50.1`).
  2. Asignación de direccionamiento IPv4 estático a cada servidor dedicado:
     * **HTTP (`192.168.50.10`):** Alojamiento del sitio web corporativo (`www.alama.com`).
     * **DNS (`192.168.50.11`):** Resolución de nombres de dominio vinculando `www.alama.com` a la IP del servidor web (`192.168.50.10`).
     * **DHCP (`192.168.50.12`):** Asignación automática de direcciones IP únicas a cada PC cliente (pool desde `.100`).
     * **SMTP-POP (`192.168.50.13`):** Configuración del dominio de correo `alama.com` y creación de cuentas individuales (`pc0@alama.com`, `pc1@alama.com`, `pc2@alama.com`).
     * **FTP (`192.168.50.14`):** Habilitación de transferencia de archivos con cuenta única de administrador (`user: Alama`).

---

### [EN] Overview & Configuration
* **Objective:** Implement a local network under the client-server model by connecting five dedicated servers through a central switch and configuring essential network services for client hosts.
* **Devices:** 1 Router 2901, 1 Switch 2960, 5 Servers (HTTP, DNS, DHCP, SMTP-POP, FTP), and 3 client PCs.
* **Configuration completed:**
  1. Physical interconnection of servers, router, and client workstations through a central switch (`192.168.50.0/24` network, Gateway `192.168.50.1`).
  2. Static IPv4 addressing assignment for each dedicated server:
     * **HTTP (`192.168.50.10`):** Hosting the corporate web page (`www.alama.com`).
     * **DNS (`192.168.50.11`):** Domain name resolution mapping `www.alama.com` to the web server IP (`192.168.50.10`).
     * **DHCP (`192.168.50.12`):** Dynamic assignment of unique IP addresses to each client PC (pool starting at `.100`).
     * **SMTP-POP (`192.168.50.13`):** Mail domain setup (`alama.com`) and creation of individual client accounts (`pc0@alama.com`, `pc1@alama.com`, `pc2@alama.com`).
     * **FTP (`192.168.50.14`):** File transfer service setup with a single administrator account (`user: Alama`).

---

### Evidencias de Funcionamiento | Verification Screenshots

#### 1. Configuración de Servicios (DHCP, SMTP/POP3 y FTP) | Services Setup

| Pool DHCP (`192.168.50.12`) | Servidor SMTP/POP3 (`alama.com`) |
| :---: | :---: |
| ![Configuración DHCP](config-dhcp.png) | ![Configuración SMTP-POP](config-smtp-pop.png) |

| Servidor FTP (`192.168.50.14` – Permisos `RWDNL`) |
| :---: |
| ![Configuración FTP](config-ftp.png) |

#### 2. Pruebas en Equipos Cliente (Web/DNS y Correo) | Client Verification (Web/DNS & Email)

| Resolución DNS y Web (`www.alama.com`) | Envío y Recepción de Correos (`PC0`) |
| :---: | :---: |
| ![Prueba Web DNS](prueba-web-dns.png) | ![Prueba Email](prueba-email.png) |

---

📂 **Archivo / File:** `01-servicios-cliente-servidor.pkt`
