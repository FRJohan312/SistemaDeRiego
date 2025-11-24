# 🚀 Guía de Inicio Rápido - Sistema de Riego Automático

Esta guía te permitirá poner en marcha tu sistema de riego en **15 minutos**.

## 📦 ¿Qué necesitas?

- ✅ Arduino Uno/Nano
- ✅ Sensor de humedad del suelo
- ✅ Módulo relé 5V
- ✅ Bomba de agua
- ✅ Cable USB
- ✅ Cables jumper
- ✅ Computadora con Arduino IDE

## ⚡ Instalación en 5 Pasos

### 1️⃣ Conectar el Hardware (5 minutos)

**Sensor de Humedad:**
```
VCC → 5V (Arduino)
GND → GND (Arduino)
A0  → Pin A0 (Arduino)
```

**Módulo Relé:**
```
VCC → 5V (Arduino)
GND → GND (Arduino)
IN  → Pin 9 (Arduino)
```

**Bomba de Agua:**
```
(+) → Fuente de alimentación (+)
(-) → Relé NO (Normalmente Abierto)
Relé COM → Fuente de alimentación (-)
```

### 2️⃣ Instalar Arduino IDE (2 minutos)

1. Descarga desde: https://www.arduino.cc/en/software
2. Instala el programa
3. Conecta el Arduino via USB

### 3️⃣ Cargar el Código (3 minutos)

1. Abre Arduino IDE
2. Abre el archivo `sistema de riego.ino`
3. Selecciona: `Herramientas → Placa → Arduino Uno`
4. Selecciona: `Herramientas → Puerto → COM#`
5. Haz clic en **Subir** (→)

### 4️⃣ Calibrar el Sensor (3 minutos)

1. Abre el Monitor Serial (Ctrl+Shift+M)
2. Configura a **9600 baud**

**Calibración en aire:**
- Deja el sensor al aire
- Anota el valor mostrado (ej: 550)
- Edita en el código: `const int AirValue = 550;`

**Calibración en agua:**
- Sumerge el sensor en agua (solo las sondas)
- Anota el valor mostrado (ej: 250)
- Edita en el código: `const int WaterValue = 250;`

3. Vuelve a subir el código

### 5️⃣ ¡Listo! Inserta en el Suelo (2 minutos)

1. Inserta el sensor en la tierra de tu planta
2. Coloca la bomba en el depósito de agua
3. ¡El sistema ya está funcionando automáticamente!

## 🎛️ Configuración Rápida

### Ajustar Cuándo Riega

En el código, cambia estos valores:

```cpp
if (soilmoisturepercent < 40)  // Enciende bomba cuando < 40%
if (soilmoisturepercent > 50)  // Apaga bomba cuando > 50%
```

**Recomendaciones:**
- 🌵 Cactus/Suculentas: 20% min, 30% max
- 🌿 Plantas normales: 40% min, 50% max  
- 🌱 Plantas tropicales: 50% min, 60% max

## 📺 Monitor Serial - ¿Qué Significa?

```
450          → Valor del sensor (0-1023)
35%          → Humedad del suelo
seco, Pump turning on   → Bomba activada
mojado, Pump turning off → Bomba desactivada
```

## 🆘 Resolución Rápida de Problemas

| Problema | Solución |
|----------|----------|
| La bomba no enciende | Verifica conexión del relé al pin 9 |
| Valores extraños | Re-calibra el sensor |
| No aparece nada en Serial | Verifica que el puerto COM sea correcto |
| La bomba no para | Ajusta el umbral superior (>50) |

## 🔥 Tips Importantes

> [!WARNING]
> - **NO** conectes la bomba directo al Arduino, usa siempre el relé
> - **NO** sumerjas completamente el sensor, solo las puntas metálicas

> [!TIP]
> - Para ver los valores en tiempo real, mantén abierto el Monitor Serial
> - Si la bomba enciende/apaga muy rápido, aumenta la diferencia entre 40% y 50%

## 📚 Más Información

- **Manual completo:** Ver `README.md`
- **Detalles técnicos:** Ver `DOCUMENTACION_TECNICA.md`
- **Ayuda:** Revisa la sección de Troubleshooting en README.md

---

**¡Disfruta de tu sistema de riego automático! 🌱💧**

*Si tienes dudas, consulta la documentación completa*
