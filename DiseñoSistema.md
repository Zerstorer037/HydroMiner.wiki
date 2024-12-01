# Diseño del Sistema

El diseño de **HydroMiner** está basado en la integración de hardware y software para el monitoreo de la calidad del agua en tiempo real. Este sistema incluye sensores avanzados, un microcontrolador central y herramientas de visualización y almacenamiento de datos.

---

## 1. Arquitectura General

El sistema está compuesto por tres capas principales:

### **Capa de Hardware**
- **Microcontrolador:**
  - **Arduino Mega 2560:** Elegido por su capacidad de expansión y manejo de múltiples sensores.
- **Sensores:**
  - **TDS Meter:** Mide la cantidad de sólidos disueltos totales en el agua.
  - **Sensor de pH:** Determina el nivel de acidez o alcalinidad del agua.
  - **Sensor de Temperatura (DS18B20):** Monitorea las variaciones térmicas, esenciales para procesos químicos y biológicos.
- **Conexión de Sensores:**
  - Los sensores están conectados a diferentes pines del Arduino:
    - **TDS:** Pin analógico `A1`.
    - **pH:** Pin analógico `A0`.
    - **Temperatura:** Pin digital `2`.

### **Capa de Software**
- **Firmware del Arduino:**
  - Código en C++ que lee los datos de los sensores, los clasifica según rangos establecidos y los envía como JSON a través de la comunicación serial.
  - Ejemplo de salida JSON:
    ```json
    {"TDS": 350.00, "TDS_Quality": 3, "pH": 7.20, "pH_Quality": 2, "Temperatura": 28.50, "Temp_Quality": 4}
    ```
- **Base de Datos:**
  - **Firebase:** Almacena los datos para su análisis posterior y visualización histórica.
- **Interfaz Gráfica:**
  - **Node-RED:** Herramienta utilizada para visualizar los datos en tiempo real mediante gráficos y alertas.

### **Capa de Comunicación**
- **Puerto Serial:** Permite la transferencia de datos desde el Arduino hacia una computadora o servidor.
- **Node-RED a Firebase:** Los datos recolectados son enviados a Firebase para almacenamiento y análisis.

---

## 2. Futuras Mejoras

El diseño actual de HydroMiner es robusto y funcional, pero hay varias oportunidades para ampliarlo y mejorarlo en el futuro. Estas mejoras permitirán que el sistema sea más eficiente, escalable y adaptable a diferentes entornos.

### **1. Sensores adicionales**
- **Turbidez:** Medir la claridad del agua para detectar partículas en suspensión.
- **Oxígeno disuelto:** Analizar el nivel de oxígeno, importante para la vida acuática.
- **Nitratos y fosfatos:** Identificar contaminantes químicos clave en actividades mineras.

### **2. Visualización avanzada**
- Desarrollar una **interfaz web** más completa para la visualización de datos históricos y en tiempo real.
- Incluir reportes automáticos en formato PDF o Excel, generados a partir de los datos almacenados.
- Crear una **aplicación móvil** que permita a los usuarios monitorear los parámetros de calidad de agua desde cualquier lugar.

### **3. Escalabilidad**
- Adaptar el sistema para monitorear múltiples puntos de agua simultáneamente:
  - Esto permitiría comparar diferentes zonas mineras en tiempo real.
- Implementar comunicación inalámbrica mediante **Wi-Fi** o **LoRa** para zonas de difícil acceso.

### **4. Optimización del hardware**
- Usar una placa de menor consumo energético (por ejemplo, ESP32) para sistemas portátiles o alimentados por baterías.
- Incorporar **almacenamiento local** (por ejemplo, tarjetas SD) para garantizar el registro de datos en caso de pérdida de conexión.

### **5. Automatización de alertas**
- Configurar notificaciones automáticas por correo electrónico o SMS cuando algún parámetro supere los valores aceptables.
- Integrar el sistema con servicios de IoT como **AWS IoT Core** o **Google Cloud IoT** para mayor flexibilidad.

### **6. Sustentabilidad**
- Alimentar el sistema mediante **paneles solares** para hacerlo autosuficiente y reducir el impacto ambiental.
- Diseñar un encapsulado resistente al agua y a las condiciones climáticas extremas para aumentar la durabilidad del hardware.

---

## 3. Componentes de Hardware

| **Componente**         | **Función**                                                                                  |
|-------------------------|---------------------------------------------------------------------------------------------|
| **Arduino Mega 2560**   | Procesa los datos recolectados por los sensores y se comunica con el sistema superior.      |
| **Sensor TDS**          | Mide los sólidos disueltos totales en el agua.                                              |
| **Sensor de pH**        | Mide el nivel de acidez o alcalinidad del agua.                                             |
| **DS18B20**             | Mide la temperatura del agua.                                                              |
| **Resistencia pull-up** | Asegura la comunicación estable del DS18B20.                                               |
| **Cables de conexión**  | Conectan los sensores al Arduino.                                                          |

---

## 4. Flujo de Datos

1. **Recolectar Datos:**
   - Los sensores miden continuamente **TDS**, **pH**, y **Temperatura**.
   - Los valores son convertidos a datos digitales por el Arduino.

2. **Clasificar:**
   - El firmware del Arduino clasifica los valores en categorías predefinidas (e.g., TDS: "Aceptable", pH: "Neutral").

3. **Transmitir:**
   - Los datos clasificados son enviados a través del puerto serial en formato JSON.

4. **Visualizar y Almacenar:**
   - **Node-RED:** Grafica los valores en tiempo real y genera alertas en caso de exceder umbrales.
   - **Firebase:** Almacena los datos para su análisis posterior.

---

## 5. Diagramas y Capturas

### **Ejemplo de Interfaz Gráfica**
(Puedes incluir capturas de pantalla de tu sistema Node-RED o gráficos en tiempo real)

### **Ejemplo de Interfaz Gráfica**
(Puedes incluir capturas de pantalla de tu sistema Node-RED o gráficos en tiempo real)

Ejemplo:
![Interfaz gráfica Node-RED](ruta/de/la/interfaz.png)

---

### **Diagrama de Conexión de Hardware**

```plaintext
   +-------------------+
   |   Arduino Mega    |
   +-------------------+
          |         |          
       A0 |         | A1
      (pH)         (TDS)
          |
          | D2
         (DS18B20)
          |
          V
   +-------------------+
   | Comunicación Serial|
   +-------------------+
          |
          V
  +------------------+       +---------------+
  |   Node-RED       |----->|    Firebase    |
  +------------------+       +---------------+

