# Scripts

Este proyecto utiliza dos scripts principales para gestionar las diferentes funcionalidades del dispositivo.

## SavaDataInterface
Este script muestra una interfaz donde interactúan los profesores y se almacenan los datos en dos archivos CSV.

- **measure_data.csv**: Guarda los datos ambientales obtenidos por los sensores.
- **class_data.csv**: Guarda los datos de las clases realizadas.

## ACMSmart_Interface_MQTT
Este script se encarga de la integración de la conectividad via MQTT y no tiene capacidad de interfaz gráfica debido a las limitaciones de las librerías.

- **Funcionalidad**:
    - Envía los datos via WiFi utilizando la librería `rcpWifi`.
    - Los datos son enviados al broker MQTT y posteriormente mostrados en Grafana.
- **Limitaciones**:
    - No es posible utilizar la librería `TFT_LCD` junto con la librería `rcpWifi`, por lo que este script no incluye una interfaz gráfica.
## Plot_csv
Este script en Python se utiliza para visualizar datos gráficamente de un archivo .csv con MatPlotLib y Pandas.

- **Funcionalidad**:
    - Lee los datos desde un archivo `.csv`.
    - Utiliza las librerías `MatPlotLib` y `Pandas` para generar gráficos de los datos.


