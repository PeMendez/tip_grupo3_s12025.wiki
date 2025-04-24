# Objetivo de la PoC

Establecer una comunicación bidireccional entre dispositivos y la aplicación. Se debe poder detectar un evento (físico), mostrar esto en el frontend y disparar otro evento en consecuencia. Todo esto sin la intervención del usuario. 

## Diagrama de caso de uso
![CasoDeUso1 drawio](https://github.com/user-attachments/assets/f1d43391-7f4a-467b-9d54-a06c44731af7)

### Descripción del caso de uso
- El usuario puede ver en la aplicación ciertos dispositivos y su información.
- Se abre una puerta/ventana, y esto es detectado por un sensor. 
- El sensor envía un mensaje para notificar de este evento, mediante un tópico MQTT ej: `unq/sensor`.
- La API está suscrita al tópico y recibe el mensaje. Se actualiza el estado del sensor.
- El frontend se actualiza via websocket y muestra una notificación "push". A su vez envía un mensaje para disparar el encendido de una luz.
- El mensaje se recibe por MQTT en el tópico ej: `unq/luces`.
- El dispositivo acciona la carga que tiene conectada.