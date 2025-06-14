# Entrega número 3 - 14/6/25

En esta iteración, se centró el esfuerzo en cerrar las funcionalidades que ya se tenían y comenzar con otras nuevas. La mejora principal que se encara en este punto es el permitir que los usuarios compartan hogar y dispositivos. Además en un futuro se desea poder gestionar permisos sobre dispositivos. 

## Diagrama de casos de uso

![DiagramaCasosDeUsoEntrega3 drawio](https://github.com/user-attachments/assets/cccd614c-a1ff-41d7-953a-58a69cd29f2a)


## Mejoras implementadas

* **Acknowledgement (ACK) de dispositivos**: Además del estado del dispositivo a nivel control del mismo, se tiene ahora una indicación visual de cuando el dispositivo tiene conexión con la aplicación o si la ha perdido. 

* **Notificaciones PUSH**: La API puede enviar notificaciones de tipo PUSH al navegador, se recibirán aunque no se esté visualizando ni se tenga abierta la página de la aplicación. Con esto, el usuario puede conocer instantáneamente algún cambio crítico o de interés en ciertos dispositivos.

* **Role-Based Access Control (RBAC)**: 
  - Un usuario, al registrarse, decidirá si crear su propio hogar (del que será administrador) o unirse a un hogar existente, ya creado por otro usuario.
  - Al conectar un nuevo dispositivo, el usuario que lo configure por primera vez pasará a ser su propietario. 
  - El propietario de un dispositivo puede decidir si es visible para el resto de los usuarios o no. (Aún no implementado) 