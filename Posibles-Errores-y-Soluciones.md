# Posibles Errores y Soluciones

## Problema: El display del Wio Terminal deja de funcionar al usar WiFi
**Solución**:
- Este es un problema conocido al usar la librería `rcpWifi.h` junto con la librería `TFT_LCD`.
- Solución temporal: Separar las funcionalidades en dos secciones: una para la parte gráfica y otra para la conectividad.

## Problema: No se pueden enviar datos a Grafana
**Solución**:
- Asegúrate de que el contenedor de Docker para Grafana esté corriendo correctamente.
- Verifica la configuración de MQTT y Mosquitto.

## Problema: No se reciben alertas en tiempo real
**Solución**:
- Verifica que los sensores estén funcionando correctamente.
- Asegúrate de que los umbrales para las alertas estén configurados adecuadamente en el firmware del Wio Terminal.

## Problema: Conexión inestable con el broker Mosquitto
**Solución**:
- Revisa la configuración del broker Mosquitto y asegúrate de que la dirección IP y el puerto sean correctos.
- Verifica la conectividad de red del Wio Terminal.
- Reinicia el servicio de Mosquitto si es necesario:
    ```sh
    sudo systemctl restart mosquitto
    ```
