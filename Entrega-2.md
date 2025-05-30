# Entrega número 2 30/5/25

En esta iteración, nos enfocamos en optimizar la experiencia del usuario, con especial atención en aspectos visuales y de navegación. El objetivo principal fue lograr que la aplicación sea más amigable y accesible, evitando situaciones que puedan generar frustración o confusión.

## Diagrama de casos de uso.

![DiagramaCasosDeUso Entrega2](https://github.com/user-attachments/assets/3abd62da-0db8-4345-8d5e-e2c5c45e56dc)

## Mejoras implementadas

* Control de dispositivos:
  * Se añadió soporte para un nuevo tipo de dispositivo: Dimmer.
  * Se corrigieron errores y se optimizó la comunicación con dispositivos mediante MQTT.

* Ver estado de dispositivos:
  * Las actualizaciones de estado ahora se muestran únicamente si el dispositivo confirma la recepción de los comandos enviados.
  * Se incorporó la capacidad para que los dispositivos envíen un acknowledgment, aunque su uso aún no está implementado.

* Agregar/quitar reglas:
  * Se habilitó la opción de eliminar reglas existentes.
  * La navegación hacia esta funcionalidad fue mejorada para ofrecer un acceso más intuitivo.