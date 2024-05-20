# Conectividad y Analítica de Datos

## MQTT
- Protocolo de comunicación utilizado para enviar mensajes entre diferentes dispositivos de manera eficiente.

## Mosquitto
- Software que funciona como un intermediario o broker de mensajes entre dispositivos IoT y aplicaciones cliente a través del protocolo MQTT.
- Configuración:
    - Define las credenciales de conexión y el puerto en el archivo de configuración de Mosquitto.

## Grafana
- Plataforma de visualización de datos.
- Utilizada para mostrar los datos recopilados por el dispositivo en tiempo real.
- Configuración del contenedor de Docker para Grafana:
    ```sh
    cd grafana
    docker-compose up -d
    http://localhost:3000
    ```
## Script en Python para visualizar datos de un archivo .csv
- Bibliotecas (`matplotlib` y `pandas`) para la visualización de los datos obtenidos.
- Análisis de datos mediante grafico y dashboard personalizado

