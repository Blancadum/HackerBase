# 🔓 CajeroSeguro - Sistema Anti-Hacker

![Hackers Intentando Hackear](piratas.jpg)

## 🎯 ¿Qué es?

Una versión **épica y cómica** del sistema de cajero automático que incorpora un **sistema de seguridad anti-hacker** con:

- ✅ **Defensa contra intentos de fraude**
- 😂 **Easter eggs hilarantes**
- 🚨 **Bloqueos dramáticos**
- 🎮 **Minijuego de seguridad**
- 💀 **Mensajes de error cómicos**

---

## 🔐 Características Principales

### 1️⃣ Sistema de Intentos Fallidos

```
PIN INCORRECTO
Intentos restantes: 3 ❌ ❌ ⚪ ⚪

Después de 3 fallos:
╔════════════════════════════════════╗
║      🚨 CUENTA BLOQUEADA 🚨        ║
║  ¿Olvidaste el PIN? Pues yo también║
║  Llama al 666-CUENTA-PERDIDA       ║
╚════════════════════════════════════╝
```

### 2️⃣ Easter Eggs Anti-Hacker

Según lo que intente hacer el usuario:

| Intento | Respuesta Cómica |
|---------|------------------|
| PIN = "1234" | "🎩 Como la mitad del planeta..." |
| PIN = "contraseña" | "🤦 Acabas de poner CONTRASEÑA como PIN" |
| Sacar €0 | "🎩 Ni siquiera el aire cuesta eso" |
| Sacar más que saldo | "💸 Tendrías que vender un riñón" |
| Usar SQL injection | "😏 Conozco a Kevin Mitnick y tú no eres él" |
| PIN = "0000" | "🚨 ALERTA: ¡¡¡CLARO!!! El PIN es 0000" |

### 3️⃣ Detección de Fraude

El sistema detecta patrones sospechosos:

```java
// Patrones detectados:
- Múltiples intentos en poco tiempo
- Montos sospechosos (0, negativos, gigantes)
- Contraseñas débiles
- Intentos de inyección SQL
- Palabras reservadas como PIN
```

### 4️⃣ Mensajes de Bloqueo Épicos

```
🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨
║   ¡¡¡INTENTO DE HACKEO DETECTADO!!!  ║
║                                      ║
║   Se han activado las defensas:      ║
║   ✓ Trituradora de dinero           ║
║   ✓ Llamada a la policía (fake)     ║
║   ✓ Emisión de rayos láser           ║
║   ✓ Notificación a tu abuela         ║
║                                      ║
║   Cuenta bloqueada por 24 horas      ║
║   (O hasta que regreses con dinero)  ║
🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨🚨
```

---

## 📋 Estructura del Proyecto

```
HackerBase/
├── README.md
├── piratas.jpg
│
└── src/
    ├── Cuenta.java           ← Clase de cuenta con validaciones
    ├── Cajero.java           ← Sistema principal con defensa
    ├── SistemaSeguridad.java ← Detector de fraude
    ├── EasterEggs.java       ← Respuestas cómicas
    └── Main.java             ← Menú principal
```

---

## 🔄 Pasos para Resolver

### **Paso 1: Clase Cuenta**

Atributos:
- `titular` (String)
- `PIN` (String) - validar que no sea débil
- `saldo` (double)
- `intentosFallidos` (int) - contador de fallos
- `bloqueada` (boolean)

Métodos:
- `validarPIN(String pin)` - verifica PIN
- `esbloqueada()` - retorna estado
- `bloquear()` - bloquea la cuenta
- `resetearIntentos()` - reset tras éxito
- `incrementarIntentos()` - suma intento fallido

---

### **Paso 2: Clase SistemaSeguridad**

Métodos:
- `detectarFraude(String intento)` - analiza intento
- `esContraseñaDebil(String pin)` - valida seguridad
- `contieneInyeccionSQL(String texto)` - detecta SQL
- `esMontosospechoso(double monto, double saldo)` - detecta montos raros
- `obtenerRiesgo(String intento)` - retorna nivel riesgo

---

### **Paso 3: Clase EasterEggs**

Métodos que retornan strings cómicos:

```java
public static String responderAPIN(String pin) {
    if (pin.equals("1234")) return "🎩 Como la mitad del planeta...";
    if (pin.equals("0000")) return "🚨 ¡¡¡CLARO!!! El PIN es 0000";
    if (pin.equals("contraseña")) return "🤦 Acabas de poner CONTRASEÑA";
    // ... más casos
}

public static String responderAMonto(double monto, double saldo) {
    if (monto == 0) return "🎩 Ni siquiera el aire cuesta eso";
    if (monto > saldo * 100) return "💸 Tendrías que vender un riñón";
    // ... más casos
}
```

---

### **Paso 4: Clase Cajero**

Método principal `operacion()`:

```java
public void operacion() {
    if (cuenta.esbloqueada()) {
        mostrarMensajeBloqueo();
        return;
    }

    String pin = pedirPIN();
    SistemaSeguridad seg = new SistemaSeguridad();

    // DEFENSA 1: Detector de fraude
    String riesgo = seg.detectarFraude(pin);
    if (!riesgo.equals("BAJO")) {
        System.out.println(EasterEggs.responderAlFraude(riesgo));
        cuenta.incrementarIntentos();

        if (cuenta.intentosFallidos >= 3) {
            cuenta.bloquear();
            mostrarMensajeBloqueoDramático();
        }
        return;
    }

    // DEFENSA 2: Validación PIN
    if (!cuenta.validarPIN(pin)) {
        System.out.println("❌ PIN INCORRECTO");
        System.out.println(EasterEggs.responderAIntento(cuenta.intentosFallidos));
        cuenta.incrementarIntentos();
        // ... bloquear si necesario
        return;
    }

    // PIN CORRECTO → Proceder con operaciones
    cuenta.resetearIntentos();
    // ... resto de operaciones
}
```

---

### **Paso 5: Menú Principal (Main.java)**

```
╔════════════════════════════════════╗
║    🏦 CAJERO SEGURO - ANTI-HACKER  ║
║════════════════════════════════════║
║ 1. Sacar dinero                    ║
║ 2. Ingresar dinero                 ║
║ 3. Ver saldo                       ║
║ 4. Cambiar PIN                     ║
║ 5. Intentar hackear (Easter egg)   ║
║ 6. Salir                           ║
╚════════════════════════════════════╝
```

---

## 🎮 Casos de Prueba Divertidos

### Test 1: El Hacker Novato
```
PIN incorrecto: 0000
→ "🚨 ¡¡¡CLARO!!! El PIN es 0000"

PIN incorrecto: 1234
→ "🎩 Como la mitad del planeta..."

PIN incorrecto: admin
→ "😏 Conozco a Kevin Mitnick y tú no eres él"

3 intentos fallidos:
→ CUENTA BLOQUEADA CON MENSAJE ÉPICO
```

### Test 2: El SQL Injection
```
Intenta: "123' OR '1'='1"
→ "😏 Conozco a Kevin Mitnick y tú no eres él"
```

### Test 3: Los Easter Eggs
```
Sacar €0      → "🎩 Ni siquiera el aire cuesta eso"
Sacar €999999 → "💸 Tendrías que vender un riñón"
PIN="contraseña" → "🤦 Acabas de poner CONTRASEÑA"
```

---

## 🎨 Mensajes ASCII Cómicos

```
Para cuenta bloqueada:
╔════════════════════════════════════╗
║      🚨 CUENTA BLOQUEADA 🚨        ║
║   ¿Olvidaste el PIN? Pues yo también║
║   Llama al 666-CUENTA-PERDIDA      ║
║                                    ║
║   Tiempo de bloqueo: 24 horas      ║
║   (O cuando consigas ayuda de      ║
║    Kevin Mitnick, lo que sea)      ║
╚════════════════════════════════════╝

Para fraude detectado:
      (╯°□°)╯︵ ┻━┻
    ¡¡¡HACKEO DETECTADO!!!
      _________________
     |  TRITURADORA ACTIVADA  |
     |  POLICIA EN CAMINO     |
     |  RAYOS LASER LISTOS    |
     |__________________|
```

---

## 📊 Niveles de Riesgo

| Nivel | Condición | Acción |
|-------|-----------|--------|
| **BAJO** | PIN correcto, monto normal | Permitir operación |
| **MEDIO** | PIN débil, monto sospechoso | Advertencia + 1 intento |
| **ALTO** | SQL injection, muchos intentos | Bloqueo inmediato |
| **CRÍTICO** | 3+ intentos fallidos | Bloqueo 24h con aviso épico |

---

## ✨ Conceptos Clave

| Concepto | Dónde | Por qué |
|----------|-------|--------|
| **Validación** | SistemaSeguridad | Detectar ataques |
| **Excepciones** | Todas las clases | Manejo de errores |
| **Encapsulación** | Cuenta | Proteger datos |
| **Lógica condicional** | Cajero | Tomar decisiones |
| **Easter eggs** | EasterEggs | Diversión + educación |

---

## 🚀 Próximos Pasos

### Para Aprender
1. Lee `SistemaSeguridad.java` (cómo detectar fraude)
2. Lee `EasterEggs.java` (cómo responder con humor)
3. Implementa casos de prueba del apartado anterior
4. Ejecuta `Main.java` e intenta "hackear"

### Para Mejorar
- [ ] Agregar más Easter eggs
- [ ] Crear sistema de reintentos con timeout
- [ ] Implementar bloqueo temporal (no 24h completas)
- [ ] Agregar bitácora de intentos fallidos
- [ ] Crear niveles de dificultad

---

## 🎓 Lo que Aprenderás

✅ Validación de entrada
✅ Detección de patrones maliciosos
✅ Manejo de intentos fallidos
✅ Encapsulación y seguridad
✅ Lógica condicional avanzada
✅ Programación defensiva
✅ Humor en código (¡importante!)

---

## 🎯 Meta Final

Después de este proyecto, podrás:

✅ Implementar sistemas básicos de seguridad
✅ Validar entrada del usuario
✅ Detectar patrones de ataque
✅ Encapsular datos sensibles
✅ Crear sistemas robustos contra errores
✅ ¡Entender por qué "1234" es un mal PIN!

---

**¡A hackear responsablemente!** 🔐😂

Empezando por: implementar `SistemaSeguridad.java`
