# 🛡️ GRE over IPsec con Enrutamiento Dinámico (OSPF) e IKEv2 en Cisco

## 👤 Perfil del Autor
- **Ingeniero/Desarrollador:** Edgardy Olivero Flores
- **Especialidad:** Seguridad Informática y Redes

## 🗺️ Arquitectura de Red
![Diagrama de Topología](Topologia.png)

## ⚙️ Resumen Técnico
Este repositorio documenta el diseño y despliegue de una infraestructura **GRE over IPsec** modernizada mediante el estándar **IKEv2** sobre routers Cisco vIOS. 

La solución aborda la limitación nativa de IPsec para cifrar tráfico multicast o broadcast, lo cual es un requisito indispensable para el funcionamiento de protocolos de enrutamiento dinámico. Al implementar un túnel **GRE (Generic Routing Encapsulation)**, se logra transportar el tráfico OSPF y los datos corporativos. Posteriormente, este túnel es protegido por la suite criptográfica de IPsec operando en **Modo Transporte**, optimizando el ancho de banda al evitar la duplicación de cabeceras IP. La integración de IKEv2 aporta una negociación más rápida, resistencia a ataques DoS y una estructura de configuración altamente modular.

### 🔐 Diseño Criptográfico y Encapsulación Modular
La arquitectura de seguridad se basó en el modelo jerárquico de IKEv2, integrado con la encapsulación GRE:
* **Fase 1 (IKEv2):** * *Proposal:* Cifrado AES-CBC-256, Integridad SHA-256, DH Group 14.
  * *Policy:* Vinculación del algoritmo de negociación.
  * *Keyring:* Almacenamiento asilado de la Pre-Shared Key (PSK).
  * *Profile:* Vinculación de identidades (IPs públicas) y métodos de autenticación remotos/locales.
* **Fase 2 (IPsec en Modo Transporte):** * *Transform-set:* ESP con AES-256 y HMAC-SHA-256, configurado en `mode transport` para encriptar exclusivamente el *payload* GRE, reduciendo el *overhead*.
  * *IPsec Profile:* Fusión de los parámetros de Fase 2 con el Perfil IKEv2.
* **Enrutamiento Dinámico:** * **OSPFv2 (Área 0)** activado sobre las interfaces lógicas para el descubrimiento automático de las topologías LAN subyacentes.

## 🛠️ Flujo de Despliegue
Implementación estructurada en la CLI de Cisco:
1. **Preparación de Infraestructura:** Configuración de direccionamiento base y enrutamiento hacia el ISP.
2. **Construcción de Seguridad IKEv2:** Despliegue de los bloques criptográficos (`proposal`, `policy`, `keyring` y `profile`).
3. **Definición IPsec:** Creación del `transform-set` en modo transporte y empaquetamiento en un perfil de protección.
4. **Instanciación GRE:** Creación de la interfaz `Tunnel0`, definición del origen/destino de la encapsulación y aplicación de la seguridad IPsec.
5. **Inyección de OSPF:** Habilitación de procesos de enrutamiento directamente sobre el túnel y las interfaces LAN, permitiendo una convergencia dinámica sin rutas estáticas.

## 🔍 Auditoría y Diagnóstico
Herramientas avanzadas de auditoría en Cisco CLI para validar las adyacencias y el establecimiento del canal seguro:

```ios
! Verificar la formación de la asociación de seguridad IKEv2
show crypto ikev2 sa

! Validar parámetros del perfil IKEv2 seleccionado
show crypto ikev2 session detail

! Confirmar la encapsulación en Modo Transporte (Fase 2)
show crypto ipsec sa

! Verificar el establecimiento de la adyacencia OSPF a través de la VPN
show ip ospf neighbor

! Revisar la tabla de enrutamiento para validar las rutas inyectadas dinámicamente
show ip route ospf
