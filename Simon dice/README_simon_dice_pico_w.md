# Proyecto Raspberry Pi Pico W: Juego Simón Dice

## Descripción general

Este proyecto implementa el juego **Simón Dice** utilizando una **Raspberry Pi Pico W**, cuatro LEDs de colores, cuatro botones pulsadores y un zumbador. El sistema genera una secuencia aleatoria de luces y sonidos que el jugador debe repetir presionando los botones en el mismo orden. A medida que el jugador acierta, la secuencia aumenta y el nivel de dificultad sube.

Además, el proyecto utiliza la conectividad Wi-Fi de la Raspberry Pi Pico W para levantar un pequeño servidor web. Desde una página web local se puede iniciar el juego y visualizar información básica como el estado, las rondas y el récord.

El montaje se basa en el circuito presentado en el informe del proyecto, donde se muestran la Raspberry Pi Pico W conectada a LEDs, botones, resistencias y un buzzer sobre una protoboard.

---

## Objetivo del proyecto

Construir un juego interactivo tipo **Simón Dice** con Raspberry Pi Pico W, aplicando conceptos de:

- Entradas digitales mediante botones.
- Salidas digitales mediante LEDs.
- Generación de sonido con PWM usando un buzzer.
- Programación en MicroPython.
- Conexión Wi-Fi.
- Servidor web básico embebido.

---

## Componentes utilizados

| Cantidad | Componente | Descripción |
|---:|---|---|
| 1 | Raspberry Pi Pico W | Microcontrolador principal del sistema. |
| 1 | Protoboard | Base para realizar las conexiones sin soldadura. |
| 4 | LEDs | Azul, rojo, amarillo y verde. |
| 4 | Resistencias de 220 Ω | Limitan la corriente de los LEDs. |
| 4 | Botones pulsadores | Permiten ingresar la secuencia del jugador. |
| 1 | Buzzer / zumbador | Reproduce tonos durante el juego. |
| Varios | Cables jumper macho-macho | Para realizar las conexiones. |
| 1 | Cable micro USB de datos | Para conectar la Pico W a la computadora. |

---

## Tabla de conexión

### LEDs

| Color del LED | Pin GPIO de la Pico W | Resistencia recomendada | Función |
|---|---:|---:|---|
| Azul | GP12 | 220 Ω | Primer color de la secuencia. |
| Rojo | GP13 | 220 Ω | Segundo color de la secuencia. |
| Amarillo | GP14 | 220 Ω | Tercer color de la secuencia. |
| Verde | GP15 | 220 Ω | Cuarto color de la secuencia. |

> Cada LED debe conectarse en serie con una resistencia de **220 Ω** para evitar que se queme.

### Botones

| Botón | Pin GPIO de la Pico W | Configuración en código | Función |
|---|---:|---|---|
| Botón azul | GP11 | `Pin.PULL_UP` | Entrada del color azul. |
| Botón rojo | GP10 | `Pin.PULL_UP` | Entrada del color rojo. |
| Botón amarillo | GP9 | `Pin.PULL_UP` | Entrada del color amarillo. |
| Botón verde | GP8 | `Pin.PULL_UP` | Entrada del color verde. |

> Los botones trabajan con resistencia interna `PULL_UP`, por eso cuando se presionan leen valor `0`.

### Buzzer

| Componente | Pin GPIO de la Pico W | Función |
|---|---:|---|
| Buzzer | GP6 | Reproduce tonos según el color activado. |

### Alimentación y tierra

| Pico W | Protoboard / Componente | Descripción |
|---|---|---|
| GND | Bus negativo de la protoboard | Tierra común para LEDs, botones y buzzer. |

![alt text](image.png)

---

## Funcionamiento del juego

1. El usuario accede a la página web de la Pico W desde el navegador.
2. Presiona el botón **Start Game**.
3. La Raspberry Pi Pico W genera una secuencia aleatoria de colores.
4. Cada color se muestra encendiendo un LED y reproduciendo un tono en el buzzer.
5. El jugador debe repetir la secuencia usando los botones físicos.
6. Si el jugador acierta, se agrega un nuevo color a la secuencia.
7. Si se equivoca, el juego termina y los LEDs parpadean indicando derrota.

---

## Estructura lógica del programa

| Sección del código | Función |
|---|---|
| Importación de librerías | Carga módulos para red, sockets, pines, tiempo, números aleatorios y JSON. |
| Definición de pines | Asigna GPIO para LEDs, botones y buzzer. |
| Variables del juego | Guarda secuencia, entradas del usuario, rondas y estado del juego. |
| Configuración Wi-Fi | Conecta la Pico W a una red inalámbrica. |
| Página HTML | Muestra una interfaz básica para iniciar el juego. |
| Servidor web | Atiende solicitudes desde el navegador. |
| Funciones de LEDs y sonido | Encienden luces y reproducen tonos. |
| Lógica del juego | Genera secuencias y valida las respuestas del jugador. |

---

## Código del programa

```python
import network
import socket
import machine
import time
import random
import json

# Definición de pines para LEDs y botones
LED_PINS = [12, 13, 14, 15]      # Azul, Rojo, Amarillo, Verde
BUTTON_PINS = [11, 10, 9, 8]     # Azul, Rojo, Amarillo, Verde
BUZZER_PIN = 6                   # Pin del zumbador

# Inicializar LEDs, botones y zumbador
leds = [machine.Pin(pin, machine.Pin.OUT) for pin in LED_PINS]
buttons = [machine.Pin(pin, machine.Pin.IN, machine.Pin.PULL_UP) for pin in BUTTON_PINS]
buzzer = machine.PWM(machine.Pin(BUZZER_PIN))

# Variables del juego
sequence = []
user_input = []
rounds = 0
record = 0
game_started = False
game_over_flag = False

# Configuración de Wi-Fi
SSID = "NOMBRE_DE_TU_WIFI"
PASSWORD = "CONTRASEÑA_DE_TU_WIFI"

# Página web HTML
html = """
<!DOCTYPE html>
<html>
<head>
    <title>Simon Says Game</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            margin-top: 40px;
        }
        button {
            padding: 12px 20px;
            font-size: 18px;
            cursor: pointer;
        }
        .circle {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            display: inline-block;
            margin: 10px;
        }
        #blue { background-color: #007bff; }
        #red { background-color: #dc3545; }
        #yellow { background-color: #ffc107; }
        #green { background-color: #28a745; }
        .inactive { opacity: 0.3; }
    </style>
</head>
<body>
    <h1>Simon Says Game</h1>
    <button onclick="startGame()" id="startButton">Start Game</button>
    <p id="status">Status: Waiting to start...</p>
    <p id="rounds">Rounds: 0</p>
    <p id="record">Record: 0</p>

    <div>
        <span id="blue" class="circle"></span>
        <span id="red" class="circle"></span>
        <span id="yellow" class="circle"></span>
        <span id="green" class="circle"></span>
    </div>

    <script>
        function startGame() {
            fetch("/start")
                .then(response => response.json())
                .then(data => {
                    document.getElementById("status").innerText = "Status: " + data.status;
                    document.getElementById("rounds").innerText = "Rounds: " + data.rounds;
                    document.getElementById("record").innerText = "Record: " + data.record;
                });
        }
    </script>
</body>
</html>
"""

# Función para conectar la Raspberry Pi Pico W a la red Wi-Fi
def connect_wifi():
    wlan = network.WLAN(network.STA_IF)
    wlan.active(True)
    wlan.connect(SSID, PASSWORD)

    while not wlan.isconnected():
        print("Conectando a Wi-Fi...")
        time.sleep(1)

    print("Connected to Wi-Fi")
    print("IP Address:", wlan.ifconfig()[0])

# Función para iniciar el servidor web
def start_web_server():
    global game_started, game_over_flag

    addr = socket.getaddrinfo('0.0.0.0', 80)[0][-1]
    s = socket.socket()
    s.bind(addr)
    s.listen(1)

    print("Web server listening on", addr)

    while True:
        cl, addr = s.accept()
        print("Client connected from", addr)
        request = cl.recv(1024)
        request = str(request)

        if "/start" in request:
            if not game_started:
                reset_game()
                response = json.dumps({
                    "status": "Game started!",
                    "rounds": rounds,
                    "record": record
                })

                cl.send("HTTP/1.0 200 OK\r\nContent-Type: application/json\r\n\r\n")
                cl.send(response)

                game_started = True
                play_game()
            else:
                response = json.dumps({
                    "status": "Game already started.",
                    "rounds": rounds,
                    "record": record
                })

                cl.send("HTTP/1.0 200 OK\r\nContent-Type: application/json\r\n\r\n")
                cl.send(response)

        elif "/sequence" in request:
            cl.send("HTTP/1.0 200 OK\r\nContent-Type: application/json\r\n\r\n")
            cl.send(json.dumps({"sequence": []}))

        else:
            cl.send("HTTP/1.0 200 OK\r\nContent-Type: text/html\r\n\r\n")
            cl.send(html)

        cl.close()

# Función para reproducir sonido en el buzzer
def play_tone(frequency):
    buzzer.freq(frequency)
    buzzer.duty_u16(512)
    time.sleep(0.2)
    buzzer.duty_u16(0)

# Función para encender un LED y reproducir su tono
def light_led(index):
    leds[index].on()
    play_tone(300 + index * 100)
    time.sleep(0.05)
    leds[index].off()
    time.sleep(0.05)

# Modo de espera o animación de derrota
def idle_mode():
    while game_over_flag:
        for led in leds:
            led.on()
            time.sleep(0.1)
            led.off()
            time.sleep(0.1)

        if any(button.value() == 0 for button in buttons):
            break

# Reiniciar variables del juego
def reset_game():
    global sequence, user_input, rounds, game_over_flag
    sequence = []
    user_input = []
    rounds = 0
    game_over_flag = False

# Finalizar juego
def game_over():
    global game_over_flag, game_started
    game_over_flag = True
    game_started = False

    for _ in range(3):
        for led in leds:
            led.on()

        play_tone(300)
        time.sleep(0.5)

        for led in leds:
            led.off()

        time.sleep(0.5)

# Función principal del juego
def play_game():
    global sequence, rounds, game_started, game_over_flag, record

    print("Playing game...")

    while game_started and not game_over_flag:
        next_led = random.randint(0, 3)
        sequence.append(next_led)
        rounds += 1

        if rounds > record:
            record = rounds

        print("Sequence:", sequence)

        for led_index in sequence:
            light_led(led_index)
            time.sleep(0.5)

        user_input.clear()

        while len(user_input) < len(sequence):
            for i, button in enumerate(buttons):
                if button.value() == 0:
                    user_input.append(i)
                    light_led(i)
                    time.sleep(0.5)

                    if user_input != sequence[:len(user_input)]:
                        game_over()
                        break

            if game_over_flag:
                print("Game Over! Rounds:", rounds)
                break

        time.sleep(1)

# Conectar a Wi-Fi e iniciar servidor
connect_wifi()
start_web_server()
```

---

## Recomendaciones importantes

- Verificar que el cable USB sea de datos y no solo de carga.
- Revisar que todos los GND estén conectados a tierra común.
- Usar resistencias de 220 Ω en los LEDs.
- No compartir públicamente el archivo con la contraseña real del Wi-Fi.
- Si Thonny se bloquea al iniciar, borrar o renombrar `main.py` y ejecutar el código manualmente.
- Si un botón marca entradas falsas, revisar que esté usando `Pin.PULL_UP` y que esté conectado correctamente a GND.

---

## Problemas comunes

| Problema | Posible causa | Solución |
|---|---|---|
| La Pico W no conecta al Wi-Fi | SSID o contraseña incorrecta | Revisar mayúsculas, minúsculas y espacios. |
| No abre la página web | PC/celular en otra red | Conectarse a la misma red Wi-Fi que la Pico W. |
| Los LEDs no encienden | Polaridad invertida | Revisar ánodo y cátodo del LED. |
| El buzzer no suena | Pin incorrecto o buzzer mal conectado | Revisar conexión en GP6 y GND. |
| El botón se activa solo | Falta de referencia a tierra | Usar `Pin.PULL_UP` y conectar el botón a GND. |

---

## Créditos

Proyecto académico desarrollado para la materia **Organización y Arquitectura de Computadoras I** de la Universidad Tecnológica de Panamá.

