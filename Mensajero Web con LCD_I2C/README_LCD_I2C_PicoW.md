# Proyecto: Control de LCD 16x2 I2C con Raspberry Pi Pico W mediante página web

## 1. Descripción del proyecto

Este proyecto permite controlar una pantalla **LCD 16x2 con módulo I2C** usando una **Raspberry Pi Pico W**.

La Raspberry Pi Pico W se conecta a una red WiFi y crea un pequeño servidor web. Desde un celular o una computadora conectada a la misma red, el usuario puede abrir una página web, escribir un mensaje en un campo de texto y enviarlo para que aparezca directamente en la pantalla LCD.

El sistema funciona así:

```text
Celular / Computadora
        ↓
Página web creada por la Pico W
        ↓
Texto enviado por WiFi
        ↓
Raspberry Pi Pico W
        ↓
Pantalla LCD 16x2 con I2C
```

Este proyecto integra electrónica básica, programación en MicroPython, conexión WiFi, servidor web y visualización de texto en una pantalla LCD.

---

## 2. Componentes utilizados

| Componente | Descripción |
|---|---|
| Raspberry Pi Pico W | Microcontrolador con conexión WiFi integrada |
| LCD 16x2 con módulo I2C | Pantalla de 16 columnas y 2 filas con adaptador I2C |
| Cables jumper | Para conectar la pantalla con la Pico W |
| Cable USB | Para programar y alimentar la Raspberry Pi Pico W |
---

## 3. ¿Qué es un LCD 16x2 con I2C?

Un **LCD 16x2** es una pantalla que puede mostrar texto en 2 líneas de 16 caracteres cada una:

```text
Línea 1: 16 caracteres
Línea 2: 16 caracteres
```

La versión con **módulo I2C** tiene una placa adicional soldada en la parte trasera. Esa placa permite controlar la pantalla usando solo 4 cables:

```text
VCC
GND
SDA
SCL
```

Esto hace que el circuito sea más simple que una pantalla LCD normal sin I2C, ya que no es necesario conectar muchos pines como RS, E, D4, D5, D6 y D7.

---

## 4. Diferencia entre LCD normal y LCD con I2C

### LCD 16x2 normal

El LCD normal usa muchos cables:

```text
VSS, VDD, VO, RS, RW, E, D4, D5, D6, D7, A, K
```

### LCD 16x2 con I2C

El LCD con I2C usa solo 4 cables:

```text
VCC, GND, SDA, SCL
```

Por eso, la versión con I2C es más fácil de conectar y ocupa menos pines de la Raspberry Pi Pico W.

---

## 5. Conexiones del LCD I2C con Raspberry Pi Pico W

| Pin LCD I2C | Raspberry Pi Pico W |
|---|---|
| GND | GND |
| VCC | VBUS / 5V |
| SDA | GP0 |
| SCL | GP1 |

Conexión resumida:

```text
LCD I2C GND -> GND
LCD I2C VCC -> VBUS / 5V
LCD I2C SDA -> GP0
LCD I2C SCL -> GP1
```
![alt text](image.png)

---

## 6. ¿Se necesita resistencia?

Para este módulo I2C normalmente **no se necesita resistencia externa**.

El módulo I2C ya incluye los componentes necesarios para controlar la pantalla. También suele incluir resistencias pull-up para la comunicación I2C.

Por eso se puede conectar directamente:

```text
VCC -> VBUS / 5V
GND -> GND
SDA -> GP0
SCL -> GP1
```

---

## 7. Contraste de la pantalla

El módulo I2C normalmente trae un pequeño potenciómetro azul en la parte trasera.

Ese tornillito controla el contraste de la pantalla.

Si la pantalla prende, pero no se ven letras, se debe girar lentamente el potenciómetro azul con un destornillador pequeño hasta que aparezca el texto.

---

## 8. Software utilizado

Para este proyecto se utilizó:

- **Thonny IDE**
- **MicroPython para Raspberry Pi Pico W**

El archivo puede ejecutarse directamente desde Thonny. Cuando el proyecto ya funcione correctamente, se puede guardar dentro de la Pico W con el nombre:

```text
main.py
```

Si se guarda como `main.py`, el programa se ejecutará automáticamente cada vez que la Raspberry Pi Pico W reciba energía.

---

## 9. Funcionamiento del programa

El código realiza los siguientes pasos:

1. Configura los datos de la red WiFi.
2. Inicializa la comunicación I2C usando los pines GP0 y GP1.
3. Escanea los dispositivos I2C conectados.
4. Detecta automáticamente la dirección del LCD.
5. Inicializa la pantalla LCD.
6. Muestra mensajes de estado en la pantalla.
7. Conecta la Raspberry Pi Pico W al WiFi.
8. Obtiene la dirección IP asignada.
9. Muestra la IP en el LCD.
10. Crea un servidor web en el puerto 80.
11. Muestra una página web con un campo de texto.
12. Recibe el mensaje enviado desde la página.
13. Muestra el mensaje en la pantalla LCD.

---

## 10. Código completo

Antes de ejecutar el código, cambia estos valores por los datos reales de tu red WiFi:

```python
WIFI_SSID = "TU_WIFI"
WIFI_PASSWORD = "TU_PASSWORD"
```

Código:

```python
from machine import Pin, I2C
import time
import network
import socket


# ==========================
# CONFIGURAR WIFI
# ==========================
WIFI_SSID = "TU_WIFI"
WIFI_PASSWORD = "TU_PASSWORD"


# ==========================
# CONFIGURAR LCD I2C
# ==========================
i2c = I2C(0, sda=Pin(0), scl=Pin(1), freq=400000)

devices = i2c.scan()

if not devices:
    print("No se detecto LCD I2C. Revisa los cables.")
    while True:
        pass

LCD_ADDR = devices[0]

LCD_WIDTH = 16
LCD_BACKLIGHT = 0x08
ENABLE = 0x04

LCD_CHR = 1
LCD_CMD = 0

LCD_LINE_1 = 0x80
LCD_LINE_2 = 0xC0


def lcd_strobe(data):
    i2c.writeto(LCD_ADDR, bytearray([data | ENABLE]))
    time.sleep_us(500)
    i2c.writeto(LCD_ADDR, bytearray([data & ~ENABLE]))
    time.sleep_us(100)


def lcd_write_four_bits(data):
    i2c.writeto(LCD_ADDR, bytearray([data | LCD_BACKLIGHT]))
    lcd_strobe(data | LCD_BACKLIGHT)


def lcd_write(value, mode=0):
    high = mode | (value & 0xF0) | LCD_BACKLIGHT
    low = mode | ((value << 4) & 0xF0) | LCD_BACKLIGHT

    lcd_write_four_bits(high)
    lcd_write_four_bits(low)


def lcd_init():
    time.sleep_ms(50)
    lcd_write(0x33, LCD_CMD)
    lcd_write(0x32, LCD_CMD)
    lcd_write(0x28, LCD_CMD)
    lcd_write(0x0C, LCD_CMD)
    lcd_write(0x06, LCD_CMD)
    lcd_clear()


def lcd_clear():
    lcd_write(0x01, LCD_CMD)
    time.sleep_ms(2)


def lcd_string(text, line):
    text = str(text)

    if len(text) < LCD_WIDTH:
        text = text + (" " * (LCD_WIDTH - len(text)))

    lcd_write(line, LCD_CMD)

    for char in text[:LCD_WIDTH]:
        lcd_write(ord(char), LCD_CHR) 

def mostrar_lcd(texto):
    lcd_clear()

    linea1 = texto[:16]
    linea2 = texto[16:32]

    lcd_string(linea1, LCD_LINE_1)
    lcd_string(linea2, LCD_LINE_2)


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


def pagina_web(mensaje=""):
    html = f"""<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>LCD I2C Pico W</title>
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
    </style>
</head>
<body>
    <div class="card">
        <h2>Enviar texto al LCD I2C</h2>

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
lcd_init()
mostrar_lcd("LCD I2C listo")
time.sleep(1)
mostrar_lcd("Conectando WiFi")


# ==========================
# CONECTAR WIFI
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
lcd_string(ip[:16], LCD_LINE_2)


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

## 11. Cómo usar el proyecto

1. Conectar el LCD I2C a la Raspberry Pi Pico W.
2. Abrir Thonny.
3. Seleccionar el intérprete:

```text
MicroPython (Raspberry Pi Pico)
```

4. Copiar el código completo.
5. Cambiar el nombre y la contraseña del WiFi.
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

## 12. Limitación de caracteres

La pantalla LCD 16x2 puede mostrar 32 caracteres en total:

```text
16 caracteres en la primera línea
16 caracteres en la segunda línea
```

Por eso el formulario limita el mensaje a 32 caracteres:

```html
maxlength="32"
```

---

## 13. Problemas comunes

### El LCD no enciende

Revisar:

```text
VCC -> VBUS / 5V
GND -> GND
```

### El LCD prende pero no muestra letras

Girar el potenciómetro azul del módulo I2C hasta que aparezcan las letras.

### El programa dice que no detecta LCD I2C

Revisar:

```text
SDA -> GP0
SCL -> GP1
VCC -> VBUS / 5V
GND -> GND
```

También revisar que no estén invertidos SDA y SCL.

### Error: `str object has no attribute ljust`

Este código ya evita ese error porque no usa `ljust()`. En su lugar, rellena el texto manualmente con espacios:

```python
if len(text) < LCD_WIDTH:
    text = text + (" " * (LCD_WIDTH - len(text)))
```

### No se conecta al WiFi

Revisar:

- Nombre de la red WiFi.
- Contraseña de la red.
- Que la red sea 2.4 GHz.
- Que la placa sea Raspberry Pi Pico W.

### La página web no abre

Revisar:

- Que la Pico W siga conectada.
- Que el celular o computadora estén en la misma red WiFi.
- Que se esté escribiendo correctamente la IP.
- Que el programa siga ejecutándose en Thonny o guardado como `main.py`.

---

## 14. Conclusión

Este proyecto demuestra cómo controlar una pantalla LCD 16x2 con módulo I2C usando una Raspberry Pi Pico W. La principal ventaja del módulo I2C es que reduce la cantidad de cables necesarios, permitiendo controlar la pantalla solo con VCC, GND, SDA y SCL.

Además, el proyecto permite enviar texto desde una página web local hacia la pantalla LCD, integrando conceptos de programación, electrónica, redes WiFi y servidores web embebidos.
