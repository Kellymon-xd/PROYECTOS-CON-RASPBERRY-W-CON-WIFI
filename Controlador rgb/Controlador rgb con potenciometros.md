# Control RGB con Potenciómetros

Este proyecto permite leer **3 potenciómetros** conectados al Raspberry Pi Pico W y mostrar un color RGB en una página web local.

Cada potenciómetro controla un canal:

- Potenciómetro 1: Rojo
- Potenciómetro 2: Verde
- Potenciómetro 3: Azul

El Pico W crea una página web donde se muestra un cuadro de color y los valores RGB actuales.

---

## 1. Componentes necesarios

| Cantidad | Componente |
|---:|---|
| 1 | Raspberry Pi Pico W |
| 3 | Potenciómetros |
| 1 | Protoboard |
| 11 | Cables Dupont |

---

## 2. Conexión correcta de cada potenciómetro

Cada potenciómetro tiene 3 patas:

```text
Pata izquierda  -> 3V3
Pata central    -> ADC del Pico
Pata derecha    -> GND
```

Si el valor sube al revés, solo intercambia las patas laterales.  
La pata central siempre debe ir al ADC.

---

## 3. Tabla de conexión de los potenciómetros

| Canal | Potenciómetro | Pata izquierda | Pata central | Pata derecha |
|---|---|---|---|---|
| Rojo | Potenciómetro R | 3V3 | GP26 / ADC0 | GND |
| Verde | Potenciómetro G | 3V3 | GP27 / ADC1 | GND |
| Azul | Potenciómetro B | 3V3 | GP28 / ADC2 | GND |

![alt text](image.png)

En el código:

```python
pot_r = machine.ADC(26)
pot_g = machine.ADC(27)
pot_b = machine.ADC(28)
```

---

## 4. Importante: no usar VBUS ni 5V

Los pines ADC del Raspberry Pi Pico W trabajan hasta **3.3V**.

Por eso los potenciómetros deben conectarse a:

```text
3V3
GND
ADC
```

No conectar los potenciómetros a:

```text
VBUS / 5V
```

porque puede dañar los pines ADC del Pico W.

---

## 5. ¿Por qué nunca baja exactamente a cero?

Es normal que el ADC no marque `0` exacto. En las pruebas, el mínimo puede quedar cerca de:

```text
RAW: 800
Voltaje: 0.04 V
```

Eso prácticamente es cero para uso normal.

Las causas pueden ser:

- Ruido del ADC.
- Cables largos.
- Protoboard.
- Tolerancia del potenciómetro.
- Ruido eléctrico.
- Lectura interna del ADC del Pico W.

Para corregirlo se usa calibración con zona muerta.

---

## 7. Calibración usada

Este código usa:

```python
ADC_MIN = 1200
ADC_MAX = 65000
```

Eso significa:

| RAW leído | RGB resultante |
|---:|---:|
| 0 a 1200 | 0 |
| 65000 o más | 255 |
| Entre 1200 y 65000 | Se escala entre 0 y 255 |

Así, aunque el potenciómetro mínimo marque `RAW 832`, el RGB será `0`.

---

## 8. Código de prueba de un potenciómetro

Antes de usar la web, puedes probar un solo potenciómetro en GP26.

```python
import machine
import time

pot = machine.ADC(26)

while True:
    raw = pot.read_u16()
    voltaje = raw * 3.3 / 65535

    print("RAW:", raw, "Voltaje:", voltaje)
    time.sleep(0.2)
```

Al girarlo debe cambiar entre cerca de 0V y 3.3V.

---

## 9. Código de prueba de los tres potenciómetros

```python
import machine
import time

pot_r = machine.ADC(26)
pot_g = machine.ADC(27)
pot_b = machine.ADC(28)

while True:
    r = pot_r.read_u16()
    g = pot_g.read_u16()
    b = pot_b.read_u16()

    print("R:", r, "G:", g, "B:", b)

    time.sleep(0.3)
```

---

## 10. Código completo con página web

Guarda este código en Thonny como:

```text
main.py
```

Código:

```python
import machine
import network
import socket
import time
import ujson

# =========================
# POTENCIÓMETROS
# =========================

pot_r = machine.ADC(26)  # GP26 / ADC0
pot_g = machine.ADC(27)  # GP27 / ADC1
pot_b = machine.ADC(28)  # GP28 / ADC2

# =========================
# WIFI
# =========================

ssid = "NOMBRE-DEL-WIFI"
password = "CONTRASEÑA-DEL WIFI"

# =========================
# CALIBRACIÓN ADC
# =========================

ADC_MIN = 1200
ADC_MAX = 65000


def connect_wifi():
    wlan = network.WLAN(network.STA_IF)
    wlan.active(True)
    wlan.connect(ssid, password)

    print("Conectando...")

    while not wlan.isconnected():
        print("Esperando WiFi...")
        time.sleep(1)

    ip = wlan.ifconfig()[0]
    print("IP:", ip)

    return ip


def map_value(value):
    if value <= ADC_MIN:
        return 0

    if value >= ADC_MAX:
        return 255

    return int((value - ADC_MIN) * 255 / (ADC_MAX - ADC_MIN))


def web_page():
    return """<!DOCTYPE html>
<html>
<head>
    <title>Control RGB con Potenciometros</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <script>
        function updateColor() {
            fetch('/data')
                .then(response => response.json())
                .then(data => {
                    document.getElementById('color-box').style.backgroundColor = data.color;

                    document.getElementById('values').innerHTML =
                        `R: ${data.r} G: ${data.g} B: ${data.b}`;

                    document.getElementById('raw').innerHTML =
                        `RAW R: ${data.r_raw} | RAW G: ${data.g_raw} | RAW B: ${data.b_raw}`;
                })
                .catch(error => console.log(error));
        }

        setInterval(updateColor, 500);
        updateColor();
    </script>

    <style>
        body {
            font-family: Arial;
            text-align: center;
            margin-top: 50px;
            background: #111827;
            color: white;
        }

        #color-box {
            width: 200px;
            height: 200px;
            margin: 20px auto;
            border: 3px solid white;
            border-radius: 15px;
        }

        .card {
            background: #1f2937;
            max-width: 450px;
            margin: auto;
            padding: 25px;
            border-radius: 15px;
        }

        .dato {
            background: #374151;
            padding: 10px;
            margin: 10px;
            border-radius: 8px;
        }
    </style>
</head>

<body>
    <div class="card">
        <h1>Controlador RGB</h1>

        <div id="color-box"></div>

        <div id="values" class="dato">R: 0 G: 0 B: 0</div>
        <div id="raw" class="dato">RAW R: 0 | RAW G: 0 | RAW B: 0</div>
    </div>
</body>
</html>
"""


def read_sensors():
    r_raw = pot_r.read_u16()
    g_raw = pot_g.read_u16()
    b_raw = pot_b.read_u16()

    r = map_value(r_raw)
    g = map_value(g_raw)
    b = map_value(b_raw)

    print("RAW -> R:", r_raw, "G:", g_raw, "B:", b_raw)
    print("RGB -> R:", r, "G:", g, "B:", b)

    return r, g, b, r_raw, g_raw, b_raw


def start_server(ip):
    addr = socket.getaddrinfo("0.0.0.0", 80)[0][-1]

    s = socket.socket()
    s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    s.bind(addr)
    s.listen(1)

    print("Servidor en:", ip)
    print("Abre en navegador: http://" + ip)

    while True:
        cl, addr = s.accept()
        request = cl.recv(1024)

        if b"/data" in request:
            r, g, b, r_raw, g_raw, b_raw = read_sensors()

            response = ujson.dumps({
                "r": r,
                "g": g,
                "b": b,
                "r_raw": r_raw,
                "g_raw": g_raw,
                "b_raw": b_raw,
                "color": "rgb({},{},{})".format(r, g, b)
            })

            cl.send("HTTP/1.0 200 OK\r\n")
            cl.send("Content-type: application/json\r\n")
            cl.send("Connection: close\r\n\r\n")
            cl.send(response)

        elif b"/favicon.ico" in request:
            cl.send("HTTP/1.0 204 No Content\r\n")
            cl.send("Connection: close\r\n\r\n")

        else:
            cl.send("HTTP/1.0 200 OK\r\n")
            cl.send("Content-type: text/html\r\n")
            cl.send("Connection: close\r\n\r\n")
            cl.send(web_page())

        cl.close()


try:
    ip = connect_wifi()
    start_server(ip)

except KeyboardInterrupt:
    machine.reset()
```

---

## 11. Cómo ejecutar

1. Abrir Thonny.
2. Conectar el Raspberry Pi Pico W.
3. Guardar el código como `main.py`.
4. Ejecutar.
5. Esperar la IP en consola.

Ejemplo:

```text
IP: 192.168.1.199
```

6. Abrir en navegador:

```text
http://192.168.1.199
```

---

## 12. Problemas comunes

### El valor nunca baja a 0

Es normal si el RAW queda cerca de 800 o 1000.  
El código usa `ADC_MIN = 1200` para convertir eso a RGB 0.

---

### Siempre marca 65535

Revisar:

- El pin central del potenciómetro debe ir al ADC.
- Una pata lateral debe ir a 3V3.
- La otra pata lateral debe ir a GND.
- No conectar el centro directo a 3V3.

---

### Siempre marca valores bajos

Revisar:

- El centro del potenciómetro puede estar conectado a GND.
- Falta conexión a 3V3.
- El potenciómetro está girado completamente al mínimo.
- Hay un cable flojo.

---

### El valor sube al revés

Intercambia las patas laterales:

```text
3V3 <-> GND
```

La pata central no se cambia.

---

### La página se pone lenta

Cambia:

```javascript
setInterval(updateColor, 500);
```

por:

```javascript
setInterval(updateColor, 1000);
```

---

## 13. Resumen rápido de conexión

```text
Pot R:
3V3 -> pata lateral
GP26 -> pata central
GND -> pata lateral

Pot G:
3V3 -> pata lateral
GP27 -> pata central
GND -> pata lateral

Pot B:
3V3 -> pata lateral
GP28 -> pata central
GND -> pata lateral
```

No usar VBUS ni 5V para los potenciómetros.
