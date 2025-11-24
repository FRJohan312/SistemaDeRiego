# Documentación Técnica - Sistema de Riego Automático

## 📐 Arquitectura del Sistema

### Componentes del Sistema

El sistema está compuesto por tres subsistemas principales que trabajan en conjunto:

```mermaid
graph LR
    A[Sensor de Humedad] -->|Señal Analógica| B[Arduino]
    B -->|Señal Digital| C[Módulo Relé]
    C -->|Control ON/OFF| D[Bomba de Agua]
    B -->|Datos Serial| E[Monitor/PC]
    
    style A fill:#90EE90
    style B fill:#87CEEB
    style C fill:#FFB6C1
    style D fill:#DDA0DD
    style E fill:#F0E68C
```

#### 1. Subsistema de Sensado
- **Componente:** Sensor de Humedad del Suelo
- **Función:** Medir la resistividad o capacitancia del suelo
- **Salida:** Señal analógica (0-1023 en Arduino)
- **Conexión:** Pin A0 del Arduino

#### 2. Subsistema de Procesamiento
- **Componente:** Microcontrolador Arduino
- **Función:** Leer sensor, procesar datos, tomar decisiones
- **Salida:** Señal digital de control + datos serial
- **Algoritmo:** Control por histéresis con umbrales configurables

#### 3. Subsistema de Actuación
- **Componentes:** Módulo Relé + Bomba de Agua
- **Función:** Ejecutar el riego según órdenes del controlador
- **Control:** Señal digital desde Pin 9

## 🧮 Análisis del Código

### Estructura del Programa

```mermaid
graph TD
    A[Inicio del Programa] --> B[Declaración de Constantes]
    B --> C[Declaración de Variables]
    C --> D[setup - Configuración Inicial]
    D --> E[Configurar Pin 9 como OUTPUT]
    D --> F[Iniciar Serial 9600 baud]
    E --> G[loop - Ciclo Principal]
    F --> G
    G --> H[Leer Sensor A0]
    H --> I[Mapear a Porcentaje]
    I --> J[Control de Bomba]
    J --> K[Mostrar en Serial]
    K --> L[Delay 250ms]
    L --> G
```

### Constantes y Variables

```cpp
// Constantes de Calibración
const int AirValue = 550;      // Resistencia máxima (aire seco)
const int WaterValue = 250;    // Resistencia mínima (agua)

// Variables Globales
int soilMoistureValue = 0;     // Valor raw ADC (0-1023)
int soilmoisturepercent = 0;   // Humedad en % (0-100)
```

**Propósito de cada variable:**
- `AirValue`: Valor de referencia cuando el sensor NO detecta humedad
- `WaterValue`: Valor de referencia cuando el sensor detecta máxima humedad
- `soilMoistureValue`: Almacena la lectura directa del ADC
- `soilmoisturepercent`: Valor convertido a escala humana (porcentaje)

### Función setup()

```cpp
void setup() {
  pinMode(9, OUTPUT);     // Configura pin 9 para controlar el relé
  Serial.begin(9600);     // Inicia comunicación serial
}
```

**Explicación:**
1. **pinMode(9, OUTPUT)**: Configura el pin digital 9 como salida para poder enviar señales HIGH/LOW al relé
2. **Serial.begin(9600)**: Inicia la comunicación serial a 9600 baudios para enviar datos al monitor

### Función loop() - Análisis Detallado

#### Paso 1: Lectura del Sensor

```cpp
soilMoistureValue = analogRead(A0);
Serial.println(soilMoistureValue);
```

**¿Qué hace?**
- `analogRead(A0)`: Lee el voltaje en el pin analógico A0
- Rango de valores: 0 (0V) a 1023 (5V)
- El valor se almacena en `soilMoistureValue`
- Se imprime el valor raw en el Serial Monitor para debugging

**Relación voltaje-humedad:**
```
Suelo Seco (alta resistencia)   → Alto voltaje → Valor alto (~550)
Suelo Húmedo (baja resistencia) → Bajo voltaje → Valor bajo (~250)
```

#### Paso 2: Conversión a Porcentaje

```cpp
soilmoisturepercent = map(soilMoistureValue, AirValue, WaterValue, 0, 100);
```

**Análisis de la función map():**

La función `map()` realiza una interpolación lineal:
```
map(valor, desde_min, desde_max, hasta_min, hasta_max)
```

**Fórmula matemática equivalente:**
```
soilmoisturepercent = (soilMoistureValue - AirValue) * (100 - 0) / (WaterValue - AirValue) + 0
```

**Ejemplo con valores reales:**
```cpp
// Si AirValue = 550, WaterValue = 250
// Y soilMoistureValue = 400 (valor medio)

soilmoisturepercent = map(400, 550, 250, 0, 100)
                    = (400 - 550) * 100 / (250 - 550)
                    = -150 * 100 / -300
                    = 50%
```

**Tabla de conversión:**
| Valor Raw | Cálculo | Porcentaje | Interpretación |
|-----------|---------|------------|----------------|
| 550 | (550-550)×100/-300 | 0% | Completamente seco |
| 475 | (475-550)×100/-300 | 25% | Seco |
| 400 | (400-550)×100/-300 | 50% | Humedad media |
| 325 | (325-550)×100/-300 | 75% | Húmedo |
| 250 | (250-550)×100/-300 | 100% | Saturado |

#### Paso 3: Control de la Bomba (Algoritmo de Histéresis)

```cpp
if (soilmoisturepercent < 40) {
    Serial.println("seco, Pump turning on");
    digitalWrite(9, HIGH);
}
else if (soilmoisturepercent > 50) {
    Serial.println("mojado, Pump turning off");
    digitalWrite(9, LOW);
}
```

**¿Por qué usar histéresis?**

El control por histéresis evita el "chattering" (encendido/apagado rápido) de la bomba.

```mermaid
graph TD
    A[Medir Humedad] --> B{Humedad < 40%?}
    B -->|Sí| C[Bomba = ON]
    B -->|No| D{Humedad > 50%?}
    D -->|Sí| E[Bomba = OFF]
    D -->|No| F[Mantener Estado Actual]
    C --> G[Continuar]
    E --> G
    F --> G
```

**Diagrama de estados:**
```
Humedad %:  0 -------- 40 -------- 50 -------- 100
            |    ON     |   Zona    |    OFF    |
            |           | Neutra    |           |
            
Estados:
0-39%:   Bomba ENCIENDE
40-50%:  Bomba mantiene estado anterior
51-100%: Bomba APAGA
```

**Zona de histéresis (40%-50%):**
- Si la bomba está ON y la humedad llega a 45%, la bomba SIGUE ON
- Si la bomba está OFF y la humedad baja a 45%, la bomba SIGUE OFF
- Esto evita ciclos rápidos de encendido/apagado

**Ejemplo de ciclo completo:**
```
1. Humedad = 35% → Bomba ON  → Comienza el riego
2. Humedad = 42% → Bomba ON  → Sigue regando (zona neutra)
3. Humedad = 48% → Bomba ON  → Sigue regando (zona neutra)
4. Humedad = 52% → Bomba OFF → Detiene el riego
5. Humedad = 48% → Bomba OFF → NO riega (zona neutra)
6. Humedad = 38% → Bomba ON  → Reinicia el riego
```

#### Paso 4: Visualización del Porcentaje

```cpp
if(soilmoisturepercent >= 100) {
    Serial.println("100 %");
}
else if(soilmoisturepercent <= 0) {
    Serial.println("0 %");
}
else if(soilmoisturepercent > 0 && soilmoisturepercent < 100) {
    Serial.print(soilmoisturepercent);
    Serial.println("%");
}
```

**Propósito:**
- Limita la visualización a valores válidos (0-100%)
- Maneja casos extremos donde el mapeo puede exceder límites
- Proporciona feedback visual constante al usuario

#### Paso 5: Temporización

```cpp
delay(250);
```

**Análisis:**
- Espera 250 milisegundos (0.25 segundos) entre lecturas
- Frecuencia de muestreo: 4 veces por segundo
- Balance entre:
  - ✅ Respuesta rápida a cambios de humedad
  - ✅ Reducción de ruido en lecturas
  - ✅ Menor consumo de energía

**¿Por qué 250ms?**
- **Muy rápido (<100ms)**: Ruido en las lecturas, consumo alto
- **Óptimo (250ms)**: Buen balance para aplicaciones de riego
- **Muy lento (>5000ms)**: Respuesta tardía, podría sobre-regar

## ⚡ Especificaciones Técnicas

### Arduino

| Parámetro | Valor |
|-----------|-------|
| Voltaje de Operación | 5V |
| Voltaje de Entrada Recomendado | 7-12V |
| Pines de E/S Digitales | 14 (de los cuales 6 PWM) |
| Pines de Entrada Analógica | 6 (A0-A5) |
| Resolución ADC | 10 bits (0-1023) |
| Corriente Máxima por Pin | 40mA |
| Frecuencia de Reloj | 16MHz |

### Sensor de Humedad del Suelo

**Sensor Resistivo:**
| Parámetro | Valor Típico |
|-----------|--------------|
| Voltaje de Operación | 3.3V - 5V |
| Corriente de Operación | 35mA |
| Rango de Salida | 0V - 3V |
| Tiempo de Respuesta | <1s |

**Sensor Capacitivo (Recomendado):**
| Parámetro | Valor Típico |
|-----------|--------------|
| Voltaje de Operación | 3.3V - 5.5V |
| Corriente de Operación | 5mA |
| Rango de Salida | 1.2V - 2.3V |
| Ventaja | No se corroe |

### Módulo Relé

| Parámetro | Especificación |
|-----------|----------------|
| Voltaje de Control | 5V DC |
| Corriente de Control | 15-20mA |
| Voltaje de Carga Máximo | 250V AC / 30V DC |
| Corriente de Carga Máxima | 10A |
| Tipo de Contacto | SPDT (COM, NO, NC) |
| Tiempo de Activación | ~10ms |

### Bomba de Agua

**Bomba Sumergible 5V:**
| Parámetro | Valor |
|-----------|-------|
| Voltaje | 3-5V DC |
| Corriente | 100-220mA |
| Caudal | 80-120 L/h |
| Altura Máxima | 40-80cm |
| Conexión | Cable rojo (+), negro (-) |

## 🔬 Análisis de Consumo Energético

### Consumo del Sistema Completo

```
Componente              | Corriente | Voltaje | Potencia
------------------------|-----------|---------|----------
Arduino Uno             | 50mA      | 5V      | 0.25W
Sensor Humedad (Resist.)| 35mA      | 5V      | 0.175W
Módulo Relé (bobina)    | 20mA      | 5V      | 0.1W
Bomba 5V (activa)       | 200mA     | 5V      | 1.0W
------------------------|-----------|---------|----------
TOTAL (bomba OFF)       | 105mA     | -       | 0.525W
TOTAL (bomba ON)        | 305mA     | -       | 1.525W
```

**Consumo diario estimado:**
- Asumiendo 2 horas de riego al día:
  - 22h × 0.525W = 11.55 Wh
  - 2h × 1.525W = 3.05 Wh
  - **Total diario: ~14.6 Wh**

**Alimentación recomendada:**
- Adaptador 5V 1A (para bomba de 5V)
- Adaptador 9V 1A + bomba externa 12V (para bombas más potentes)

## 🔧 Optimizaciones Posibles

### 1. Reducir Consumo Energético

```cpp
// Aumentar delay entre lecturas
delay(5000);  // Leer cada 5 segundos en lugar de 0.25s
```

**Impacto:**
- ✅ Reduce consumo de Arduino y sensor
- ⚠️ Respuesta más lenta a cambios

### 2. Mejorar Precisión

```cpp
// Promediar múltiples lecturas
int readSoilMoisture() {
  long sum = 0;
  for(int i = 0; i < 10; i++) {
    sum += analogRead(A0);
    delay(10);
  }
  return sum / 10;
}
```

**Impacto:**
- ✅ Reduce ruido en las lecturas
- ✅ Mayor estabilidad
- ⚠️ Mayor tiempo de lectura

### 3. Añadir Protección Anti-Cortocircuito

```cpp
// Verificar lectura del sensor antes de actuar
if(soilMoistureValue > 0 && soilMoistureValue < 1023) {
  // Lectura válida, proceder con control
} else {
  // Error en sensor, apagar bomba por seguridad
  digitalWrite(9, LOW);
  Serial.println("ERROR: Sensor desconectado");
}
```

### 4. Implementar Modo de Bajo Consumo

```cpp
#include <avr/sleep.h>

void loop() {
  // Leer y controlar
  
  // Dormir entre lecturas
  set_sleep_mode(SLEEP_MODE_PWR_DOWN);
  sleep_enable();
  sleep_mode();  // Entra en modo bajo consumo
}
```

## 📊 Diagramas de Tiempo

### Ciclo de Operación Típico

```
Tiempo (s):  0    5   10   15   20   25   30   35   40
             |    |    |    |    |    |    |    |    |
Humedad %:   35───38───42───46───51───52───52───51───50

Bomba:       ON═══ON═══ON═══ON═══OFF══OFF══OFF══OFF══OFF
             
Estado:      Seco      →    Zona   →    Húmedo
                          Neutra
```

### Temporización de Lectura

```
Loop Iteration:  1        2        3        4
                 |        |        |        |
Tiempo (ms):     0───250──500──750──1000──1250
                 
Actividad:      Read     Read     Read     Read
                Map      Map      Map      Map
                Control  Control  Control  Control
                Print    Print    Print    Print
                Delay    Delay    Delay    Delay
```

## 🧪 Ecuaciones y Cálculos

### Mapeo Lineal

La conversión de valor ADC a porcentaje usa interpolación lineal:

**Fórmula general:**
```
y = m × x + b

donde:
m = (y₂ - y₁) / (x₂ - x₁)
b = y₁ - m × x₁
```

**Aplicado a nuestro caso:**
```
Porcentaje = m × ValorRaw + b

m = (100 - 0) / (WaterValue - AirValue)
  = 100 / (250 - 550)
  = 100 / -300
  = -0.333

b = 0 - m × AirValue
  = 0 - (-0.333) × 550
  = 183.15

Por lo tanto:
Porcentaje = -0.333 × ValorRaw + 183.15
```

**Verificación:**
```
Para ValorRaw = 550 (seco):
Porcentaje = -0.333 × 550 + 183.15 = 0%  ✓

Para ValorRaw = 250 (húmedo):
Porcentaje = -0.333 × 250 + 183.15 = 100%  ✓
```

### Cálculo de Volumen de Riego

Si conoces el caudal de tu bomba:

**Fórmula:**
```
Volumen (L) = Caudal (L/h) × Tiempo (h)
```

**Ejemplo:**
```
Caudal bomba: 120 L/h
Tiempo de riego promedio: 2 horas/día

Volumen diario = 120 × 2 = 240 litros/día
Volumen mensual = 240 × 30 = 7,200 litros/mes
```

## 📈 Gráfico de Comportamiento del Sistema

### Curva de Respuesta

```
Humedad (%)
100 |                    _______________
    |                   /
 50 |        ┌─────────┘
    |        │   Zona
 40 |────────┘   Histéresis
    |    
  0 |_____|_____|_____|_____|_____|_____
    0     600   1200  1800  2400  3000  Tiempo (s)
    
Bomba
ON  |████████████████░░░░░░░░░░░░░░░░░░
OFF |░░░░░░░░░░░░░░░░████████████████████
```

**Leyenda:**
- █ Bomba encendida
- ░ Bomba apagada
- La humedad sube cuando la bomba está ON
- La bomba se apaga al llegar a 50%
- La bomba no se reenciende hasta bajar de 40%

## 🎯 Casos de Uso

### Caso 1: Jardín Exterior
```
Configuración recomendada:
- Umbral bajo: 35% (suelo más seco aceptable)
- Umbral alto: 50%
- Delay: 1000ms (lectura cada segundo)
- Tipo sensor: Capacitivo (resistente a intemperie)
```

### Caso 2: Plantas de Interior
```
Configuración recomendada:
- Umbral bajo: 45% (suelo más húmedo)
- Umbral alto: 60%
- Delay: 250ms (respuesta rápida)
- Tipo sensor: Cualquiera
```

### Caso 3: Huerto de Hortalizas
```
Configuración recomendada:
- Umbral bajo: 40%
- Umbral alto: 55%
- Delay: 500ms
- Considerar: Múltiples sensores para diferentes zonas
```

## 🔍 Debugging y Monitoreo

### Interpretación de Valores Serial

**Valores normales:**
```
450          ← Valor ADC raw
33%          ← Porcentaje calculado
seco, Pump turning on
```

**Sensor desconectado:**
```
1023         ← Valor máximo (pin flotante)
-157%        ← Fuera de rango
```

**Sensor en cortocircuito:**
```
0            ← Valor mínimo
183%         ← Fuera de rango
```

### Comandos de Diagnóstico

Para facilitar el debugging, puedes añadir más información:

```cpp
Serial.print("Raw: ");
Serial.print(soilMoistureValue);
Serial.print(" | %: ");
Serial.print(soilmoisturepercent);
Serial.print(" | Bomba: ");
Serial.println(digitalRead(9) ? "ON" : "OFF");
```

**Salida esperada:**
```
Raw: 450 | %: 33 | Bomba: ON
Raw: 452 | %: 32 | Bomba: ON
Raw: 348 | %: 67 | Bomba: OFF
```

## 📝 Notas Finales

### Ventajas del Sistema

✅ **Simplicidad**: Código fácil de entender y modificar
✅ **Eficiencia**: Consumo energético bajo
✅ **Autonomía**: Funciona sin intervención humana
✅ **Económico**: Componentes accesibles y baratos
✅ **Escalable**: Fácil de expandir con más funciones

### Limitaciones

⚠️ **Sensor único**: Solo monitorea un punto del suelo
⚠️ **Sin almacenamiento**: No guarda histórico de datos
⚠️ **Control básico**: No considera factores climáticos
⚠️ **Sin notificaciones**: No alerta sobre problemas
⚠️ **Dependiente**: Requiere fuente de energía constante

### Recomendaciones de Mantenimiento

**Mensual:**
- Limpiar el sensor de humedad
- Verificar conexiones eléctricas
- Comprobar funcionamiento de la bomba

**Trimestral:**
- Re-calibrar sensor si es necesario
- Revisar desgaste del relé
- Limpiar filtro de la bomba

**Anual:**
- Reemplazar sensor (si es resistivo)
- Verificar calidad del agua en depósito
- Actualizar código si hay mejoras

---

**Documentación Técnica v1.0**  
*Última actualización: Noviembre 2024*
