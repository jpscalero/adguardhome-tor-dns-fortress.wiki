# 🔒 Criptografía DNSSEC y Seguridad Criptográfica

[Español](Criptografia-DNSSEC-y-Seguridad-Criptografica) · [English](Criptografia-DNSSEC-y-Seguridad-Criptografica-en) · [Français](Criptografia-DNSSEC-y-Seguridad-Criptografica-fr) · [Deutsch](Criptografia-DNSSEC-y-Seguridad-Criptografica-de) · [Português](Criptografia-DNSSEC-y-Seguridad-Criptografica-pt) · [Italiano](Criptografia-DNSSEC-y-Seguridad-Criptografica-it) · [Polski](Criptografia-DNSSEC-y-Seguridad-Criptografica-pl) · [Русский](Criptografia-DNSSEC-y-Seguridad-Criptografica-ru) · [中文](Criptografia-DNSSEC-y-Seguridad-Criptografica-zh) · [العربية](Criptografia-DNSSEC-y-Seguridad-Criptografica-ar) · [Ελληνικά](Criptografia-DNSSEC-y-Seguridad-Criptografica-el) · [Svenska](Criptografia-DNSSEC-y-Seguridad-Criptografica-sv)

> **Actualizado v2.2.10 (2026-12-18):** verificación criptográfica del instalador (SHA-256 fijado y Authenticode de `AdGuardHome.exe`), manifiesto de integridad SHA-256 de 49 ficheros en `C:\AdGuardHome` y generación DPAPI del topic ntfy. · [Idiomas](Idiomas) · [Changelog](https://github.com/jpscalero/adguardhome-tor-dns-fortress/blob/main/CHANGELOG.md)


En la arquitectura de la fortaleza, el cifrado del canal de transporte (DoH sobre Tor) resuelve la **confidencialidad** y el **anonimato**, pero no la **autenticidad** del dato en su origen. 

Para garantizar que nadie pueda adulterar la respuesta DNS, el sistema implementa **DNSSEC (Domain Name System Security Extensions)** y un módulo de detección de **Bogus NXDOMAIN**.

---

## 1. Cadena de Confianza Criptográfica de DNSSEC

DNSSEC añade firmas digitales a los registros DNS basadas en criptografía de clave asimétrica (ECDSA / RSA-SHA256).

```mermaid
graph TD
    Root["🔑 Zona Raíz (.)<br/>Clave KSK Raíz (ICANN)"] -->|Firma DS| TLD["🔑 Zona TLD (.org / .com)<br/>Clave ZSK / KSK de Zona"]
    TLD -->|Firma DS| Domain["🔑 Zona de Dominio (github.com)<br/>Clave Pública del Dominio"]
    Domain -->|Firma RRSIG| Record["📄 Registros A / AAAA / HTTPS<br/>(Datos Verificados)"]
    
    subgraph ValidacionLocal ["🛡️ Validación Criptográfica en AdGuard Home"]
        Record -.->|Comprobación RRSIG| Validator["Cálculo Criptográfico Local<br/>(enable_dnssec: true)"]
        Validator -->|Firma Válida| Trust["✅ Auténtico y No Modificado"]
        Validator -->|Firma Inválida / Tamper| Drop["🚨 SERVFAIL (Ataque Bloqueado)"]
    end
```

### Registros Involucrados
1. **RRSIG (Resource Record Signature):** Contiene la firma digital calculada sobre un conjunto de registros (RRset) utilizando la clave privada de la zona.
2. **DNSKEY:** Contiene la clave pública utilizada por AdGuard Home para validar la firma `RRSIG`.
3. **DS (Delegation Signer):** El *hash* criptográfico de la clave `DNSKEY` publicado en la zona padre (ej. en `.com` para el dominio `ejemplo.com`), creando una cadena ininterrumpida hasta la clave raíz de ICANN.
4. **NSEC / NSEC3 (Next Secure Record):** Demostración criptográfica autenticada de que un dominio **no existe**, evitando que intermediarios inventen respuestas o supriman dominios legítimos.

---

## 2. Amenazas Mitigadas por DNSSEC en la Fortaleza

| Ataque Mitigado | Mecanismo del Ataque | Cómo lo Frena DNSSEC |
| :--- | :--- | :--- |
| **Envenenamiento de Caché (Ataque de Kaminsky)** | Inyección de paquetes UDP falsificados con IDs de transacción adivinados para asociar un banco con una IP maliciosa. | El atacante no posee la clave privada para generar un registro `RRSIG` matemáticamente coherente. AdGuard Home descarta la respuesta corrupta. |
| **Secuestro de Rutas BGP (BGP Hijacking)** | Anuncio de rutas fraudulentas por AS maliciosos para interceptar tráfico hacia servidores DNS públicos. | Aunque el tráfico caiga en un servidor DNS impostor, cualquier respuesta alterada carecerá de firma válida y se rechazará. |
| **Suplantación de Dominios por ISP** | Operadores que redirigen sitios censurados hacia portales de bloqueo gubernamental. | La firma del sitio legítimo no coincidirá con la IP del portal de bloqueo del ISP, resultando en rechazo inmediato. |

---

## 3. Defensa Contra Secuestro "Bogus NXDOMAIN"

### La Práctica Abusiva de los ISPs
Cuando un usuario teclea un dominio inexistente (ej. `web-que-no-existe-12345.com`), el estándar DNS estipula devolver un código de respuesta **`NXDOMAIN`** (Non-Existent Domain).

Sin embargo, numerosos proveedores de internet (Movistar/Telefónica, Vodafone, Orange, Comcast, Verizon) interceptan las consultas que deberían devolver `NXDOMAIN` y responden con una **dirección IP falsa** perteneciente a sus propios servidores de publicidad:
* Redirigen al navegador a portales con anuncios, enlaces patrocinados y píxeles de rastreo.
* Rompen las aplicaciones que dependen de recibir un `NXDOMAIN` legítimo para validar nombres o detectar disponibilidad de servicios.

### La Lista Bogus NXDOMAIN en `AdGuardHome.yaml`
En la fortaleza, configuramos la directiva `bogus_nxdomain` con las IPs de secuestro más extendidas:

```yaml
dns:
  bogus_nxdomain:
    - 92.242.140.21       # Barefruit ISP Hijack
    - 92.242.132.16       # Barefruit ISP Hijack
    - 92.242.132.24       # Barefruit ISP Hijack
    - 212.166.190.241     # Telefónica / Movistar España DNS Redirector
    - 212.166.190.242     # Telefónica / Movistar España DNS Redirector
    - 80.58.61.250        # Terra Networks / Telefónica Ads
    - 80.58.61.254        # Terra Networks / Telefónica Ads
    - 62.36.225.150       # Vodafone España Redirector
    - 146.112.61.106      # OpenDNS Block/Search Guide
    - 8.15.7.117          # Level 3 Search Hijack
    - 8.15.7.118          # Level 3 Search Hijack
    - 63.251.179.17       # Qwest / CenturyLink Hijack
```

**Mecanismo de acción:** Si cualquier servidor upstream devuelve una dirección IP listada en `bogus_nxdomain`, AdGuard Home detecta el secuestro comercial, desecha la IP y entrega al cliente el código `NXDOMAIN` estándar limpio.

---

## 4. Matriz Comparativa de Privacidad de Protocolos

| Protocolo | Cifrado en Tránsito | Autenticidad de Datos | Ocultación de IP al Resolvedor | Evasión de DPI en ISP |
| :--- | :---: | :---: | :---: | :---: |
| **DNS Plano (UDP 53)** | ❌ No | ❌ No | ❌ No (IP expuesta al ISP y servidor) | ❌ Nula |
| **DNS-over-TLS (DoT 853)** | ✅ TLS | ⚠️ Solo si hay DNSSEC | ❌ No (IP expuesta al servidor) | ⚠️ Pobre (puerto 853 fácilmente bloqueable) |
| **DNS-over-HTTPS (DoH 443)**| ✅ TLS | ⚠️ Solo si hay DNSSEC | ❌ No (IP expuesta al servidor) | 🟡 Media (mezclado con tráfico web 443) |
| **Fortaleza (DoH + Tor + DNSSEC + GDPI)** | ✅ TLS + Tor | ✅ **Criptografía DNSSEC** | ✅ **100% Anónimo (IP de Nodo de Salida Tor)** | ✅ **Máxima (WinDivert fragmentación TCP)** |

---
*Documentación actualizada a v2.2.10; consulta [Idiomas](Idiomas) para las 12 portadas y los documentos traducidos del repositorio.*
