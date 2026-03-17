# Plataforma de Control PID - Take Home Lab 🚀

Plataforma de hardware educacional diseñada en KiCad para el modelado y control de sistemas físicos. Este proyecto utiliza un **ESP32-S3** como unidad de procesamiento central para implementar algoritmos de control PID sobre tres plantas distintas.

## 🛠️ Características Principales
* **Planta 1 (Cinemática):** Control de velocidad/posición de un Motor DC N20 con encoder de cuadratura.
* **Planta 2 (Óptica):** Control de intensidad lumínica usando un lazo cerrado con un actuador LED y sensor LDR.
* **Planta 3 (Electrónica):** Conmutación y enrutamiento analógico mediante el IC CD4066.
* **Interfaz:** Conexión directa para pantalla TFT SPI y potenciómetro para ajuste manual de *Setpoint*.
* **Alimentación:** Módulo integrado HLK-5M05 para conexión directa y segura a 110V AC.

## 📂 Contenido del Repositorio
* `takehomelab.kicad_pro / sch / pcb`: Archivos fuente del diseño (KiCad).
* `Esquematico.pdf`: Diagrama de conexiones para lectura rápida.
* `Gerbers_Plataforma.zip`: Archivos de manufactura listos para enviar a JLCPCB o similar.
* `/Firmware`: Código base de control para el ESP32-S3.

---

## 📋 Lista de Materiales Completa (BOM)

### Componentes Soldables (Placa Base)
| Ref. | Componente / Valor | Cant. | Huella / Tipo de Empaquetado |
| :--- | :--- | :---: | :--- |
| **PS1** | Módulo Fuente HLK-5M05 | 1 | THT (Módulo encapsulado) |
| **U1** | Regulador AMS1117-3.3 | 1 | SMD (SOT-223) |
| **U2** | IC CD4066BE | 1 | THT (DIP-14) |
| **Q1** | Transistor TIP120 | 1 | THT (TO-220-3 Vertical) |
| **D1** | Diodo 1N4007 | 1 | THT (DO-41 / SOD81) |
| **D2** | LED 5mm | 1 | THT (LED D5.0mm) |
| **R15** | Fotorresistencia LDR03 | 1 | THT (LDR 10x8.5mm) |
| **RV1** | Potenciómetro (Single) | 1 | THT (Alps RK163 Horizontal) |
| **SW1** | Push Button 6mm | 1 | THT (SW_PUSH_6mm) |
| **J1** | Bornera (Terminal Block) | 1 | THT (Phoenix MKDS 2-pines, 5.08mm) |
| **J2, J3** | Header Hembra 1x22 | 2 | THT (PinSocket 2.54mm, para ESP32) |
| **J5** | Header Hembra 1x08 | 1 | THT (PinSocket 2.54mm, para TFT) |
| **J6** | Header Macho 1x06 | 1 | THT (PinHeader 2.54mm, para Motor) |
| **R1-R3** | Resistencia 1MΩ (1/4W) | 3 | THT (Axial DIN0207) |
| **R10-R12**| Resistencia 15kΩ (1/4W) | 3 | THT (Axial DIN0207) |
| **R4-R9, R16**| Resistencia 10kΩ (1/4W) | 7 | THT (Axial DIN0207) |
| **R13** | Resistencia 1kΩ (1/4W) | 1 | THT (Axial DIN0207) |
| **R14** | Resistencia 330Ω (1/4W) | 1 | THT (Axial DIN0207) |
| **C1-C3** | Capacitor Cerámico 1µF | 3 | THT (Disco D5.0mm) |
| **C4-C5** | Capacitor Electrolítico 10µF| 2 | THT (Radial D5.0mm) |

### Periféricos y Módulos Externos (Plug & Play)
| Componente | Descripción | Cant. |
| :--- | :--- | :---: |
| **ESP32-S3-WROOM-1** | Tarjeta de desarrollo (DevKit) de 44 pines | 1 |
| **Motor DC N20** | Micromotor reductor con encoder de cuadratura | 1 |
| **Pantalla TFT SPI** | Módulo de visualización (conector de 8 pines) | 1 |
| **Cable AC 110V** | Clavija estándar de 2 polos | 1 |

---
**Autor:** Isaac Emmanuel Gudiño Jacobo  
**Institución:** Universidad de Guadalajara (UDG) - CUCEI
