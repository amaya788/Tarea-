# 📘 Tarea – Protocolos Industriales e Internet

**Universidad Santo Tomás**  
**Autores:**  
- David Esteban Díaz Castro  
- Ferney Arturo Amaya Gómez  
- Jhonny Alejandro Mejía  

**Fecha:** Octubre 20, 2025  

---

## 🧭 Índice General

1. [Vigilancia Tecnológica](#vigilancia-tecnológica)  
   - [Modbus](#modbus)
   - [AS-Interface (AS-i)](#as-interface-as-i)
   - [Ethernet Industrial](#ethernet-industrial)
2. [Exploración de Dispositivos y Protocolos](#exploración-de-dispositivos-y-protocolos)
3. [IPv4 e IPv6: características, diferencias y tipos](#ipv4-e-ipv6-características-diferencias-y-tipos)

---

## 🔍 Capítulo 1 – Vigilancia Tecnológica

### 🧩 1.1. Modbus

#### Descripción general  
Modbus es un protocolo de comunicación maestro–esclavo creado para comunicación industrial entre dispositivos electrónicos.  
Se utiliza ampliamente en **PLCs**, **sistemas SCADA** y equipos de instrumentación.

#### Versiones y variantes  
- **Modbus RTU:** Variante serial (RS-485), formato compacto y muy usado.  
- **Modbus ASCII:** Variante serial en ASCII, menos eficiente.  
- **Modbus TCP (TCP/IP):** Funciona sobre Ethernet, mejora velocidad e integración IP.

#### Tendencias tecnológicas  
- Integración con **IIoT** para telemetría y monitoreo remoto.  
- Implementaciones sobre **TCP/IP** que mejoran la interoperabilidad.  
- Incorporación de **ciberseguridad industrial** (firewalls, segmentación, gateways).  

#### Aplicaciones emergentes  
- Monitorización remota de activos.  
- Integración en proyectos de **energía inteligente y microredes**.

---

### ⚙️ 1.2. AS-Interface (AS-i)

#### Descripción general  
AS-Interface (AS-i) es una red de nivel de campo que conecta sensores y actuadores simples con cableado mínimo.  
Usa un cable plano amarillo que transporta **alimentación y comunicación**.

#### Características principales  
- Topología simple (línea).  
- Diseño económico para E/S distribuidas.  
- Velocidad ≈ 167 kbps.  
- Integración mediante gateways hacia redes superiores (Profibus, Profinet, Ethernet/IP).

#### Tendencias  
- Mejoras en diagnóstico distribuido y parametrización remota.  
- Integración con **Ethernet Industrial** y plataformas **IIoT**.

---

### 🌐 1.3. Ethernet Industrial

#### Tecnologías relevantes  
- **Profinet:** Solución basada en Ethernet con modos RT/IRT.  
- **EtherCAT:** Ideal para control de movimiento y sincronización precisa.  
- **EtherNet/IP:** Protocolo basado en CIP usado en equipos Rockwell/ODVA.  
- **TSN (Time-Sensitive Networking):** Normas IEEE para determinismo y baja latencia.

#### Tendencias clave  
- Determinismo en tiempo real sobre Ethernet (TSN, IRT).  
- Convergencia **IT/OT**.  
- Integración con **5G industrial** y despliegue **IIoT**.  
- Mayor enfoque en **ciberseguridad**.

---

## 🧠 Capítulo 2 – Exploración de Dispositivos y Protocolos

### 📊 Tabla-Resumen Comparativa

| Tecnología / Medio | Tipo | Medio físico / Velocidad | Uso / Características principales |
|--------------------|------|--------------------------|----------------------------------|
| **Modbus** | Protocolo maestro-esclavo | RS-485 (115 kbps), Ethernet TCP | Simple, ampliamente usado, fácil de implementar |
| **AS-i** | Red de campo | Cable AS-i (167 kbps) | Económico, ideal para sensores/actuadores |
| **Profibus** | Protocolo de campo IEC 61158 | RS-485 o fibra, hasta 12 Mbps | Alta fiabilidad, comunicación cíclica/acíclica |
| **Profinet** | Ethernet industrial | 100 Mbps o más | Soporta RT/IRT, integración IT/OT |
| **Ethernet Industrial** | Conjunto de protocolos | CAT5e/CAT6/fibra | Alta capacidad y escalabilidad |
| **RS-485** | Medio físico | Par trenzado, hasta 10 Mbps | Robusto, tolerante al ruido, largas distancias |

---

### 🔧 Descripción y características individuales

#### Modbus
- **Tipo:** Protocolo maestro-esclavo  
- **Medio:** RS-485, RS-232, Ethernet  
- **Velocidad:** Hasta 115.2 kbps (RTU), depende de red (TCP)  
- **Características:** Simple, diagnóstico fácil, sin seguridad integrada  
- **Uso:** PLCs, SCADA, variadores, sensores  

#### AS-i
- **Tipo:** Red de campo  
- **Medio:** Cable AS-i  
- **Velocidad:** 167 kbps  
- **Características:** Económica, direccionamiento sencillo  
- **Uso:** E/S distribuidas, sistemas de seguridad básicos  

#### Profibus
- **Tipo:** Protocolo IEC 61158  
- **Medio:** RS-485 o fibra  
- **Velocidad:** Hasta 12 Mbps  
- **Uso:** Instrumentación y plantas de proceso  

#### Profinet
- **Tipo:** Ethernet industrial  
- **Velocidad:** 100 Mbps o más  
- **Características:** RT/IRT, integración con IT  
- **Uso:** Control avanzado, robótica  

#### Ethernet Industrial
- **Tipo:** Familia de protocolos Ethernet  
- **Velocidad:** 100 Mbps – 1 Gbps  
- **Características:** Escalable, IT/OT, determinismo (TSN)  
- **Uso:** IIoT, control distribuido, análisis de datos  

#### RS-485
- **Tipo:** Estándar físico diferencial  
- **Velocidad:** Hasta 10 Mbps  
- **Características:** Robusto, larga distancia (~1200 m)  
- **Uso:** Base para Modbus RTU, Profibus DP  

---

## 🌍 Capítulo 3 – IPv4 e IPv6: características, diferencias y tipos

### 📡 ¿Qué es IPv4?
Protocolo de Internet basado en **direcciones de 32 bits** (ej.: `192.168.0.1`).  
Es el más utilizado actualmente.

**Características principales:**
- 2³² direcciones (≈4.3 mil millones).  
- Notación decimal punteada.  
- Uso extensivo de **NAT**.  
- **IPSec** no obligatorio.  

---

### 🔒 ¿Qué es IPv6?
Evolución de IPv4, con **direcciones de 128 bits** (ej.: `2001:db8::1`).  
Resuelve la escasez de direcciones y mejora la seguridad.

**Características principales:**
- 2¹²⁸ direcciones posibles.  
- Notación hexadecimal separada por “:”.  
- **IPSec** integrado por diseño.  
- **Autoconfiguración SLAAC** y **DHCPv6**.  

---

### ⚖️ Diferencias clave IPv4 vs IPv6

| Característica | IPv4 | IPv6 |
|----------------|------|------|
| Longitud de dirección | 32 bits | 128 bits |
| Notación | Decimal (192.168.0.1) | Hexadecimal (::1) |
| NAT | Necesario | No necesario |
| Seguridad | IPSec opcional | IPSec nativo |
| Autoconfiguración | DHCP | SLAAC / DHCPv6 |
| Espacio de direcciones | Limitado | Amplio (IoT, IIoT) |

---

### 🧭 Tipos de Direcciones

#### IPv4
- **Unicast:** Un solo host.  
- **Broadcast:** Todos los hosts de la subred.  
- **Multicast:** Grupo específico de hosts.  

#### IPv6
- **Unicast:** Un solo host.  
- **Multicast:** Sustituye al broadcast.  
- **Anycast:** Paquete entregado al nodo más cercano.  

---

## 🧾 Estructura General del Proyecto

Tarea/
│
├── README.md ← Este archivo
├── Tarea.pdf ← Documento original completo
└── images/ ← (Opcional) Imágenes o diagramas si se agregan
yaml
Copiar código

---

## 🧰 Tecnologías relacionadas
- **Protocolos industriales:** Modbus, Profibus, Profinet, AS-i, RS-485  
- **Redes industriales:** Ethernet Industrial, IIoT  
- **Protocolos IP:** IPv4, IPv6  

---

## 📜 Licencia
Este trabajo académico pertenece a los autores mencionados y se publica con fines educativos.  
© 2025 Universidad Santo Tomás – Facultad de Ingeniería.
