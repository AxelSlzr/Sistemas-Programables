# BlindSpot AI (BS-AI) — Sistema Inalámbrico de Detección en Puntos Ciegos

- **Institución:** Tecnológico Nacional de México — Instituto Tecnológico de León
- **Carrera:** Ingeniería en Sistemas Computacionales
- **Materia:** Sistemas Programables
- **Asesora:** Ma. Verónica Tapia Ibarra
- **Proyecto:** BlindSpot AI (BS-AI) — Sistema Auxiliar para Detectar Personas y Obstáculos en Puntos Ciegos
- **Objetivo:** Diseñar e implementar un sistema inalámbrico de baja latencia basado en dos microcontroladores ESP32 enlazados por **ESP-NOW** y en fusión multisensor (ultrasonido HC-SR04, movimiento PIR SR501 e infrarrojo TCRT5000) que detecte personas u objetos en puntos ciegos y alerte en tiempo real mediante una pantalla OLED SSD1306.
- **Integrantes:**
  - Diego Martínez Caudillo
  - Axel Salazar
- **Video demostrativo:** [COMPLETAR: link de YouTube o Drive]
- **Repositorio:** <https://github.com/AxelSlzr/Sistemas-Programables>
- **Reporte final:** [`Docs/Reporte Final.docx`](Docs/Reporte%20Final.docx)

---

## Cómo funciona

```
 MÓDULO EMISOR (punto ciego)                         MÓDULO RECEPTOR (cabina)
 ┌───────────────────────────┐                       ┌──────────────────────────┐
 │ HC-SR04 (mediana de 3)    │                       │ Zonas con histéresis 5 cm│
 │ PIR SR501 (retención 5 s) ├──► ESP32 ─── ESP-NOW ──► ESP32 ──► OLED SSD1306  │
 │ IR TCRT5000               │   trama "pir,dist,ir"  │ Alarma si >= 2 sensores  │
 └───────────────────────────┘   2.4 GHz, sin router  └──────────────────────────┘
```

## Comunicación inalámbrica: ESP-NOW

El corazón del sistema es el enlace **ESP-NOW** entre los dos ESP32. Es un protocolo de Espressif que envía tramas de hasta 250 bytes directamente de una tarjeta a otra, identificándolas por su dirección MAC, usando la radio de 2.4 GHz del Wi-Fi **sin router, sin dirección IP, sin internet y sin emparejamiento**.

| Opción | ¿Por qué no / por qué sí? |
| :--- | :--- |
| Cable | Hay que atravesar la carrocería; ruido eléctrico y falsos contactos. |
| Wi-Fi con router (HTTP/MQTT) | En un auto no hay router; si se cae el punto de acceso, se cae el sistema; cientos de ms de retraso. |
| Bluetooth (BLE) | Requiere emparejar y reconectar; más complejo en MicroPython para flujo continuo. |
| **ESP-NOW** ✅ | Directo ESP32 → ESP32, milisegundos de latencia, bajo consumo, decenas de metros de alcance. |

Detalles: [`Servidor/comunicacion_espnow.md`](Servidor/comunicacion_espnow.md).

## ¿Y MQTT, Firebase e IA?

En la propuesta inicial estaban contemplados, pero al probar el prototipo cambiamos el enfoque:

- **MQTT → ESP-NOW:** MQTT necesita broker y Wi-Fi/internet; en un carro no hay red y el aviso se puede tardar. ESP-NOW conecta las ESP32 directo, sin broker. En lugar de tópicos, hay un solo mensaje `pir,dist,ir`.
- **Firebase:** no lo usamos porque el sistema tiene que reaccionar en el momento sin depender de señal. Queda como mejora futura para guardar un historial de alarmas.
- **IA:** la visión con ESP32-CAM + PC agregaba retraso y dependía de una computadora. La decisión la toma la lógica del receptor (fusión de 3 sensores, mediana, histéresis y alarma con 2 o más sensores), que corre en la propia ESP32. No es aprendizaje automático, es fusión de sensores con reglas.

## ¿Por qué el teléfono y no actuadores físicos?

El diseño inicial ([`Docs/BlindSpot AI - Sensores y Actuadores.pdf`](Docs/)) incluía semáforo de LEDs, buzzer y ESP32-CAM. En el prototipo final **no se instalaron**: la OLED es el indicador principal y el **teléfono del conductor** se usa como aviso complementario, porque ya tiene pantalla a color, bocina, vibración y cámara; se ahorró costo, soldadura y puntos de falla, y el código queda listo para agregarlos después (`BUZZER_PIN` en `receptor.py`). El teléfono **no reemplaza a ESP-NOW** (los celulares no hablan ese protocolo): la alarma siempre viaja ESP32 → ESP32 y se muestra en la OLED aunque el teléfono esté apagado. Detalles: [`Interfaz/pantalla_oled.md`](Interfaz/pantalla_oled.md).

---

## Estructura del Repositorio

- `HAL/`: Código fuente en MicroPython para ambos nodos ESP32.
  - `emisor.py`: Lectura de sensores (HC-SR04 con filtro de mediana de 3 muestras, PIR con retención de 5 s e IR), empaquetado CSV y transmisión por ESP-NOW (espera de 50 ms entre envíos; ~150–250 ms por ciclo contando las lecturas).
  - `receptor.py`: Recepción ESP-NOW, clasificación por zonas de riesgo con histéresis de 5 cm, regla de alarma multisensor (>= 2 sensores activos) y despliegue visual en OLED SSD1306.
  - `obtener_mac.py`: Utilidad para leer la dirección MAC del receptor.
- `Servidor/`: Documentación del enlace inalámbrico directo peer-to-peer ESP-NOW (`comunicacion_espnow.md`).
- `Interfaz/`: Especificación de la interfaz de cabina: pantalla OLED y teléfono (`pantalla_oled.md`).
- `Docs/`: Reporte final y especificación gráfica de ubicación de sensores y actuadores.
- `requirements.txt`: Herramientas para cargar el firmware MicroPython desde la PC.

---

## Tabla de Conexiones (HAL)

| Nodo | Componente | Pin ESP32 | Protocolo / Modo | Función |
| :--- | :--- | :--- | :--- | :--- |
| **Emisor** | Sensor de Movimiento PIR (SR501) | `GPIO 27` | Entrada digital | Detecta presencia y retiene estado por 5 s |
| **Emisor** | Ultrasónico HC-SR04 (`TRIG`) | `GPIO 5` | Salida digital | Pulso de disparo de 10 µs |
| **Emisor** | Ultrasónico HC-SR04 (`ECHO`) | `GPIO 18` | Entrada digital | Medición de distancia (2 a 450 cm) |
| **Emisor** | Sensor Infrarrojo (TCRT5000) | `GPIO 26` | Entrada digital | Confirmación óptica de proximidad |
| **Emisor** | Radio Wi-Fi interna | — | ESP-NOW (2.4 GHz) | Envía la trama `pir,dist,ir` al receptor |
| **Receptor** | Radio Wi-Fi interna | — | ESP-NOW (2.4 GHz) | Recibe tramas; aviso `SIN SENAL` si pasan > 2 s |
| **Receptor** | Pantalla OLED SSD1306 (`SDA`) | `GPIO 21` | Bus I2C (400 kHz) | Datos del display 128×64 |
| **Receptor** | Pantalla OLED SSD1306 (`SCL`) | `GPIO 22` | Bus I2C (400 kHz) | Reloj del display 128×64 |
| **Receptor** | Buzzer *(no instalado)* | `GPIO 25` | Salida digital | Reservado; `BUZZER_PIN = None` por defecto |

---

## Niveles de Alerta en Pantalla OLED

| Estado | Condición | Indicador Visual |
| :--- | :--- | :--- |
| **LIBRE** | Distancia > 150 cm o sin eco | Pantalla normal (`0xA6`) |
| **PRECAUCION** | 81 cm a 150 cm | Distancia + barra proporcional |
| **CUIDADO** | 41 cm a 80 cm | Distancia + barra alta |
| **!! ALTO !!** | <= 40 cm | Pantalla invertida (`0xA7`) |
| **!! ALARMA !!** | >= 2 sensores activos (`PIR`, `IR`, `ULT <= 100 cm`) | Pantalla invertida + lista de sensores activos |
| **SIN SENAL** | > 2 s sin recibir tramas ESP-NOW | Aviso de revisión del emisor |

---

## Instalación y Ejecución

1. Instala las herramientas en tu PC:
   ```bash
   pip install -r requirements.txt
   ```
2. Graba MicroPython en **cada** ESP32 (descarga el `.bin` para ESP32 desde <https://micropython.org/download/ESP32_GENERIC/>; cambia `COM3` por tu puerto):
   ```bash
   esptool.py --chip esp32 --port COM3 erase_flash
   esptool.py --chip esp32 --port COM3 --baud 460800 write_flash -z 0x1000 ESP32_GENERIC-xxxx.bin
   ```
3. Conecta el **receptor** y obtén su dirección MAC:
   ```bash
   mpremote connect COM3 run HAL/obtener_mac.py
   ```
   Copia esa MAC en la variable `MAC_RECEPTOR` de `HAL/emisor.py` (formato `b'\x6c\xc8\x40\x55\x4e\xa0'`).
4. Carga el programa del **receptor** (con la librería de la OLED) como `main.py`:
   ```bash
   mpremote connect COM3 mip install ssd1306
   mpremote connect COM3 cp HAL/receptor.py :main.py
   ```
5. Conecta el **emisor** y carga su programa:
   ```bash
   mpremote connect COM4 cp HAL/emisor.py :main.py
   ```
6. Reinicia ambas tarjetas (botón `EN`). La OLED mostrará `ESP-NOW ACTIVO / Esperando datos...` y en cuanto llegue la primera trama empezará a mostrar la distancia.

> También puedes usar Thonny: abre cada archivo y guárdalo en el dispositivo como `main.py`.
