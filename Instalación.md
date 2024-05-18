# Instalación

## Requisitos Previos
- **Hardware**: Wio Terminal, sensores adicionales (CO2, luz).
- **Software**: Arduino IDE, Docker.

## Configuración del Wio Terminal
1. **Clona el repositorio**:
    ```sh
    git clone https://github.com/mkbaraka/WioMK.git
    ```
2. **Navega al directorio del proyecto**:
    ```sh
    cd WioMK
    ```
3. **Carga el firmware en el Wio Terminal**:
    - Abre el Arduino IDE.
    - Carga los scripts correspondientes desde la carpeta `WioMK` al Wio Terminal.

## Configuración del Broker Mosquitto
1. **Instala Mosquitto**:
    ```sh
    sudo apt-get install mosquitto mosquitto-clients
    ```
2. **Configura Mosquitto**:
    - Modifica el archivo de configuración de Mosquitto para definir las credenciales y el puerto.

## Instalación del Contenedor de Docker para Grafana
1. **Navega al directorio `grafana`**:
    ```sh
    cd grafana
    ```
2. **Construye y ejecuta el contenedor de Docker**:
    ```sh
    docker-compose up -d
    ```
3. **Accede a Grafana en tu navegador web**:
    ```sh
    http://localhost:3000
    ```

## Configuración del Servidor MQTT en el Wio Terminal
1. **Modifica el archivo de configuración `wifi_mqtt.h` en el firmware del Wio Terminal**:
    - Introduce la dirección IP y el puerto de tu broker Mosquitto.
