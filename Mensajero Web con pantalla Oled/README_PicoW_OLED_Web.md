# Raspberry Pi Pico W + Pantalla OLED I2C + Página Web

Este proyecto permite controlar una pantalla **OLED I2C** desde una página web creada directamente en un **Raspberry Pi Pico W** usando **MicroPython**.

El usuario escribe un texto en una página web y ese texto se muestra en la pantalla OLED.

---

## 1. Componentes necesarios

- Raspberry Pi Pico W
- Pantalla OLED I2C, normalmente dirección `0x3C`
- Cables Dupont
- Cable USB para conectar el Pico W a la computadora
- Thonny instalado en la computadora
- MicroPython instalado en el Pico W

---

## 2. Conexión de la pantalla OLED al Raspberry Pi Pico W

| Pantalla OLED | Raspberry Pi Pico W |
|---|---|
| GND | GND |
| VCC | 3V3 o VBUS |
| SDA | GP0 |
| SCL | GP1 |

Conexión usada en el código:

```text
OLED GND  -> GND
OLED VCC  -> 3V3 o VBUS
OLED SDA  -> GP0
OLED SCL  -> GP1
```
![alt text](image.png)

---

## 3. Verificar si la pantalla OLED es detectada

Antes de usar el programa completo, se puede probar si la pantalla aparece en el bus I2C.

Código de prueba:

```python
from machine import Pin, I2C

i2c = I2C(0, sda=Pin(0), scl=Pin(1), freq=400000)

print("Buscando dispositivos I2C...")
dispositivos = i2c.scan()

print(dispositivos)

if dispositivos:
    print("Dispositivo detectado en:", hex(dispositivos[0]))
else:
    print("No se detectó ningún dispositivo I2C")
```

Si la pantalla es OLED, normalmente debe aparecer:

```text
[60]
Dispositivo detectado en: 0x3c
```

---

## 4. Instalar librería SSD1306

En Thonny:

1. Ir a **Tools / Herramientas**
2. Entrar en **Manage packages**
3. Buscar:

```text
micropython-ssd1306
```

4. Instalar la librería en el Raspberry Pi Pico W.

Si no se instala, el código dará un error parecido a:

```text
ImportError: no module named 'ssd1306'
```

---

## 5. Código completo

Crear un archivo llamado:

```text
main.py
```

Luego pegar el siguiente código.

> Cambiar `NOMBRE_DE_TU_WIFI` y `CONTRASEÑA_DE_TU_WIFI` por los datos reales de tu red WiFi.

```python
from machine import Pin, I2C
import network
import socket
import time
import ssd1306

# =========================
# CONFIGURACIÓN WIFI
# =========================

SSID = "NOMBRE_DE_TU_WIFI"
PASSWORD = "CONTRASEÑA_DE_TU_WIFI"

# =========================
# CONFIGURACIÓN OLED
# =========================

# GP0 = SDA
# GP1 = SCL
i2c = I2C(0, sda=Pin(0), scl=Pin(1), freq=400000)

oled = ssd1306.SSD1306_I2C(128, 64, i2c, addr=0x3c)


def limpiar_oled():
    oled.fill(0)
    oled.show()


def escribir_oled(linea1="", linea2="", linea3="", linea4="", linea5="", linea6=""):
    oled.fill(0)
    oled.text(linea1[:16], 0, 0)
    oled.text(linea2[:16], 0, 10)
    oled.text(linea3[:16], 0, 20)
    oled.text(linea4[:16], 0, 30)
    oled.text(linea5[:16], 0, 40)
    oled.text(linea6[:16], 0, 50)
    oled.show()


def mostrar_texto_largo(texto):
    oled.fill(0)

    oled.text(texto[0:16], 0, 0)
    oled.text(texto[16:32], 0, 10)
    oled.text(texto[32:48], 0, 20)
    oled.text(texto[48:64], 0, 30)
    oled.text(texto[64:80], 0, 40)
    oled.text(texto[80:96], 0, 50)

    oled.show()


# =========================
# CONECTAR WIFI
# =========================

def conectar_wifi():
    wlan = network.WLAN(network.STA_IF)
    wlan.active(True)
    wlan.connect(SSID, PASSWORD)

    escribir_oled("Conectando", "a WiFi...")

    print("Conectando a WiFi...")

    tiempo = 0

    while not wlan.isconnected():
        time.sleep(1)
        tiempo += 1
        print("Esperando conexion...", tiempo)

        escribir_oled(
            "Conectando WiFi",
            "Espera...",
            "Tiempo: " + str(tiempo)
        )

        if tiempo > 20:
            escribir_oled("Error WiFi", "Revisa datos")
            print("No se pudo conectar al WiFi")
            return None

    ip = wlan.ifconfig()[0]

    print("Conectado")
    print("IP:", ip)

    escribir_oled(
        "WiFi conectado",
        "IP:",
        ip
    )

    return ip


# =========================
# PÁGINA WEB
# =========================

def pagina_web(mensaje_actual):
    html = """<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Pico W OLED</title>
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
            padding: 25px;
            border-radius: 15px;
            max-width: 450px;
            margin: auto;
            box-shadow: 0 0 15px rgba(0,0,0,0.4);
        }

        input {
            width: 90%;
            padding: 12px;
            font-size: 18px;
            border-radius: 8px;
            border: none;
            margin-bottom: 15px;
        }

        button {
            background: #22c55e;
            color: white;
            padding: 12px 25px;
            border: none;
            border-radius: 8px;
            font-size: 18px;
            cursor: pointer;
        }

        button:hover {
            background: #16a34a;
        }

        .mensaje {
            margin-top: 20px;
            background: #374151;
            padding: 12px;
            border-radius: 8px;
        }
    </style>
</head>

<body>
    <div class="card">
        <h1>Raspberry Pi Pico W</h1>
        <h2>Pantalla OLED</h2>

        <form action="/" method="GET">
            <input type="text" name="texto" placeholder="Escribe texto para la pantalla" maxlength="96">
            <br>
            <button type="submit">Enviar a OLED</button>
        </form>

        <div class="mensaje">
            <strong>Mensaje actual:</strong>
            <p>""" + mensaje_actual + """</p>
        </div>
    </div>
</body>
</html>"""

    return html


# =========================
# DECODIFICAR TEXTO DE URL
# =========================

def decodificar_url(texto):
    texto = texto.replace("+", " ")
    texto = texto.replace("%20", " ")
    texto = texto.replace("%21", "!")
    texto = texto.replace("%22", '"')
    texto = texto.replace("%23", "#")
    texto = texto.replace("%24", "$")
    texto = texto.replace("%25", "%")
    texto = texto.replace("%26", "&")
    texto = texto.replace("%27", "'")
    texto = texto.replace("%28", "(")
    texto = texto.replace("%29", ")")
    texto = texto.replace("%2C", ",")
    texto = texto.replace("%2F", "/")
    texto = texto.replace("%3A", ":")
    texto = texto.replace("%3F", "?")
    texto = texto.replace("%C3%A1", "a")
    texto = texto.replace("%C3%A9", "e")
    texto = texto.replace("%C3%AD", "i")
    texto = texto.replace("%C3%B3", "o")
    texto = texto.replace("%C3%BA", "u")
    texto = texto.replace("%C3%81", "A")
    texto = texto.replace("%C3%89", "E")
    texto = texto.replace("%C3%8D", "I")
    texto = texto.replace("%C3%93", "O")
    texto = texto.replace("%C3%9A", "U")
    texto = texto.replace("%C3%B1", "n")
    texto = texto.replace("%C3%91", "N")
    return texto


def obtener_texto_request(request):
    try:
        request = request.decode("utf-8")

        if "GET /?texto=" in request:
            inicio = request.find("GET /?texto=") + len("GET /?texto=")
            final = request.find(" ", inicio)

            texto = request[inicio:final]
            texto = decodificar_url(texto)

            return texto

    except:
        pass

    return None


# =========================
# PROGRAMA PRINCIPAL
# =========================

mensaje_actual = "Pantalla lista"

escribir_oled("Iniciando...", "OLED OK")

ip = conectar_wifi()

if ip is not None:
    mostrar_texto_largo("IP: " + ip)

    # Crear servidor web
    addr = socket.getaddrinfo("0.0.0.0", 80)[0][-1]

    s = socket.socket()
    s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    s.bind(addr)
    s.listen(1)

    print("Servidor web listo")
    print("Abre en navegador: http://" + ip)

    escribir_oled(
        "Servidor listo",
        "Abre:",
        ip
    )

    while True:
        try:
            conn, addr = s.accept()
            print("Cliente conectado desde:", addr)

            request = conn.recv(1024)

            texto_recibido = obtener_texto_request(request)

            if texto_recibido is not None and texto_recibido != "":
                mensaje_actual = texto_recibido
                print("Texto recibido:", mensaje_actual)
                mostrar_texto_largo(mensaje_actual)

            respuesta = pagina_web(mensaje_actual)

            conn.send("HTTP/1.1 200 OK\r\n")
            conn.send("Content-Type: text/html\r\n")
            conn.send("Connection: close\r\n\r\n")
            conn.sendall(respuesta)
            conn.close()

        except Exception as e:
            print("Error:", e)
            try:
                conn.close()
            except:
                pass
```

---

## 6. Cómo ejecutar el proyecto

1. Abrir Thonny.
2. Conectar el Raspberry Pi Pico W por USB.
3. Seleccionar el intérprete:

```text
MicroPython (Raspberry Pi Pico)
```

4. Guardar el archivo como:

```text
main.py
```

5. Ejecutar el código.
6. Revisar en la consola de Thonny la IP asignada al Pico W.

Ejemplo:

```text
IP: 192.168.1.35
```

7. Abrir esa IP desde el navegador de una computadora o celular conectado al mismo WiFi:

```text
http://192.168.1.35
```

8. Escribir un mensaje en la página web.
9. Presionar el botón **Enviar a OLED**.
10. El mensaje aparecerá en la pantalla OLED.

---

## 7. Funcionamiento general

El programa realiza los siguientes pasos:

1. Inicializa la pantalla OLED por I2C.
2. Se conecta a la red WiFi configurada.
3. Muestra la IP del Pico W en la pantalla OLED.
4. Crea un servidor web en el puerto 80.
5. Muestra una página web con un formulario.
6. Recibe el texto enviado desde el navegador.
7. Muestra ese texto en la pantalla OLED.

---

## 8. Errores comunes

### Error: no aparece la pantalla OLED

Revisar las conexiones:

```text
SDA -> GP0
SCL -> GP1
VCC -> 3V3 o VBUS
GND -> GND
```

También verificar con `i2c.scan()` que aparezca la dirección:

```text
0x3c
```

---

### Error: `ImportError: no module named 'ssd1306'`

Significa que falta instalar la librería de la pantalla OLED.

Solución:

```text
Tools > Manage packages > micropython-ssd1306
```

---

### Error: no conecta al WiFi

Revisar:

- Nombre de WiFi correcto.
- Contraseña correcta.
- Que sea Raspberry Pi Pico W, no Pico normal.
- Que el router permita conexión de dispositivos nuevos.

---

### Error: no abre la página web

Revisar:

- Que la computadora o celular estén en el mismo WiFi que el Pico W.
- Que se esté escribiendo la IP correcta en el navegador.
- Que el código siga ejecutándose en Thonny.
- Que no se haya desconectado el Pico W.

---

## 9. Nota importante

Este proyecto usa una pantalla **OLED I2C**, no un LCD 16x2.

La dirección detectada fue:

```text
0x3c
```

Esa dirección es común en pantallas OLED pequeñas con controlador SSD1306.

Los LCD 16x2 con módulo I2C normalmente aparecen como:

```text
0x27
```

o:

```text
0x3F
```

---

## 10. Resultado esperado

Al ejecutar el código:

1. La OLED muestra que se está conectando al WiFi.
2. Luego muestra la IP del Pico W.
3. Desde el navegador se abre la página web.
4. Al enviar un texto, se actualiza el contenido de la pantalla OLED.

Ejemplo de texto enviado:

```text
Hola desde la web
```

Resultado en la OLED:

```text
Hola desde la
web
```
