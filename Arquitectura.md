La API se comunicará con los dispositivos a través de protocolo MQTT. El frontend consumirá los endpoints para poder enviar mensajes y usará WebSocket para actualizar la página en tiempo real con la información y el estado de estos dispositivos. Todo dispositivo agregado que se pueda controlar, persistirá su configuración en una base de datos SQL.

### Backend: 
 - Kotlin + Spring Boot para la API. 
 - MySQL para la base de datos.
 - Mosquitto como Broker MQTT. (pruebas realizadas en el broker público test.mosquitto.org)

### Frontend:
 - ReactJS para las vistas de las páginas.

### Hardware:
 - ESP32, código c++ (arduino) 

# Diagrama de arquitectura
![NeoHub drawio](https://github.com/user-attachments/assets/843eb2d5-3686-4c9e-9713-b10c37111516)
