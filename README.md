# Sistema de Riego Automático con Arduino

## 📋 Descripción del Proyecto

Este proyecto implementa un **sistema de riego automático** basado en Arduino que monitorea la humedad del suelo y controla una bomba de agua automáticamente. El sistema lee los valores del sensor de humedad del suelo y activa o desactiva la bomba según los niveles de humedad configurados, garantizando que las plantas reciban la cantidad óptima de agua.

## ✨ Características Principales

- ✅ Monitoreo continuo de la humedad del suelo
- ✅ Activación automática de la bomba de agua cuando el suelo está seco
- ✅ Desactivación automática cuando el suelo alcanza el nivel óptimo de humedad
- ✅ Visualización en tiempo real del porcentaje de humedad por puerto serial
- ✅ Configuración personalizable de umbrales de humedad
- ✅ Prevención de sobreriego

## 🛠️ Componentes de Hardware Requeridos

### Lista de Materiales

| Componente | Cantidad | Descripción |
|------------|----------|-------------|
| Arduino Uno/Nano | 1 | Microcontrolador principal |
| Sensor de Humedad del Suelo | 1 | Sensor capacitivo o resistivo |
| Módulo Relé 5V | 1 | Para controlar la bomba de agua |
| Bomba de Agua | 1 | Bomba sumergible 5V-12V DC |
| Fuente de Alimentación | 1 | Según voltaje de la bomba |
| Cables Jumper | Varios | Para conexiones |
| Protoboard (Opcional) | 1 | Para pruebas |

## 🔌 Diagrama de Conexiones

### Conexiones del Sensor de Humedad
```
Sensor de Humedad del Suelo
├── VCC → 5V (Arduino)
├── GND → GND (Arduino)
└── A0  → Pin Analógico A0 (Arduino)
```

### Conexiones del Módulo Relé
```
Módulo Relé
├── VCC → 5V (Arduino)
├── GND → GND (Arduino)
├── IN  → Pin Digital 9 (Arduino)
└── COM/NO → Bomba de Agua
```

### Conexiones de la Bomba
```
Bomba de Agua
├── Cable + → Fuente de Alimentación (+)
├── Cable - → Relé (Normalmente Abierto - NO)
└── Relé COM → Fuente de Alimentación (-)
```

## 📊 Esquema de Conexión

```
┌─────────────────┐
│   Arduino Uno   │
│                 │
│  A0 ←───────────┼─── Sensor Humedad (Signal)
│  5V ────────────┼─── Sensor Humedad (VCC)
│  GND ───────────┼─── Sensor Humedad (GND)
│                 │
│  Pin 9 ─────────┼─── Relé (IN)
│  5V ────────────┼─── Relé (VCC)
│  GND ───────────┼─── Relé (GND)
│                 │
└─────────────────┘
         │
         │  ┌──────────────┐
         └──┤ USB/Fuente   │
            └──────────────┘

┌─────────────────┐
│  Módulo Relé    │
│  COM ────────────┼─── Fuente (-) para Bomba
│  NO  ────────────┼─── Bomba (-)
└─────────────────┘

┌─────────────────┐
│  Bomba de Agua  │
│  (+) ────────────┼─── Fuente (+)
│  (-) ────────────┼─── Relé (NO)
└─────────────────┘
```

## 💾 Instalación del Software

### Requisitos Previos
- Arduino IDE (versión 1.8.x o superior) o Arduino IDE 2.x
- Cable USB para programar el Arduino
- Drivers USB-Serial (si es necesario)

### Pasos de Instalación

1. **Descargar e Instalar Arduino IDE**
   - Visita [arduino.cc/en/software](https://www.arduino.cc/en/software)
   - Descarga la versión para tu sistema operativo
   - Instala siguiendo las instrucciones

2. **Conectar el Arduino**
   - Conecta el Arduino a tu computadora vía USB
   - Espera a que se instalen los drivers (Windows)

3. **Configurar Arduino IDE**
   - Abre Arduino IDE
   - Ve a `Herramientas → Placa → Arduino Uno` (o tu modelo)
   - Ve a `Herramientas → Puerto` y selecciona el puerto COM correcto

4. **Cargar el Código**
   - Abre el archivo `sistema de riego.ino`
   - Haz clic en el botón "Verificar" (✓) para compilar
   - Haz clic en el botón "Subir" (→) para cargar al Arduino

## ⚙️ Configuración del Sistema

### Calibración del Sensor de Humedad

El sensor de humedad debe ser calibrado para tu tipo específico de suelo. Sigue estos pasos:

#### 1. Obtener el Valor en Aire (AirValue)
```cpp
const int AirValue = 550;  // Valor cuando el sensor está en el aire
```
- Deja el sensor **completamente seco** en el aire
- Abre el Monitor Serial (115200 baud)
- Anota el valor que se muestra
- Reemplaza `550` con tu valor obtenido

#### 2. Obtener el Valor en Agua (WaterValue)
```cpp
const int WaterValue = 250;  // Valor cuando el sensor está en agua
```
- Sumerge el sensor en agua (solo hasta la línea marcada)
- Anota el valor que se muestra en Serial Monitor
- Reemplaza `250` con tu valor obtenido

> [!IMPORTANT]
> **Nunca sumerjas completamente el sensor** - solo la parte de las sondas metálicas debe tocar el agua, no los componentes electrónicos.

#### 3. Ajustar Umbrales de Riego

```cpp
if (soilmoisturepercent < 40)  // Nivel mínimo - ENCIENDE la bomba
```
- **Valor por defecto: 40%**
- Reduce este valor si quieres que el suelo esté más seco antes de regar
- Aumenta este valor si quieres regar con más frecuencia

```cpp
else if (soilmoisturepercent > 50)  // Nivel máximo - APAGA la bomba
```
- **Valor por defecto: 50%**
- Este valor debe ser mayor que el valor mínimo
- Define el nivel de humedad objetivo

> [!TIP]
> **Recomendaciones de humedad por tipo de planta:**
> - Suculentas/Cactus: 20-30%
> - Plantas normales: 40-50%
> - Plantas tropicales: 50-60%

### Configuración del Puerto Serial

```cpp
Serial.begin(9600);  // Velocidad de comunicación
```
- La velocidad está configurada en 9600 baud
- Asegúrate de usar la misma velocidad en el Monitor Serial

## 🚀 Uso del Sistema

### Puesta en Marcha

1. **Verificar Conexiones**
   - Revisa todas las conexiones según el diagrama
   - Asegúrate de que el sensor esté correctamente insertado en el suelo
   - Verifica que la bomba esté sumergida en agua

2. **Encender el Sistema**
   - Conecta la fuente de alimentación del Arduino
   - Conecta la fuente de alimentación de la bomba (si es externa)

3. **Monitorear el Funcionamiento**
   - Abre el Monitor Serial (Ctrl+Shift+M)
   - Configura la velocidad a 9600 baud
   - Observa los valores de humedad en tiempo real

### Interpretación de Mensajes Serial

El sistema envía diferentes mensajes según el estado:

```
550          → Valor raw del sensor
45%          → Porcentaje de humedad actual
seco, Pump turning on   → Bomba activada (humedad < 40%)
mojado, Pump turning off → Bomba desactivada (humedad > 50%)
100%         → Suelo completamente húmedo
0%           → Suelo completamente seco
```

### Funcionamiento Automático

El sistema opera en un ciclo continuo:

1. **Lee** el sensor de humedad cada 250ms
2. **Calcula** el porcentaje de humedad (0-100%)
3. **Evalúa** las condiciones:
   - Si humedad < 40% → Enciende la bomba
   - Si humedad > 50% → Apaga la bomba
   - Entre 40-50% → Mantiene el estado actual
4. **Muestra** el porcentaje en el Monitor Serial
5. **Repite** el ciclo

## 🔍 Funcionamiento del Código

### Flujo de Trabajo

```mermaid
graph TD
    A[Inicio] --> B[Leer Sensor A0]
    B --> C[Convertir a Porcentaje]
    C --> D{Humedad < 40%?}
    D -->|Sí| E[Encender Bomba PIN 9 HIGH]
    D -->|No| F{Humedad > 50%?}
    F -->|Sí| G[Apagar Bomba PIN 9 LOW]
    F -->|No| H[Mantener Estado]
    E --> I[Mostrar % en Serial]
    G --> I
    H --> I
    I --> J[Esperar 250ms]
    J --> B
```

### Explicación del Código Principal

#### Variables de Calibración
```cpp
const int AirValue = 550;      // Valor del sensor en aire seco
const int WaterValue = 250;    // Valor del sensor en agua
int soilMoistureValue = 0;     // Valor raw leído del sensor
int soilmoisturepercent = 0;   // Porcentaje calculado (0-100%)
```

#### Inicialización (setup)
```cpp
void setup() {
  pinMode(9, OUTPUT);    // Pin 9 como salida para controlar el relé
  Serial.begin(9600);    // Inicializa comunicación serial a 9600 baud
}
```

#### Ciclo Principal (loop)
```cpp
void loop() {
  // 1. Leer valor analógico del sensor (0-1023)
  soilMoistureValue = analogRead(A0);
  
  // 2. Convertir a porcentaje usando mapeo lineal
  soilmoisturepercent = map(soilMoistureValue, AirValue, WaterValue, 0, 100);
  
  // 3. Control de la bomba basado en umbrales
  if (soilmoisturepercent < 40) {
    digitalWrite(9, HIGH);  // Enciende el relé (bomba ON)
  }
  else if (soilmoisturepercent > 50) {
    digitalWrite(9, LOW);   // Apaga el relé (bomba OFF)
  }
  
  // 4. Mostrar porcentaje en Serial Monitor
  Serial.print(soilmoisturepercent);
  Serial.println("%");
  
  // 5. Esperar 250ms antes de la siguiente lectura
  delay(250);
}
```

## 🐛 Solución de Problemas

### La bomba no enciende

**Posibles causas y soluciones:**

- ✅ **Verificar conexión del relé al pin 9**
  - Revisa que el cable IN del relé esté conectado al pin 9
  
- ✅ **Verificar alimentación del relé**
  - El relé debe estar conectado a 5V y GND del Arduino
  
- ✅ **Verificar la lógica del relé**
  - Algunos relés funcionan con lógica invertida (LOW=ON)
  - Si es tu caso, cambia `digitalWrite(9, HIGH)` por `digitalWrite(9, LOW)` y viceversa
  
- ✅ **Verificar fuente de alimentación de la bomba**
  - La bomba debe tener su propia fuente si consume más de 40mA

### El sensor muestra valores incorrectos

**Soluciones:**

- 🔧 **Re-calibrar el sensor**
  - Sigue los pasos de calibración nuevamente
  - Asegúrate de que AirValue > WaterValue
  
- 🔧 **Verificar conexión del sensor**
  - VCC → 5V
  - GND → GND
  - A0 → Pin Analógico A0
  
- 🔧 **Limpiar el sensor**
  - Los sensores resistivos pueden oxidarse con el tiempo
  - Considera usar un sensor capacitivo para mayor durabilidad

### El porcentaje muestra valores fuera de rango (>100% o <0%)

**Soluciones:**

- 📊 **Ajustar valores de calibración**
  - Los valores AirValue y WaterValue deben reflejar tu sensor específico
  - Repite la calibración
  
- 📊 **El código ya maneja estos casos**
  - El sistema muestra "100%" si el valor calculado es ≥100
  - El sistema muestra "0%" si el valor calculado es ≤0

### La bomba enciende y apaga constantemente

**Soluciones:**

- ⚙️ **Aumentar la histéresis**
  - Aumenta la diferencia entre el umbral mínimo (40%) y máximo (50%)
  - Ejemplo: cambiar a 35% y 55%
  
- ⚙️ **Aumentar el delay**
  - Cambia `delay(250)` a un valor mayor como `delay(1000)` para lecturas menos frecuentes

### No aparecen datos en el Monitor Serial

**Soluciones:**

- 📡 **Verificar velocidad del puerto serial**
  - Asegúrate de que el Monitor Serial esté configurado a 9600 baud
  
- 📡 **Verificar puerto COM**
  - Selecciona el puerto correcto en Herramientas → Puerto
  
- 📡 **Reiniciar Arduino**
  - Desconecta y vuelve a conectar el Arduino

## 🔒 Consideraciones de Seguridad

> [!CAUTION]
> **Precauciones Importantes**

- ⚠️ **Nunca conectes la bomba directamente al Arduino** - Usa siempre un módulo relé
- ⚠️ **Aislamiento eléctrico** - Mantén las conexiones eléctricas alejadas del agua
- ⚠️ **No sumerjas completamente el sensor** - Solo las sondas deben tocar el suelo/agua
- ⚠️ **Usa fuente adecuada** - Si la bomba consume >500mA, usa una fuente externa
- ⚠️ **Polaridad correcta** - Verifica la polaridad antes de conectar la bomba

## 🔄 Mejoras Futuras

Posibles mejoras para expandir el proyecto:

- [ ] Agregar pantalla LCD para mostrar humedad sin computadora
- [ ] Implementar conectividad WiFi (ESP8266/ESP32) para monitoreo remoto
- [ ] Añadir sensor de nivel de agua para alertar cuando el depósito está vacío
- [ ] Implementar múltiples zonas de riego con varios sensores
- [ ] Agregar registro de datos en tarjeta SD
- [ ] Integrar sensor de lluvia para evitar riego innecesario
- [ ] Implementar control por horario (RTC)
- [ ] Agregar notificaciones por Telegram/WhatsApp
- [ ] Panel web para configuración y monitoreo

## 📚 Recursos Adicionales

### Enlaces Útiles
- [Arduino Official Documentation](https://www.arduino.cc/reference/en/)
- [Moisture Sensor Guide](https://www.arduino.cc/en/Tutorial/BuiltInExamples)
- [Relay Module Tutorial](https://www.arduino.cc/en/Tutorial/Foundations)

### Datasheets
- Arduino Uno: [Datasheet](https://docs.arduino.cc/hardware/uno-rev3)
- Módulos Relé 5V: Consultar documentación del fabricante

## 📝 Licencia

Este proyecto es de código abierto y está disponible para uso personal y educativo.

## 👨‍💻 Autor

Johan - Sistema de Riego Automático

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Si tienes ideas para mejorar el proyecto, siéntete libre de sugerir cambios.

---

**Última actualización:** Noviembre 2024

> [!TIP]
> **¿Primera vez usando Arduino?** Comienza con el ejemplo "Blink" del Arduino IDE para familiarizarte con la plataforma antes de implementar este proyecto.
