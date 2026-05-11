# Sistema de Vigilancia con Raspberry Pi Pico W

Proyecto de conteo de personas con Raspberry Pi Pico W, sensor ultrasónico HC-SR04, dos LEDs, dos displays de 7 segmentos y una página web local.

---

## 1. Componentes

| Cantidad | Componente |
|---:|---|
| 1 | Raspberry Pi Pico W |
| 1 | Sensor ultrasónico HC-SR04 |
| 2 | Displays de 7 segmentos |
| 2 | LEDs |
| 2 | Resistencias para LEDs, 220 Ω a 330 Ω |
| 14 | Resistencias para segmentos, 220 Ω a 330 Ω |
| 2 | Resistencias para divisor de voltaje del ECHO, 1 kΩ y 2 kΩ |
| Varios | Cables Dupont |
| 1 o 2 | Protoboards |

---

## 2. ¿Es cátodo común o ánodo común?

Por el código no se puede confirmar físicamente el tipo exacto del display, porque eso depende del componente real.  
Pero el código está configurado para **cátodo común**, porque usa:

```python
DISPLAY_ANODO_COMUN = False
```

y los segmentos se manejan así:

```text
1 = segmento encendido
0 = segmento apagado
```

Eso normalmente corresponde a **cátodo común**.

### Si es cátodo común

| Pin común del display | Conexión |
|---|---|
| COM | GND |

Código:

```python
DISPLAY_ANODO_COMUN = False
```

### Si es ánodo común

| Pin común del display | Conexión |
|---|---|
| COM | 3V3 |

Código:

```python
DISPLAY_ANODO_COMUN = True
```

Si los números se ven invertidos, raros o con segmentos al revés, cambia `DISPLAY_ANODO_COMUN`.

---

## 3. Conexión del sensor ultrasónico HC-SR04

| HC-SR04 | Raspberry Pi Pico W | Nota |
|---|---|---|
| VCC | VBUS / 5V | Alimentación |
| GND | GND | Tierra |
| TRIG | GP28 | Disparo |
| ECHO | GP22 | Respuesta del sensor |

En el código:

```python
TRIG_PIN = 28
ECHO_PIN = 22
```

---

## 4. Protección para ECHO

El pin ECHO del HC-SR04 puede entregar 5V. El Raspberry Pi Pico W trabaja con 3.3V.  
Lo más seguro es usar divisor de voltaje.

| Conexión | Resistencia |
|---|---|
| ECHO del HC-SR04 hacia GP22 | 1 kΩ en serie |
| GP22 hacia GND | 2 kΩ |

Diagrama:

```text
ECHO HC-SR04 ---- resistencia 1 kΩ ---- GP22
                                      |
                                      resistencia 2 kΩ
                                      |
                                     GND
```

---

## 5. Conexión de LEDs

| LED | Pico W | Resistencia |
|---|---|---|
| LED detección | GP26 | 220 Ω a 330 Ω |
| LED acción | GP27 | 220 Ω a 330 Ω |

Conexión:

```text
GP26 -> resistencia -> patita larga LED 1
patita corta LED 1 -> GND

GP27 -> resistencia -> patita larga LED 2
patita corta LED 2 -> GND
```

---

## 6. Display 1: decenas

| Segmento | Pin del Pico W | Resistencia recomendada |
|---|---|---|
| A | GP0 | 220 Ω a 330 Ω |
| B | GP1 | 220 Ω a 330 Ω |
| C | GP2 | 220 Ω a 330 Ω |
| D | GP3 | 220 Ω a 330 Ω |
| E | GP4 | 220 Ω a 330 Ω |
| F | GP5 | 220 Ω a 330 Ω |
| G | GP6 | 220 Ω a 330 Ω |

En el código:

```python
display1_pins = [0, 1, 2, 3, 4, 5, 6]
```

Correspondencia:

```text
[0, 1, 2, 3, 4, 5, 6]
 A  B  C  D  E  F  G
```

---

## 7. Display 2: unidades

| Segmento | Pin del Pico W | Resistencia recomendada |
|---|---|---|
| A | GP8 | 220 Ω a 330 Ω |
| B | GP9 | 220 Ω a 330 Ω |
| C | GP10 | 220 Ω a 330 Ω |
| D | GP11 | 220 Ω a 330 Ω |
| E | GP12 | 220 Ω a 330 Ω |
| F | GP13 | 220 Ω a 330 Ω |
| G | GP14 | 220 Ω a 330 Ω |

En el código:

```python
display2_pins = [8, 9, 10, 11, 12, 13, 14]
```

Correspondencia:

```text
[8, 9, 10, 11, 12, 13, 14]
 A  B   C   D   E   F   G
```

---

## 8. Resistencias de los displays

Cada segmento del display funciona como un LED, por eso debe llevar resistencia.

### Forma recomendada

```text
GPIO del Pico -> resistencia 330 Ω -> segmento del display
```

Total recomendado:

| Display | Resistencias |
|---|---:|
| Display 1 | 7 |
| Display 2 | 7 |
| Total | 14 |


---

## 9. Resumen general de conexiones

| Componente | Pin | Pico W |
|---|---|---|
| HC-SR04 | VCC | VBUS / 5V |
| HC-SR04 | GND | GND |
| HC-SR04 | TRIG | GP28 |
| HC-SR04 | ECHO | GP22 con divisor de voltaje |
| LED detección | Ánodo | GP26 con resistencia |
| LED detección | Cátodo | GND |
| LED acción | Ánodo | GP27 con resistencia |
| LED acción | Cátodo | GND |
| Display 1 | A | GP0 con resistencia |
| Display 1 | B | GP1 con resistencia |
| Display 1 | C | GP2 con resistencia |
| Display 1 | D | GP3 con resistencia |
| Display 1 | E | GP4 con resistencia |
| Display 1 | F | GP5 con resistencia |
| Display 1 | G | GP6 con resistencia |
| Display 2 | A | GP8 con resistencia |
| Display 2 | B | GP9 con resistencia |
| Display 2 | C | GP10 con resistencia |
| Display 2 | D | GP11 con resistencia |
| Display 2 | E | GP12 con resistencia |
| Display 2 | F | GP13 con resistencia |
| Display 2 | G | GP14 con resistencia |

![alt text](image.png)

---

## 10. Código completo

Guarda este código en Thonny como `main.py`.

```python
import machine
import utime
import socket
import network

TRIG_PIN = 28
ECHO_PIN = 22

trig = machine.Pin(TRIG_PIN, machine.Pin.OUT)
echo = machine.Pin(ECHO_PIN, machine.Pin.IN)

LED_1_PIN = 26
LED_2_PIN = 27

led_1 = machine.Pin(LED_1_PIN, machine.Pin.OUT)
led_2 = machine.Pin(LED_2_PIN, machine.Pin.OUT)

display1_pins = [0, 1, 2, 3, 4, 5, 6]
display2_pins = [8, 9, 10, 11, 12, 13, 14]

display1 = [machine.Pin(pin, machine.Pin.OUT) for pin in display1_pins]
display2 = [machine.Pin(pin, machine.Pin.OUT) for pin in display2_pins]

DISPLAY_ANODO_COMUN = False

ssid = "KAS_2.5G"
password = "ABFB37EDBD"

wifi = network.WLAN(network.STA_IF)
wifi.active(True)
wifi.connect(ssid, password)

print("Conectando a WiFi...")
while not wifi.isconnected():
    utime.sleep(1)

ip = wifi.ifconfig()[0]
print("Conectado. IP:", ip)

ENTRY_THRESHOLD = 40
EXIT_THRESHOLD = 55
REQUIRED_HITS = 3
REQUIRED_RELEASES = 4
RESET_PAUSE = 5

SENSOR_INTERVAL_MS = 500

sensor_blocked = False
hit_count = 0
release_count = 0
ignore_until = 0
last_sensor_read = 0

counter = 0
alert_message = ""
last_distance = None
led_2_until = 0

seg_digits = [
    [1, 1, 1, 1, 1, 1, 0],
    [0, 1, 1, 0, 0, 0, 0],
    [1, 1, 0, 1, 1, 0, 1],
    [1, 1, 1, 1, 0, 0, 1],
    [0, 1, 1, 0, 0, 1, 1],
    [1, 0, 1, 1, 0, 1, 1],
    [1, 0, 1, 1, 1, 1, 1],
    [1, 1, 1, 0, 0, 0, 0],
    [1, 1, 1, 1, 1, 1, 1],
    [1, 1, 1, 1, 0, 1, 1],
    [0, 0, 0, 0, 0, 0, 0]
]

def display_number(display, number):
    segments = seg_digits[number]

    for i in range(7):
        value = segments[i]

        if DISPLAY_ANODO_COMUN:
            value = 0 if value == 1 else 1

        display[i].value(value)


def update_displays(value):
    if value < 0:
        value = 0

    if value > 99:
        value = 99

    tens = value // 10
    units = value % 10

    display_number(display1, tens)
    display_number(display2, units)


def apagar_displays():
    off_value = 1 if DISPLAY_ANODO_COMUN else 0

    for pin in display1:
        pin.value(off_value)

    for pin in display2:
        pin.value(off_value)


def pulse_action_led(duration_ms=300):
    global led_2_until

    led_2.value(1)
    led_2_until = utime.ticks_add(utime.ticks_ms(), duration_ms)


def update_action_led():
    global led_2_until

    if led_2_until != 0:
        if utime.ticks_diff(utime.ticks_ms(), led_2_until) >= 0:
            led_2.value(0)
            led_2_until = 0


def measure_distance():
    trig.value(0)
    utime.sleep_us(5)

    trig.value(1)
    utime.sleep_us(10)
    trig.value(0)

    try:
        pulse_duration = machine.time_pulse_us(echo, 1, 25000)
    except OSError:
        return None

    if pulse_duration < 0:
        return None

    distance = pulse_duration * 0.0343 / 2
    return distance


def check_detection():
    global counter, alert_message, last_distance
    global sensor_blocked, hit_count, release_count, ignore_until
    global last_sensor_read

    now_ms = utime.ticks_ms()

    if utime.ticks_diff(now_ms, last_sensor_read) < SENSOR_INTERVAL_MS:
        return

    last_sensor_read = now_ms

    if utime.time() < ignore_until:
        led_1.value(0)
        return

    distance = measure_distance()
    last_distance = distance

    if distance is None:
        led_1.value(0)
        alert_message = "Sin lectura del sensor."
        print("SIN LECTURA DEL SENSOR")
        return

    print("Distancia:", round(distance, 2), "cm")

    if sensor_blocked:
        if distance >= EXIT_THRESHOLD:
            release_count += 1

            if release_count >= REQUIRED_RELEASES:
                sensor_blocked = False
                hit_count = 0
                release_count = 0
                led_1.value(0)
                alert_message = "Sensor libre."
                print("Sensor liberado.")
        else:
            release_count = 0

        return

    if distance <= ENTRY_THRESHOLD:
        hit_count += 1
        led_1.value(1)

        if hit_count >= REQUIRED_HITS:
            if counter < 99:
                counter += 1
                update_displays(counter)

                pulse_action_led(300)

                alert_message = "Persona detectada."
                sensor_blocked = True
                hit_count = 0
                release_count = 0

                print("Deteccion confirmada. Contador:", counter)
            else:
                alert_message = "Maximo alcanzado."
                sensor_blocked = True
                hit_count = 0
                release_count = 0

    else:
        hit_count = 0
        led_1.value(0)


def get_distance_text():
    if last_distance is None:
        return "Sin lectura"

    return str(round(last_distance, 2)) + " cm"


def get_sensor_state():
    if utime.time() < ignore_until:
        return "Pausado por reset"

    if sensor_blocked:
        return "Bloqueado hasta que se aleje"

    return "Libre"


def limpiar_texto_json(texto):
    texto = texto.replace("\", "")
    texto = texto.replace('"', "'")
    texto = texto.replace("\n", " ")
    texto = texto.replace("\r", " ")
    return texto


def web_page():
    html = """<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Sistema de Vigilancia</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background: #111827;
            color: white;
            text-align: center;
            padding: 30px;
        }

        .card {
            background: #1f2937;
            max-width: 480px;
            margin: auto;
            padding: 25px;
            border-radius: 15px;
        }

        h1 {
            color: #38bdf8;
        }

        .contador {
            font-size: 50px;
            font-weight: bold;
            color: #22c55e;
            margin: 15px;
        }

        .dato {
            background: #374151;
            padding: 10px;
            border-radius: 8px;
            margin: 10px;
        }

        .alerta {
            color: #f87171;
            font-weight: bold;
            min-height: 22px;
        }

        button {
            width: 90%;
            padding: 15px;
            margin: 8px;
            border: none;
            border-radius: 10px;
            font-size: 18px;
            color: white;
            cursor: pointer;
        }

        .entrada { background: #22c55e; }
        .salida { background: #3b82f6; }
        .denegar { background: #ef4444; }
        .reset { background: #f59e0b; }
    </style>
</head>

<body>
    <div class="card">
        <h1>Sistema de Vigilancia</h1>

        <p>Personas en el área:</p>
        <div class="contador" id="contador">0</div>

        <div class="dato">
            Distancia actual: <span id="distancia">Sin lectura</span>
        </div>

        <div class="dato">
            Estado sensor: <span id="estado">Libre</span>
        </div>

        <div class="dato">
            Detecta: """ + str(ENTRY_THRESHOLD) + """ cm |
            Libera: """ + str(EXIT_THRESHOLD) + """ cm
        </div>

        <p class="alerta" id="mensaje"></p>

        <form action="/entrada" method="post">
            <button class="entrada" type="submit">Permitir Entrada Manual</button>
        </form>

        <form action="/salida" method="post">
            <button class="salida" type="submit">Registrar Salida</button>
        </form>

        <form action="/denegar" method="post">
            <button class="denegar" type="submit">Denegar Entrada</button>
        </form>

        <form action="/reset" method="post">
            <button class="reset" type="submit">Reiniciar Contador</button>
        </form>
    </div>

    <script>
        async function actualizarEstado() {
            try {
                const respuesta = await fetch('/status');
                const data = await respuesta.json();

                document.getElementById('contador').innerText = data.counter;
                document.getElementById('distancia').innerText = data.distance;
                document.getElementById('estado').innerText = data.sensor;
                document.getElementById('mensaje').innerText = data.message;
            } catch (error) {
                console.log(error);
            }
        }

        setInterval(actualizarEstado, 10000);
        actualizarEstado();
    </script>
</body>
</html>
"""
    return html


def redirect_home(conn):
    conn.sendall(
        b"HTTP/1.1 303 See Other\r\n"
        b"Location: /\r\n"
        b"Connection: close\r\n\r\n"
    )


def send_home_page(conn):
    response = web_page()

    conn.sendall(b"HTTP/1.1 200 OK\r\n")
    conn.sendall(b"Content-Type: text/html\r\n")
    conn.sendall(b"Connection: close\r\n\r\n")
    conn.sendall(response.encode("utf-8"))


def send_status(conn):
    message = limpiar_texto_json(alert_message)

    json = (
        "{"
        '"counter":' + str(counter) + ","
        '"distance":"' + get_distance_text() + '",'
        '"sensor":"' + get_sensor_state() + '",'
        '"message":"' + message + '"'
        "}"
    )

    conn.sendall(b"HTTP/1.1 200 OK\r\n")
    conn.sendall(b"Content-Type: application/json\r\n")
    conn.sendall(b"Cache-Control: no-cache\r\n")
    conn.sendall(b"Connection: close\r\n\r\n")
    conn.sendall(json.encode("utf-8"))


def server():
    global counter, alert_message
    global sensor_blocked, hit_count, release_count, ignore_until

    s = socket.socket()
    s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    s.bind(("", 80))
    s.listen(1)

    s.settimeout(0.05)

    print("Servidor listo.")
    print("Abre: http://" + ip)

    while True:
        update_action_led()

        conn = None

        try:
            conn, addr = s.accept()
            request = conn.recv(1024).decode()

            primera_linea = request.split("\r\n")[0]

            if "/status" not in primera_linea:
                print("Request:", primera_linea)

            if "GET /favicon.ico" in request:
                conn.sendall(b"HTTP/1.1 204 No Content\r\nConnection: close\r\n\r\n")
                conn.close()
                continue

            if "GET /status" in request:
                send_status(conn)
                conn.close()
                continue

            if "POST /entrada" in request or "GET /entrada" in request:
                if counter < 99:
                    counter += 1
                    update_displays(counter)
                    pulse_action_led(300)

                    alert_message = "Entrada manual registrada."
                    sensor_blocked = True
                    hit_count = 0
                    release_count = 0
                else:
                    alert_message = "Maximo alcanzado."

                redirect_home(conn)
                conn.close()
                continue

            if "POST /salida" in request or "GET /salida" in request:
                if counter > 0:
                    counter -= 1
                    update_displays(counter)
                    pulse_action_led(300)

                    alert_message = "Salida registrada."
                else:
                    alert_message = "No hay personas para registrar salida."

                redirect_home(conn)
                conn.close()
                continue

            if "POST /denegar" in request or "GET /denegar" in request:
                alert_message = "Entrada denegada."

                led_1.value(0)
                pulse_action_led(300)

                sensor_blocked = True
                hit_count = 0
                release_count = 0

                redirect_home(conn)
                conn.close()
                continue

            if "POST /reset" in request or "GET /reset" in request:
                counter = 0
                update_displays(counter)

                sensor_blocked = False
                hit_count = 0
                release_count = 0
                ignore_until = utime.time() + RESET_PAUSE

                led_1.value(0)
                led_2.value(0)

                alert_message = "Contador reiniciado."

                redirect_home(conn)
                conn.close()
                continue

            send_home_page(conn)
            conn.close()

        except OSError:
            pass

        except Exception as e:
            print("Error:", e)
            try:
                if conn:
                    conn.close()
            except:
                pass

        check_detection()


try:
    led_1.value(0)
    led_2.value(0)

    update_displays(counter)

    print("Sistema iniciado.")
    server()

except KeyboardInterrupt:
    print("Programa terminado.")
    led_1.value(0)
    led_2.value(0)
    apagar_displays()
```

---

## 11. Cómo ejecutar

1. Abrir Thonny.
2. Conectar el Raspberry Pi Pico W.
3. Seleccionar MicroPython para Raspberry Pi Pico.
4. Guardar como `main.py`.
5. Ejecutar.
6. Abrir la IP que aparece en consola.

Ejemplo:

```text
http://192.168.1.199
```

---

## 12. Ajustes rápidos

Si no detecta a la persona:

```python
ENTRY_THRESHOLD = 50
EXIT_THRESHOLD = 60
```

Si detecta falso:

```python
ENTRY_THRESHOLD = 35
EXIT_THRESHOLD = 55
```

---

## 13. Problemas comunes

### Página no carga

- Verificar que el Pico esté conectado al WiFi.
- Verificar que la PC o celular estén en la misma red.
- Usar la IP que aparece en Thonny.
- Reiniciar el Pico si el puerto queda ocupado.

### Sensor no lee

- Revisar cable flojo.
- Revisar VCC a VBUS.
- Revisar GND común.
- Revisar TRIG a GP28.
- Revisar ECHO a GP22.

### Displays pueden quemarse

Sí, pueden dañarse si están sin resistencias. Lo recomendado es:

```text
330 Ω por segmento
```
