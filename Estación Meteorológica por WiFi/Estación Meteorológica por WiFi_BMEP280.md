# Estación Meteorológica por WiFi con GY-BME/P280

Este proyecto permite leer un sensor **GY-BME/P280** conectado al **Raspberry Pi Pico W** mediante I2C y mostrar los datos en una página web local.

El módulo **GY-BME/P280** puede venir con dos sensores diferentes:

| Chip real | Temperatura | Presión | Humedad |
|---|---:|---:|---:|
| BMP280 | Sí | Sí | No |
| BME280 | Sí | Sí | Sí |

El código incluido detecta el sensor por I2C en la dirección `0x76` y muestra **temperatura** y **presión**.

---

## 1. Componentes necesarios

| Cantidad | Componente |
|---:|---|
| 1 | Raspberry Pi Pico W |
| 1 | Sensor GY-BME/P280 |
| 1 | Protoboard |
| 4 | Cables Dupont |

---

## 2. Conexión del GY-BME/P280

Para este proyecto se usa **I2C0**:

| GY-BME/P280 | Raspberry Pi Pico W | Función |
|---|---|---|
| VCC / VIN | 3V3 | Alimentación |
| GND | GND | Tierra |
| SDA | GP0 | Datos I2C |
| SCL | GP1 | Reloj I2C |

Conexión resumida:

```text
GY-BME/P280 VCC / VIN -> 3V3
GY-BME/P280 GND       -> GND
GY-BME/P280 SDA       -> GP0
GY-BME/P280 SCL       -> GP1
```

![alt text](image.png)

En el código:

```python
i2c = I2C(0, sda=Pin(0), scl=Pin(1), freq=100000)
```

---

## 3. Escáner I2C

Antes de ejecutar el proyecto completo, prueba si el Pico detecta el sensor.

```python
from machine import Pin, I2C
import time

i2c = I2C(0, sda=Pin(0), scl=Pin(1), freq=100000)

while True:
    dispositivos = i2c.scan()
    print(dispositivos)

    for d in dispositivos:
        print("Detectado:", hex(d))

    time.sleep(1)
```

Resultado obtenido:

```text
[118]
Detectado: 0x76
```

---

## 4. Significado de la dirección I2C

| Decimal | Hexadecimal |
|---:|---|
| 118 | 0x76 |
| 119 | 0x77 |

Si sale `[]`, revisa cableado, alimentación, SDA/SCL o baja la frecuencia a `100000`.

---

## 5. Código completo

Guarda este código en Thonny como `main.py`.

```python
try:
    import usocket as socket
except:
    import socket

import network
from machine import Pin, I2C
import time

ssid = 'NOMBRE-DEL-WIFI'
password = 'CONTRASEÑA-DEL-WIFI'

i2c = I2C(0, sda=Pin(0), scl=Pin(1), freq=100000)
ADDRESS = 0x76

print("Buscando I2C...")
devices = i2c.scan()
print(devices)

if ADDRESS not in devices:
    raise RuntimeError("No se detecto el sensor en 0x76.")

class BMP280:
    def __init__(self, i2c, address=0x76):
        self.i2c = i2c
        self.address = address

        chip_id = self.read8(0xD0)
        print("CHIP ID:", hex(chip_id))

        if chip_id == 0x58:
            self.tipo = "BMP280"
            print("Detectado: BMP280")
        elif chip_id == 0x60:
            self.tipo = "BME280"
            print("Detectado: BME280")
        else:
            self.tipo = "Desconocido"
            print("Chip desconocido, intentando como BMP280")

        self.dig_T1 = self.read16_LE(0x88)
        self.dig_T2 = self.readS16_LE(0x8A)
        self.dig_T3 = self.readS16_LE(0x8C)

        self.dig_P1 = self.read16_LE(0x8E)
        self.dig_P2 = self.readS16_LE(0x90)
        self.dig_P3 = self.readS16_LE(0x92)
        self.dig_P4 = self.readS16_LE(0x94)
        self.dig_P5 = self.readS16_LE(0x96)
        self.dig_P6 = self.readS16_LE(0x98)
        self.dig_P7 = self.readS16_LE(0x9A)
        self.dig_P8 = self.readS16_LE(0x9C)
        self.dig_P9 = self.readS16_LE(0x9E)

        self.write8(0xF4, 0x27)
        self.write8(0xF5, 0xA0)

        self.t_fine = 0

    def read8(self, reg):
        return self.i2c.readfrom_mem(self.address, reg, 1)[0]

    def write8(self, reg, value):
        self.i2c.writeto_mem(self.address, reg, bytes([value]))

    def read16_LE(self, reg):
        data = self.i2c.readfrom_mem(self.address, reg, 2)
        return data[0] | (data[1] << 8)

    def readS16_LE(self, reg):
        val = self.read16_LE(reg)
        if val > 32767:
            val -= 65536
        return val

    def read_raw(self):
        data = self.i2c.readfrom_mem(self.address, 0xF7, 6)

        adc_p = (data[0] << 12) | (data[1] << 4) | (data[2] >> 4)
        adc_t = (data[3] << 12) | (data[4] << 4) | (data[5] >> 4)

        return adc_t, adc_p

    def temperature(self):
        adc_t, adc_p = self.read_raw()

        var1 = (((adc_t >> 3) - (self.dig_T1 << 1)) * self.dig_T2) >> 11
        var2 = (((((adc_t >> 4) - self.dig_T1) * ((adc_t >> 4) - self.dig_T1)) >> 12) * self.dig_T3) >> 14

        self.t_fine = var1 + var2

        temp = (self.t_fine * 5 + 128) >> 8
        return temp / 100

    def pressure(self):
        self.temperature()
        adc_t, adc_p = self.read_raw()

        var1 = self.t_fine - 128000
        var2 = var1 * var1 * self.dig_P6
        var2 = var2 + ((var1 * self.dig_P5) << 17)
        var2 = var2 + (self.dig_P4 << 35)
        var1 = ((var1 * var1 * self.dig_P3) >> 8) + ((var1 * self.dig_P2) << 12)
        var1 = (((1 << 47) + var1) * self.dig_P1) >> 33

        if var1 == 0:
            return 0

        p = 1048576 - adc_p
        p = (((p << 31) - var2) * 3125) // var1
        var1 = (self.dig_P9 * (p >> 13) * (p >> 13)) >> 25
        var2 = (self.dig_P8 * p) >> 19

        p = ((p + var1 + var2) >> 8) + (self.dig_P7 << 4)

        return (p / 256) / 100

sensor = BMP280(i2c, ADDRESS)

station = network.WLAN(network.STA_IF)
station.active(True)
station.connect(ssid, password)

print("Conectando WiFi...")

intentos = 0

while not station.isconnected():
    print("Esperando conexion...")
    time.sleep(1)
    intentos += 1

    if intentos > 20:
        raise RuntimeError("No se pudo conectar al WiFi.")

ip = station.ifconfig()[0]

print("Conexion correcta")
print("IP:", ip)

def leer_sensor():
    try:
        temp = sensor.temperature()
        pres = sensor.pressure()

        return "{:.2f} C".format(temp), "{:.2f} hPa".format(pres)

    except Exception as e:
        print("Error leyendo sensor:", e)
        return "Error", "Error"

def pagina_web(temp, pres):
    html = """<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta http-equiv="refresh" content="5">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>GY-BME/P280 Pico W</title>

    <style>
        body {
            font-family: Arial;
            background: #111827;
            color: white;
            text-align: center;
            padding: 30px;
        }

        .card {
            background: #1f2937;
            max-width: 450px;
            margin: auto;
            padding: 25px;
            border-radius: 15px;
        }

        h1 {
            color: #38bdf8;
        }

        .dato {
            background: #374151;
            margin: 15px;
            padding: 15px;
            border-radius: 10px;
            font-size: 1.5rem;
        }

        .valor {
            color: #22c55e;
            font-size: 2rem;
            font-weight: bold;
        }
    </style>
</head>

<body>
    <div class="card">
        <h1>GY-BME/P280 Pico W</h1>

        <div class="dato">
            Sensor
            <div class="valor">""" + sensor.tipo + """</div>
        </div>

        <div class="dato">
            Temperatura
            <div class="valor">""" + str(temp) + """</div>
        </div>

        <div class="dato">
            Presion
            <div class="valor">""" + str(pres) + """</div>
        </div>

        <p>Si el sensor es BMP280, no mide humedad.</p>
    </div>
</body>
</html>"""

    return html

s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
s.bind(('', 80))
s.listen(5)

print("Servidor listo")
print("Abre: http://" + ip)

while True:
    conn, addr = s.accept()
    request = conn.recv(1024)

    print("Cliente:", addr)

    temp, pres = leer_sensor()
    html = pagina_web(temp, pres)

    conn.sendall("HTTP/1.1 200 OK\r\n".encode())
    conn.sendall("Content-Type: text/html\r\n".encode())
    conn.sendall("Connection: close\r\n\r\n".encode())
    conn.sendall(html.encode())

    conn.close()
```

---

## 6. Cómo ejecutar

1. Abrir Thonny.
2. Conectar el Raspberry Pi Pico W.
3. Guardar el código como `main.py`.
4. Ejecutar.
5. Esperar la IP en consola.
6. Abrir esa IP en el navegador.

Ejemplo:

```text
http://192.168.1.101
```

---

## 7. Qué revisar en consola

Al ejecutar debe aparecer algo parecido a:

```text
Buscando I2C...
[118]
CHIP ID: 0x58
Detectado: BMP280
```

o:

```text
CHIP ID: 0x60
Detectado: BME280
```

| CHIP ID | Sensor |
|---|---|
| 0x58 | BMP280 |
| 0x60 | BME280 |

---

## 8. Problemas comunes

### Sale `[]` en el escáner I2C

Revisar:

```text
VCC / VIN -> 3V3
GND       -> GND
SDA       -> GP0
SCL       -> GP1
```

### Sale `0x77`

Cambiar:

```python
ADDRESS = 0x76
```

por:

```python
ADDRESS = 0x77
```

### No aparece humedad

Si el chip ID es `0x58`, el sensor es BMP280.  
El BMP280 no tiene medición de humedad.