# Ronald Party

Juego de tablero online para niños y familias, con 324 minijuegos según el modo (solo online, mixto sin contacto, mixto con materiales) y la edad (2-4, 5-8, +9 años).

- Se juega en el navegador, sin cuentas ni instalación.
- Salas online con código: la partida viaja cifrada con el código de la sala por servidores públicos de mensajes MQTT (EMQX, HiveMQ y Mosquitto, a la vez por si alguno falla), con [MQTT.js](https://github.com/mqttjs/MQTT.js) (`mqtt.min.js`, v5.18.0 pasado a ES2017 con esbuild para que funcione en móviles antiguos, licencia MIT). No hace falta cuenta ni servidor propio.
- La partida se guarda en cada dispositivo y se puede seguir otro día con el mismo código.
