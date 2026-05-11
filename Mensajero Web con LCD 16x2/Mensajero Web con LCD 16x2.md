# Proyecto: Mensajero Web con LCD 16x2.

## 1. Descripción del proyecto

Control de LCD 16x2 con Raspberry Pi Pico W mediante página web

Este proyecto consiste en controlar una pantalla **LCD 16x2** usando una **Raspberry Pi Pico W**.

La Pico W se conecta a una red WiFi y crea un pequeño servidor web. Desde un celular o una computadora conectada a la misma red, el usuario puede abrir una página web, escribir un texto en un campo y enviarlo para que se muestre directamente en la pantalla LCD.

El sistema funciona de la siguiente manera:

```text
Celular / Computadora
        ↓
Página web generada por la Pico W
        ↓
Texto enviado por WiFi
        ↓
Raspberry Pi Pico W
        ↓
Pantalla LCD 16x2
```

Este proyecto es útil para comprender el uso de entradas web, comunicación WiFi, control de periféricos y salida de información en pantallas LCD usando MicroPython.

---

## 2. Componentes utilizados

| Componente | Descripción |
|---|---|
| Raspberry Pi Pico W | Microcontrolador con conexión WiFi integrada |
| LCD 16x2 | Pantalla de 16 columnas y 2 filas |
| Protoboard | Base para realizar conexiones |
| Cables jumper | Cables para conectar la Pico W con el LCD |
| Cable USB | Para programar y alimentar la Raspberry Pi Pico W |
| Fuente de alimentación | Puede ser el mismo USB conectado a la computadora |
| Resistencia para backlight | Para proteger la luz de fondo del LCD |

---

## 3. Pantalla LCD 16x2 utilizada

La pantalla LCD 16x2 permite mostrar texto en dos líneas:

```text
Línea 1: 16 caracteres
Línea 2: 16 caracteres
```

En este proyecto se usa el LCD en modo de **4 bits**, por lo que no se utilizan todos los pines de datos del display.

Solo se usan los pines:

```text
RS, E, D4, D5, D6 y D7
```

Los pines D0, D1, D2 y D3 del LCD no se conectan.

---

## 4. Conexiones del LCD 16x2 con Raspberry Pi Pico W

| Pin LCD | Nombre | Conexión |
|---|---|---|
| 1 | VSS | GND |
| 2 | VDD | VBUS / 5V |
| 3 | VO | GND |
| 4 | RS | GP12 |
| 5 | RW | GND |
| 6 | E | GP11 |
| 7 | D0 | No se conecta |
| 8 | D1 | No se conecta |
| 9 | D2 | No se conecta |
| 10 | D3 | No se conecta |
| 11 | D4 | GP10 |
| 12 | D5 | GP9 |
| 13 | D6 | GP8 |
| 14 | D7 | GP7 |
| 15 | A / LED+ | VBUS / 5V |
| 16 | K / LED- | GND |

---

## 5. Conexión resumida

```text
LCD VSS  -> GND
LCD VDD  -> VBUS / 5V
LCD VO   -> GND
LCD RS   -> GP12
LCD RW   -> GND
LCD E    -> GP11
LCD D4   -> GP10
LCD D5   -> GP9
LCD D6   -> GP8
LCD D7   -> GP7
LCD A    -> VBUS / 5V
LCD K    -> GND
```

![alt text](image.png)

---

## 6. Nota sobre el pin VO

El pin **VO** controla el contraste de la pantalla.

Lo ideal es usar un potenciómetro de 10k:

```text
Un lado del potenciómetro   -> GND
Centro del potenciómetro    -> VO del LCD
Otro lado del potenciómetro -> 5V
```

Si no se tiene potenciómetro, se puede conectar:

```text
VO -> GND
```

Esto coloca el contraste al máximo y permite ver el texto en la pantalla.

---

## 7. Software utilizado

Para programar la Raspberry Pi Pico W se utilizó:

- **Thonny IDE**
- **MicroPython para Raspberry Pi Pico W**

El código debe ejecutarse desde Thonny y luego puede guardarse en la Pico W como:

```text
main.py
```

Si se guarda como `main.py`, el programa se ejecutará automáticamente cada vez que la Pico W reciba energía.

---

## 8. Funcionamiento del programa

El programa realiza los siguientes pasos:

1. Inicializa la pantalla LCD 16x2.
2. Muestra un mensaje indicando que se está conectando al WiFi.
3. Conecta la Raspberry Pi Pico W a la red WiFi configurada.
4. Obtiene la dirección IP asignada por el router.
5. Muestra la IP en el LCD.
6. Crea un servidor web en el puerto 80.
7. Genera una página web con un campo de texto.
8. Recibe el texto escrito por el usuario.
9. Muestra el texto en la pantalla LCD.

---

## 9. Código completo

Antes de ejecutar el código, se deben cambiar estos valores por los datos reales de la red WiFi:

```python
WIFI_SSID = "TU_WIFI"
WIFI_PASSWORD = "TU_PASSWORD"
```

Código:

```python
from machine import Pin
import time
import network
import socket


# ==========================
# CONFIGURAR WIFI
# ==========================
WIFI_SSID = "TU_WIFI"
WIFI_PASSWORD = "TU_PASSWORD"


# ==========================
# CLASE LCD 1602
# ==========================
class LCD1602:
    def __init__(self, rs, e, d4, d5, d6, d7):
        self.rs = Pin(rs, Pin.OUT)
        self.e = Pin(e, Pin.OUT)

        self.data_pins = [
            Pin(d4, Pin.OUT),
            Pin(d5, Pin.OUT),
            Pin(d6, Pin.OUT),
            Pin(d7, Pin.OUT)
        ]

        self.rs.value(0)
        self.e.value(0)

        time.sleep_ms(100)
        self.init_lcd()

    def pulse_enable(self):
        time.sleep_us(10)
        self.e.value(1)
        time.sleep_us(10)
        self.e.value(0)
        time.sleep_us(200)

    def send_nibble(self, data):
        for i in range(4):
            self.data_pins[i].value((data >> i) & 1)
        self.pulse_enable()

    def send_byte(self, data, mode):
        self.rs.value(mode)
        time.sleep_us(10)
        self.send_nibble(data >> 4)
        self.send_nibble(data & 0x0F)
        time.sleep_us(100)

    def command(self, cmd):
        self.send_byte(cmd, 0)

    def write_char(self, char):
        self.send_byte(ord(char), 1)

    def write(self, text):
        for char in text:
            self.write_char(char)

    def clear(self):
        self.command(0x01)
        time.sleep_ms(5)

    def move_to(self, col, row):
        if row == 0:
            self.command(0x80 + col)
        else:
            self.command(0xC0 + col)

    def init_lcd(self):
        self.rs.value(0)

        self.send_nibble(0x03)
        time.sleep_ms(10)
        self.send_nibble(0x03)
        time.sleep_ms(10)
        self.send_nibble(0x03)
        time.sleep_ms(10)
        self.send_nibble(0x02)
        time.sleep_ms(10)

        self.command(0x28)
        self.command(0x0C)
        self.command(0x06)
        self.command(0x01)
        time.sleep_ms(5)


# ==========================
# FUNCIONES DEL LCD
# ==========================
def mostrar_lcd(texto):
    lcd.clear()

    linea1 = texto[:16]
    linea2 = texto[16:32]

    lcd.move_to(0, 0)
    lcd.write(linea1)

    lcd.move_to(0, 1)
    lcd.write(linea2)


# ==========================
# DECODIFICAR TEXTO URL
# ==========================
def url_decode(texto):
    texto = texto.replace("+", " ")

    partes = texto.split("%")
    resultado = partes[0]

    for parte in partes[1:]:
        if len(parte) >= 2:
            try:
                caracter = chr(int(parte[:2], 16))
                resultado += caracter + parte[2:]
            except:
                resultado += "%" + parte
        else:
            resultado += "%" + parte

    return resultado


# ==========================
# PAGINA WEB
# ==========================
def pagina_web(mensaje=""):
    html = f"""<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>LCD Pico W</title>
    <style>
        body {{
            font-family: Arial, sans-serif;
            background: #f2f2f2;
            text-align: center;
            padding-top: 50px;
        }}

        .card {{
            background: white;
            padding: 25px;
            border-radius: 15px;
            width: 320px;
            margin: auto;
            box-shadow: 0 4px 10px rgba(0,0,0,0.2);
        }}

        input {{
            width: 90%;
            padding: 10px;
            font-size: 16px;
            margin-top: 10px;
        }}

        button {{
            margin-top: 15px;
            padding: 10px 20px;
            font-size: 16px;
            background: #2d89ef;
            color: white;
            border: none;
            border-radius: 8px;
        }}

        p {{
            color: #333;
        }}
    </style>
</head>
<body>
    <div class="card">
        <h2>Enviar texto al LCD</h2>

        <form action="/" method="GET">
            <input type="text" name="texto" maxlength="32" placeholder="Escribe aqui">
            <br>
            <button type="submit">Enviar</button>
        </form>

        <p>Mensaje actual:</p>
        <strong>{mensaje}</strong>
    </div>
</body>
</html>
"""
    return html


# ==========================
# INICIAR LCD
# ==========================
lcd = LCD1602(rs=12, e=11, d4=10, d5=9, d6=8, d7=7)

mostrar_lcd("Conectando WiFi")


# ==========================
# CONECTAR AL WIFI
# ==========================
wlan = network.WLAN(network.STA_IF)
wlan.active(True)
wlan.connect(WIFI_SSID, WIFI_PASSWORD)

print("Conectando al WiFi...")

tiempo = 0

while not wlan.isconnected():
    time.sleep(1)
    tiempo += 1
    print("Esperando conexion...", tiempo)

    if tiempo > 20:
        mostrar_lcd("Error WiFi")
        raise RuntimeError("No se pudo conectar al WiFi")

ip = wlan.ifconfig()[0]

print("Conectado")
print("IP:", ip)

mostrar_lcd("IP:")
lcd.move_to(0, 1)
lcd.write(ip[:16])


# ==========================
# SERVIDOR WEB
# ==========================
addr = socket.getaddrinfo("0.0.0.0", 80)[0][-1]

s = socket.socket()
s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
s.bind(addr)
s.listen(1)

print("Servidor listo")
print("Abre en tu navegador:")
print("http://" + ip)

mensaje_actual = ""

while True:
    conn, addr = s.accept()
    print("Cliente conectado desde:", addr)

    request = conn.recv(1024).decode()
    print(request)

    if "GET /?texto=" in request:
        inicio = request.find("GET /?texto=") + len("GET /?texto=")
        fin = request.find(" ", inicio)

        texto = request[inicio:fin]
        texto = url_decode(texto)

        mensaje_actual = texto
        mostrar_lcd(texto)

        print("Texto recibido:", texto)

    response = pagina_web(mensaje_actual)

    conn.send("HTTP/1.1 200 OK\r\n")
    conn.send("Content-Type: text/html\r\n")
    conn.send("Connection: close\r\n\r\n")
    conn.sendall(response)
    conn.close()
```

---

## 10. Cómo usar el proyecto

1. Conectar correctamente la pantalla LCD a la Raspberry Pi Pico W.
2. Abrir Thonny.
3. Seleccionar el intérprete:

```text
MicroPython (Raspberry Pi Pico)
```

4. Copiar el código completo.
5. Cambiar el nombre y contraseña del WiFi.
6. Ejecutar el programa.
7. Revisar en la consola de Thonny la IP asignada.

Ejemplo:

```text
IP: 192.168.1.35
```

8. Abrir esa IP desde un navegador en una computadora o celular conectado a la misma red WiFi:

```text
http://192.168.1.35
```

9. Escribir un texto en el campo de la página.
10. Presionar el botón **Enviar**.
11. El texto aparecerá en la pantalla LCD.

---

## 11. Limitación de caracteres

La pantalla LCD solo puede mostrar 32 caracteres en total:

```text
16 caracteres en la primera línea
16 caracteres en la segunda línea
```

Por eso el formulario de la página web limita el texto a 32 caracteres.

---

## 12. Problemas comunes

### La pantalla prende pero no muestra texto

Revisar el pin VO:

```text
VO -> GND
```

También revisar que el contraste esté bien configurado.

---

### Se ven cuadros negros pero no letras

Revisar los pines de control y datos:

```text
RS -> GP12
E  -> GP11
D4 -> GP10
D5 -> GP9
D6 -> GP8
D7 -> GP7
RW -> GND
```

---

### No se conecta al WiFi

Revisar:

- Nombre de la red WiFi.
- Contraseña.
- Que la red sea compatible con 2.4 GHz.
- Que sea una Raspberry Pi Pico W y no una Pico normal.

---

### No abre la página web

Revisar:

- Que el celular o computadora estén en la misma red WiFi.
- Que se esté escribiendo correctamente la IP.
- Que el programa siga ejecutándose en la Pico W.

---

## 13. Conclusión

Este proyecto demuestra cómo utilizar una Raspberry Pi Pico W para crear un sistema interactivo que recibe información desde una página web y la muestra en una pantalla LCD 16x2.

Se integran conceptos de electrónica básica, programación en MicroPython, conexión WiFi y manejo de servidores web embebidos.
