# 🎛️ Acordeón de Instrucciones — MSP430FR4133

> [!NOTE]
> Referencia rápida extraída del **código real** de los proyectos **Practica1, Programa2–Programa7** del curso de Sistemas Digitales con Microcontroladores (UAM Azcapotzalco, Trimestre 26P).
> Autor de los proyectos: **Cristian Emanuel Ceron Franco**

---

## 📋 Resumen de Proyectos Analizados

| Proyecto | Descripción | Módulos Usados |
|----------|------------|----------------|
| **Practica1** | LED parpadeante (blink) con retardo por software | GPIO, WDT |
| **Programa2** | LED toggle con estructura modular (botones configurados pero sin usar) | GPIO, WDT |
| **Programa3** | Control de LEDs y relevador con **interrupciones de puerto** y bandera | GPIO, WDT, Interrupciones P2 |
| **Programa3b** | Control de LEDs y relevador con **toggle por flanco** (una sola interrupción) | GPIO, WDT, Interrupciones P2 |
| **Programa4** | LEDs + **sistema de reloj** a 8 MHz (DCO) con salidas de reloj en pines | GPIO, WDT, CS |
| **Programa5** | LEDs con **WDT como temporizador** + divisores de reloj (MCLK 1 MHz, SMCLK 125 kHz) | GPIO, WDT (modo intervalo), CS |
| **Programa6** | LEDs con **Timer A1** generando PWM + interrupción periódica | GPIO, WDT, CS, Timer_A1 |
| **Programa7** | Lectura **ADC de 10 bits** disparada por Timer A1 + cálculo de voltaje | GPIO, WDT, CS, Timer_A1, ADC |

---

## 1️⃣ Watchdog Timer (WDT)

### Detener el WDT (todos los programas)

```c
WDTCTL = WDTPW | WDTHOLD;   // Detener el watchdog timer
```

| Instrucción / Macro | ¿Qué hace? | ¿Para qué sirve? |
|---------------------|-------------|-------------------|
| `WDTCTL` | **Registro de control** del Watchdog Timer | Controla el modo de operación del WDT. |
| `WDTPW` | **Contraseña de escritura** (`0x5A00`) | Es **obligatoria** para escribir en `WDTCTL`. Sin ella, el micro se reinicia. |
| `WDTHOLD` | **Detiene** el contador del WDT | Evita que el WDT reinicie el microcontrolador. Se usa al **inicio de todos** los programas. |

### WDT como Temporizador de Intervalos (Programa5)

```c
void WDT_Init(void)
{
    WDTCTL = WDTPW | WDTHOLD;                           // Detener el WDT
    WDTCTL = WDTPW | (WDTCTL & 0x00FF) | WDTTMSEL;      // Modo temporizador
    WDTCTL = WDTPW | (WDTCTL & 0x00FF) & ~(WDTSSEL_3);  // Fuente = SMCLK
    WDTCTL = WDTPW | (WDTCTL & 0x00FF) | WDTIS_4;       // Divisor → 250 ms
    SFRIFG1 &= ~WDTIFG;                                  // Limpiar bandera
    SFRIE1 |= WDTIE;                                     // Habilitar interrupción
    WDTCTL = WDTPW | (WDTCTL & 0x00FF) | WDTCNTCL;      // Limpiar contador
    WDTCTL = WDTPW | (WDTCTL & 0x00FF) & ~(WDTHOLD);    // Habilitar WDT
}
```

| Instrucción | ¿Qué hace? | ¿Para qué sirve? |
|-------------|-------------|-------------------|
| `WDTCTL & 0x00FF` | Preserva los **bits bajos** del registro | **Patrón clave**: al escribir `WDTPW`, se deben mantener los bits anteriores usando esta máscara. |
| `WDTTMSEL` | Cambia a **modo temporizador de intervalos** | El WDT genera interrupciones periódicas en vez de reiniciar el micro. |
| `WDTSSEL_3` | Máscara para los bits de selección de reloj | Se usa con `& ~()` para limpiar y luego seleccionar SMCLK (por defecto). |
| `WDTIS_4` | Divisor de frecuencia del WDT | Genera un periodo de **250 ms** con SMCLK. |
| `SFRIFG1 &= ~WDTIFG` | **Limpia** la bandera de interrupción del WDT | Evita interrupciones espurias al configurar. |
| `SFRIE1 \|= WDTIE` | **Habilita** la interrupción del WDT | Permite que el WDT genere una ISR al desbordar. |
| `WDTCNTCL` | **Limpia el contador** del WDT | Reinicia la cuenta a 0. |
| `& ~(WDTHOLD)` | **Reactiva** el WDT (quita el HOLD) | El WDT comienza a contar. |

### ISR del WDT (Programa5)
```c
#pragma vector = WDT_VECTOR
__interrupt void WDT_ISR(void)
{
    Bandera = 1;    // Señala al bucle principal que pasó el intervalo
}
```

---

## 2️⃣ GPIO — Puertos de Entrada/Salida

### Registros de Dirección (`PxDIR`)

```c
P1DIR |= BIT0;                         // P1.0 → SALIDA (LED rojo)
P7DIR |= (BIT0|BIT1|BIT2|BIT3|BIT4);   // P7.0-P7.4 → SALIDAS múltiples
P2DIR &= ~(BIT0|BIT1|BIT2|BIT3|BIT4|BIT5); // P2.0-P2.5 → ENTRADAS
P8DIR &= ~BIT0;                        // P8.0 → ENTRADA (para ADC)
```

| Instrucción | ¿Qué hace? | ¿Para qué sirve? |
|-------------|-------------|-------------------|
| `PxDIR \|= BITn` | Configura el pin `Px.n` como **salida** | Para controlar LEDs, relevadores, señales digitales. |
| `PxDIR &= ~BITn` | Configura el pin `Px.n` como **entrada** | Para leer botones, sensores, señales analógicas. |
| `PxDIR \|= (BITa\|BITb\|...)` | Configura **múltiples pines** como salida | Configuración eficiente de varios pines en una instrucción. |

### Registros de Salida (`PxOUT`)

```c
P1OUT |= BIT0;      // Pin P1.0 → ALTO (1)  → LED ON
P1OUT &= ~BIT0;     // Pin P1.0 → BAJO (0)  → LED OFF
P1OUT ^= BIT0;      // Pin P1.0 → TOGGLE    → Cambia de estado
P7OUT &= ~(BIT0|BIT1|BIT2|BIT3|BIT4|BIT5);  // Múltiples pines → BAJO
```

| Instrucción | ¿Qué hace? | ¿Para qué sirve? |
|-------------|-------------|-------------------|
| `PxOUT \|= BITn` | Pone el pin en **alto (1)** | Encender LED, activar relevador. |
| `PxOUT &= ~BITn` | Pone el pin en **bajo (0)** | Apagar LED, desactivar relevador. |
| `PxOUT ^= BITn` | **Toggle (XOR)** — invierte el estado | Hacer parpadear sin conocer el estado actual. |

> [!TIP]
> Cuando un pin está configurado como **entrada**, `PxOUT` determina el tipo de **resistencia interna**: `1` = pull-up, `0` = pull-down.

### Registros de Entrada (`PxIN`)

```c
if ((P2IFG & INT1) == INT1)    // ¿La bandera de interrupción BIT4 está activa?
```

| Instrucción | ¿Qué hace? | ¿Para qué sirve? |
|-------------|-------------|-------------------|
| `PxIN & BITn` | **Lee** el estado lógico del pin `Px.n` | Detectar si un botón está presionado (polling). |

### Resistencias Internas (`PxREN`)

```c
P2REN |= (BIT0|BIT1|BIT2|BIT3|BIT4|BIT5);  // Habilitar resistencias en P2.0-P2.5
P2OUT |= (BIT0|BIT1|BIT2|BIT3|BIT4|BIT5);  // Configurar como pull-UP
```

| Instrucción | ¿Qué hace? | ¿Para qué sirve? |
|-------------|-------------|-------------------|
| `PxREN \|= BITn` | **Habilita** la resistencia interna del pin | Evita que un pin de entrada "flote" (estado indefinido). **Esencial para botones.** |
| `PxOUT \|= BITn` (con REN) | Configura resistencia **pull-up** | El pin lee `1` por defecto; al presionar el botón (a GND) lee `0`. |

### Selección de Función Alternativa (`PxSEL0`, `PxSEL1`)

```c
// Salidas de reloj para medición con osciloscopio (Programa4):
P1SEL0 |= BIT4;    // P1.4 → función periférica MCLK
P8SEL0 |= BIT1;    // P8.1 → función periférica ACLK

// Salida de Timer A1 (PWM) (Programa6):
P4SEL0 |= BIT0;    // P4.0 → función periférica TA1.1

// Entrada analógica del ADC (Programa7):
P8SEL0 |= BIT0;    // P8.0 → función periférica ADC canal A8
```

| Instrucción | ¿Qué hace? | ¿Para qué sirve? |
|-------------|-------------|-------------------|
| `PxSEL0 \|= BITn` | Selecciona la **función alternativa** del pin | Asignar señales de reloj, salidas de timer (PWM), entradas de ADC a pines específicos. |

### Habilitación del Módulo GPIO (`PM5CTL0`)

```c
PM5CTL0 &= ~LOCKLPM5;    // Desbloquear los puertos GPIO
```

| Instrucción | ¿Qué hace? | ¿Para qué sirve? |
|-------------|-------------|-------------------|
| `PM5CTL0 &= ~LOCKLPM5` | Desactiva el modo de **alta impedancia** por defecto | **Obligatorio** después del reset. Sin esto, los pines GPIO **no funcionan**. |

> [!CAUTION]
> Si olvidas `PM5CTL0 &= ~LOCKLPM5`, ningún pin GPIO funcionará aunque lo hayas configurado correctamente. Es el error más común en programas nuevos del MSP430FR4133.

### Habilitación de Entrada Analógica (`SYSCFG2`)

```c
SYSCFG2 |= ADCPCTL8;    // Habilitar la entrada analógica A8 (Programa7)
```

| Instrucción | ¿Qué hace? | ¿Para qué sirve? |
|-------------|-------------|-------------------|
| `SYSCFG2 \|= ADCPCTLn` | Habilita el pin como **entrada analógica** | Desconecta el buffer digital del pin para permitir lecturas analógicas precisas del ADC. |

---

## 3️⃣ Interrupciones de Puerto

### Configuración (Programa3)

```c
// En GPIO_Init():
P2IES |= INT1;       // Interrupción en flanco de BAJADA (↓) para BIT4
P2IE  |= INT1;       // Habilitar interrupción en P2.4

P2IFG &= ~INT1;      // Limpiar bandera de interrupción

// En main():
__bis_SR_register(GIE);   // Habilitar interrupciones globales
```

| Instrucción | ¿Qué hace? | ¿Para qué sirve? |
|-------------|-------------|-------------------|
| `PxIES \|= BITn` | Configura detección en **flanco de bajada** (1→0) | Detectar cuando se **presiona** un botón (activo bajo con pull-up). |
| `PxIES &= ~BITn` | Configura detección en **flanco de subida** (0→1) | Detectar cuando se **suelta** un botón (usado en Programa3b para toggle). |
| `PxIE \|= BITn` | **Habilita** la interrupción individual del pin | El micro ejecutará la ISR cuando ocurra el evento en ese pin. |
| `PxIFG &= ~BITn` | **Limpia** la bandera de interrupción | **Obligatorio** en la inicialización y dentro de la ISR. Si no se limpia, la interrupción se repite infinitamente. |
| `PxIFG & BITn` | **Verifica** si la bandera de un pin específico está activa | Dentro de la ISR, permite identificar **cuál pin** generó la interrupción. |
| `__bis_SR_register(GIE)` | Activa el bit **GIE** (Global Interrupt Enable) | Permite que **todas** las interrupciones configuradas funcionen. |

### ISR con identificación de fuente (Programa3)

```c
#pragma vector = PORT2_VECTOR
__interrupt void PORT2_ISR(void)
{
    if((P2IFG & INT1) == INT1)    // ¿Fue la interrupción del botón 1 (P2.4)?
    {
        Bandera = 1;
        P2IFG &= ~INT1;           // Limpiar bandera
    }
    if((P2IFG & INT2) == INT2)    // ¿Fue la interrupción del botón 2 (P2.5)?
    {
        Bandera = 2;
        P2IFG &= ~INT2;           // Limpiar bandera
    }
}
```

### ISR con cambio dinámico de flanco (Programa3b)

```c
#pragma vector = PORT2_VECTOR
__interrupt void PORT2_ISR(void)
{
    if(Bandera == 0)
    {
        Bandera = 1;
        P2IFG &= ~INT1;
        P2IES |= INT1;     // Cambiar a flanco de bajada
    }
    if(Bandera == 1)
    {
        Bandera = 0;
        P2IFG &= ~INT1;
        P2IES &= ~INT1;    // Cambiar a flanco de subida
    }
}
```

> [!TIP]
> **Programa3b** demuestra cómo alternar entre flancos de subida y bajada dentro de la ISR para crear un comportamiento de **toggle** con un solo botón.

| Elemento | ¿Qué hace? | ¿Para qué sirve? |
|----------|-------------|-------------------|
| `#pragma vector = PORT2_VECTOR` | Asocia la función con la **tabla de vectores** del Puerto 2 | Le dice al compilador qué función ejecutar cuando hay interrupción en el Puerto 2. |
| `__interrupt` | Marca la función como **ISR** | El compilador genera código para guardar/restaurar registros automáticamente. |

---

## 4️⃣ Sistema de Reloj (Clock System — CS)

### Configuración de la FRAM

```c
FRCTL0 = FRCTLPW | NWAITS_1;
```

| Instrucción | ¿Qué hace? | ¿Para qué sirve? |
|-------------|-------------|-------------------|
| `FRCTL0` | **Registro de control** de la FRAM | Configura estados de espera de la memoria FRAM. |
| `FRCTLPW` | **Contraseña** del controlador FRAM | Obligatoria para escribir en registros FRAM. |
| `NWAITS_1` | Configura **1 wait state** | La FRAM necesita tiempo extra cuando el reloj supera 8 MHz. **Debe configurarse ANTES** de subir la frecuencia. |

### Configuración del FLL y DCO (código real de los proyectos)

```c
__bis_SR_register(SCG0);                    // Deshabilitar el FLL
CSCTL3 = SELREF__XT1CLK;                   // Fuente de referencia del FLL = XT1
CSCTL3 |= FLLREFDIV_0;                     // Divisor de referencia = ÷1
CSCTL0 = 0x0000;                           // Limpiar registros DCO y MOD
CSCTL1 &= ~(DCORSEL_7);                    // Limpiar bits de rango del DCO
CSCTL1 |= DCORSEL_3;                       // Rango del DCO = 8 MHz
CSCTL2 = FLLD_0 + 243;                     // Multiplicador: (243+1) × 32768 ≈ 8 MHz
__delay_cycles(3);                          // Esperar estabilización
__bic_SR_register(SCG0);                    // Habilitar el FLL
while(CSCTL7 & (FLLUNLOCK0 | FLLUNLOCK1)); // Esperar enganche del FLL
```

| Instrucción | ¿Qué hace? | ¿Para qué sirve? |
|-------------|-------------|-------------------|
| `__bis_SR_register(SCG0)` | **Desactiva** el FLL (System Clock Generator off) | **Obligatorio** antes de modificar registros del FLL para evitar inestabilidad. |
| `CSCTL3` | **Registro de control 3** del CS | Configura referencia y divisor del FLL. |
| `SELREF__XT1CLK` | Referencia del FLL = **cristal externo XT1** (32,768 Hz) | Fuente de referencia precisa para el FLL. |
| `SELREF__REFOCLK` | Referencia del FLL = **REFO interno** (~32,768 Hz) | Alternativa interna cuando no hay cristal externo. |
| `FLLREFDIV_0` | Divisor de referencia del FLL = **÷1** | La referencia entra sin dividir al FLL. |
| `CSCTL0 = 0x0000` | **Limpia** los registros DCO y MOD | Reinicia el DCO a su estado base. |
| `CSCTL1 &= ~(DCORSEL_7)` | **Limpia** todos los bits de selección de rango | `DCORSEL_7` es la máscara de todos los bits de rango. |
| `DCORSEL_3` | Rango 3 del DCO = **8 MHz** | Frecuencia nominal del oscilador. |
| `DCORSEL_5` | Rango 5 del DCO = **16 MHz** | Frecuencia más alta disponible. |
| `CSCTL2 = FLLD_0 + 243` | `FLLD_0` = ÷1, multiplicador = **244** | $f_{DCO} = (243+1) \times 32768 = 7,995,392 \approx 8\text{ MHz}$ |
| `__delay_cycles(3)` | Espera **3 ciclos** de reloj | Estabilización mínima del hardware. |
| `__bic_SR_register(SCG0)` | **Reactiva** el FLL | El FLL ajusta el DCO a la frecuencia configurada. |
| `CSCTL7 & (FLLUNLOCK0 \| FLLUNLOCK1)` | Verifica si el FLL está **desbloqueado** | `while` espera hasta que el FLL se **enganche** (frecuencia estable). |

### Asignación de Relojes y Divisores

```c
CSCTL4 |= SELMS__DCOCLKDIV;    // MCLK y SMCLK = DCOCLKDIV
CSCTL4 |= SELA__REFOCLK;       // ACLK = REFO (32,768 Hz)
CSCTL5 |= DIVM_3;              // Divisor MCLK = ÷8
CSCTL5 |= DIVS_3;              // Divisor SMCLK = ÷8
```

| Instrucción | ¿Qué hace? | ¿Para qué sirve? |
|-------------|-------------|-------------------|
| `CSCTL4` | **Registro de control 4** — selección de fuentes | Asigna fuentes a cada reloj del sistema. |
| `SELMS__DCOCLKDIV` | MCLK y SMCLK = **DCOCLKDIV** | Alimenta CPU y periféricos desde el DCO. |
| `SELA__REFOCLK` | ACLK = **REFO** interno (~32,768 Hz) | Reloj auxiliar de baja frecuencia. |
| `SELA__XT1CLK` | ACLK = **cristal externo XT1** (32,768 Hz) | Alternativa más precisa con cristal externo (Programa7). |
| `CSCTL5` | **Registro de control 5** — divisores | Controla los divisores de frecuencia. |
| `DIVM_0` | Divisor MCLK = **÷1** | MCLK = DCO directo. |
| `DIVM_1` | Divisor MCLK = **÷2** | MCLK = DCO/2 (Programa7: 8 MHz/2 = 4 MHz). |
| `DIVM_3` | Divisor MCLK = **÷8** | MCLK = DCO/8 (Programa5: 8 MHz/8 = 1 MHz). |
| `DIVS_1` | Divisor SMCLK = **÷2** | SMCLK = MCLK/2 (Programa4: 8 MHz/2 = 4 MHz). |
| `DIVS_3` | Divisor SMCLK = **÷8** | SMCLK = MCLK/8 (Programa5, Programa6). |

> [!IMPORTANT]
> **Configuraciones de reloj por proyecto:**
>
> | Proyecto | DCO | MCLK | SMCLK | ACLK |
> |----------|-----|------|-------|------|
> | **Programa4** | 8 MHz | 8 MHz (÷1) | 4 MHz (÷2) | 32,768 Hz (REFO) |
> | **Programa5** | 8 MHz | 1 MHz (÷8) | 125 kHz (÷8) | 32,768 Hz (REFO) |
> | **Programa6** | 8 MHz | 8 MHz (÷1) | 1 MHz (÷8) | 32,768 Hz (REFO) |
> | **Programa7** | 8 MHz | 4 MHz (÷2) | 2 MHz (÷2) | 32,768 Hz (XT1) |

### Jerarquía de Relojes del MSP430FR4133

```mermaid
graph LR
    DCO["DCO<br>Oscilador Controlado<br>Digitalmente"] --> FLL["FLL<br>Frequency Locked Loop"]
    XT1["XT1<br>Cristal 32,768 Hz"] --> FLL
    REFO["REFO<br>Oscilador Interno<br>~32,768 Hz"] --> FLL
    
    FLL --> DCOCLKDIV["DCOCLKDIV<br>8-16 MHz"]
    DCOCLKDIV --> DIVM["DIVM<br>Divisor"]
    DIVM --> MCLK["MCLK<br>Master Clock<br>→ CPU"]
    DCOCLKDIV --> DIVS["DIVS<br>Divisor"]
    DIVS --> SMCLK["SMCLK<br>Sub-Main Clock<br>→ Periféricos rápidos"]
    
    XT1 --> ACLK["ACLK<br>Auxiliary Clock<br>→ Timer, WDT, RTC"]
    REFO --> ACLK
    
    style MCLK fill:#2d5016,color:#fff
    style SMCLK fill:#1a3d5c,color:#fff
    style ACLK fill:#5c4d1a,color:#fff
```

---

## 5️⃣ Modos de Bajo Consumo (LPM) e Interrupciones Globales

```c
__bis_SR_register(GIE);                // Solo habilitar interrupciones globales
__bis_SR_register(LPM3_bits | GIE);    // Entrar a LPM3 + habilitar interrupciones
__bic_SR_register_on_exit(LPM3_bits);  // Salir de LPM3 (dentro de ISR)
```

| Instrucción | ¿Qué hace? | ¿Para qué sirve? |
|-------------|-------------|-------------------|
| `GIE` | Bit de **habilitación global de interrupciones** | Sin GIE, ninguna interrupción se ejecuta aunque esté configurada individualmente. |
| `__bis_SR_register(GIE)` | **Habilita** todas las interrupciones | Usado en Programa3, 3b, 5, 6, 7 para activar interrupciones sin entrar a bajo consumo. |
| `__bis_SR_register(LPM3_bits)` | **Entra** al modo **LPM3** | Apaga MCLK y SMCLK. Solo ACLK activo. CPU dormida hasta interrupción. |
| `__bis_SR_register(LPM3_bits \| GIE)` | Entra a **LPM3 con interrupciones** | Combina bajo consumo + habilitación de interrupciones en una instrucción. |
| `__bic_SR_register_on_exit(LPM3_bits)` | **Sale** de LPM3 al retornar de ISR | Restaura MCLK/SMCLK. **Solo válido dentro de una ISR.** |

> [!TIP]
> **Tabla de modos de bajo consumo:**
>
> | Modo | MCLK | SMCLK | ACLK | CPU | Consumo típico |
> |------|------|-------|------|-----|----------------|
> | Activo | ✅ | ✅ | ✅ | ✅ | ~300 µA/MHz |
> | LPM0 | ❌ | ✅ | ✅ | ❌ | ~45 µA |
> | LPM3 | ❌ | ❌ | ✅ | ❌ | ~1.2 µA |
> | LPM4 | ❌ | ❌ | ❌ | ❌ | ~0.4 µA |

---

## 6️⃣ Timer A1

### Configuración básica — Modo UP con interrupción (Programa7)

```c
void TimerA1_Init(void)
{
    TA1CTL = MC__STOP;              // Detener el Timer
    TA1CTL |= TASSEL_1;             // Fuente = ACLK (32,768 Hz)
    TA1CTL |= ID_0;                 // Divisor de entrada = ÷1
    TA1CCR0 = 32768;                // Periodo: 32768/32768 = 1 segundo
    TA1CTL &= ~TAIE;                // Inhabilitar interrupción de overflow
    TA1CCTL0 |= CCIE;               // Habilitar interrupción de CCR0
    TA1CCTL0 &= ~CCIFG;             // Limpiar bandera de interrupción
    TA1CTL |= MC_1;                 // Modo UP (cuenta 0 → CCR0)
    TA1CTL |= TACLR;                // Reiniciar el contador
}
```

### Configuración avanzada — PWM + comparación (Programa6)

```c
void TimerA1_Init(void)
{
    TA1CTL = MC__STOP;              // Detener el Timer
    TA1CTL |= TASSEL__SMCLK;       // Fuente = SMCLK (1 MHz)
    TA1CTL |= ID_0;                 // Divisor = ÷1
    TA1CCR0 = 1000;                 // Periodo: 1MHz/1000 = 1 kHz
    TA1CTL &= ~TAIE;                // Sin interrupción de overflow

    TA1CCTL1 &= ~CAP;              // CCR1 en modo COMPARACIÓN (no captura)
    TA1CCTL1 |= OUTMOD_2;          // Modo de salida: Toggle/Reset (PWM)
    TA1CCR1 = 600;                  // Duty cycle: 600/1000 = 60%

    TA1CCTL0 |= CCIE;              // Habilitar interrupción CCR0
    TA1CCTL0 &= ~CCIFG;            // Limpiar bandera
    TA1CTL |= MC_1;                // Modo UP
    TA1CTL |= TACLR;               // Reiniciar contador
}
```

| Instrucción | ¿Qué hace? | ¿Para qué sirve? |
|-------------|-------------|-------------------|
| `TA1CTL` | **Registro de control** del Timer A1 | Configura fuente de reloj, modo, divisor. |
| `MC__STOP` / `MC_0` | **Detiene** el Timer | Parar el timer antes de reconfigurarlo. |
| `MC_1` / `MC__UP` | Modo **UP** (0 → CCR0 → 0 → ...) | El timer cuenta hasta CCR0 y reinicia. Modo más usado. |
| `TASSEL_1` / `TASSEL__ACLK` | Fuente = **ACLK** (32,768 Hz) | Funciona en LPM3 (donde solo ACLK está activo). |
| `TASSEL__SMCLK` / `TASSEL_2` | Fuente = **SMCLK** | Para frecuencias altas (PWM, temporizaciones rápidas). |
| `ID_0` | Divisor de entrada = **÷1** | Sin división adicional. |
| `TACLR` | **Limpia** el contador TAR | Reinicia la cuenta a 0. |
| `TAIE` | Interrupción de **overflow** del Timer | Se genera cuando el contador desborda. |
| `TA1CCR0` | **Valor de comparación 0** (define el periodo) | $T = \frac{CCR0 + 1}{f_{clock}}$ |
| `TA1CCR1` | **Valor de comparación 1** (duty cycle del PWM) | $\text{Duty} = \frac{CCR1}{CCR0} \times 100\%$ |
| `TA1CCTL0` | Registro de **control de captura/comparación 0** | Controla interrupciones y modo de CCR0. |
| `TA1CCTL1` | Registro de **control de captura/comparación 1** | Controla modo de salida y captura/comparación de CCR1. |
| `CCIE` | Habilita **interrupción** de captura/comparación | Genera ISR cuando el timer alcanza el valor de CCRn. |
| `CCIFG` | **Bandera** de interrupción de captura/comparación | Se limpia manualmente con `&= ~CCIFG`. |
| `CAP` | Selecciona modo **captura** | Con `&= ~CAP` se selecciona modo **comparación**. |
| `OUTMOD_2` | Modo de salida **Toggle/Reset** | Genera señal PWM automáticamente en el pin asociado. |

### ISR del Timer A1 (Programa6 / Programa7)

```c
// Vector exclusivo para CCR0:
#pragma vector = TIMER1_A0_VECTOR
__interrupt void TIMER1_AO(void)
{
    P8OUT ^= BIT1;              // Toggle LED
    TA1CCTL0 &= ~CCIFG;        // Limpiar bandera
    ADCCTL0 |= ADCENC | ADCSC; // Iniciar conversión ADC (Programa7)
}
```

| Instrucción | ¿Qué hace? | ¿Para qué sirve? |
|-------------|-------------|-------------------|
| `TIMER1_A0_VECTOR` | Vector **exclusivo** para CCR0 del Timer A1 | Máxima prioridad. ISR dedicada. |
| `TIMER1_A1_VECTOR` | Vector **compartido** por CCR1, CCR2 y TAIFG | Se usa `switch` con `TA1IV` para identificar la fuente. |
| `TA1CCTL0 &= ~CCIFG` | **Limpiar** bandera de interrupción manualmente | En CCR0 la bandera se limpia automáticamente en algunos modos, pero es buena práctica limpiarla. |

> [!TIP]
> **Diagrama de conteo del Timer en modo UP:**
> ```
> CCR0=1000 ─────────────┐          ← ISR TIMER1_A0_VECTOR
>                        /|
> CCR1=600  ────────┐   / |          ← Salida PWM cambia
>                   |  /  |
>              0 ──/──/──/──→ tiempo
>                  ↑     ↑
>               Toggle  Reset + Reinicio
> ```

---

## 7️⃣ ADC (Convertidor Analógico-Digital)

### Configuración completa del ADC (Programa7 — código real)

```c
void ADC_Init(void)
{
    ADCCTL0 &= ~ADCON;          // Apagar el módulo ADC
    ADCCTL0 &= ~ADCSHT_15;     // Limpiar bits de Sample & Hold Time
    ADCCTL0 |= ADCSHT_2;       // S&H = 16 ciclos de ADCCLK
    ADCCTL1 |= ADCSSEL_2;      // Fuente de reloj = SMCLK
    ADCCTL1 &= ~ADCDIV_7;      // Limpiar divisor de reloj del ADC
    ADCCTL1 |= ADCSHP;         // Sample & Hold controlado por temporizador interno
    ADCCTL2 &= ~ADCRES_3;      // Limpiar bits de resolución
    ADCCTL2 |= ADCRES_1;       // Resolución = 10 bits (0–1023)
    ADCMCTL0 &= ~ADCREF_7;     // Referencias = AVcc y AVss
    ADCMCTL0 |= ADCINCH_8;     // Canal de entrada = A8 (pin P8.0)
    ADCCTL1 &= ~ADCCONSEQ_3;   // Modo: un solo canal, una sola conversión
    SYSCFG2 |= ADCPCTL8;       // Habilitar entrada analógica A8
    ADCIFG &= ~ADCIFG0;        // Limpiar bandera de interrupción
    ADCIE |= ADCIE0;           // Habilitar interrupción de conversión completa
    ADCCTL0 |= ADCON;          // Encender el módulo ADC
}
```

| Instrucción | ¿Qué hace? | ¿Para qué sirve? |
|-------------|-------------|-------------------|
| **`ADCCTL0`** | **Registro de control 0** del ADC | |
| `ADCON` | **Enciende/apaga** el módulo ADC | Se apaga para configurar, se enciende al final. |
| `ADCSHT_2` | Sample & Hold Time = **16 ciclos** | Tiempo que el ADC mantiene la señal estable antes de convertir. |
| `ADCSHT_15` | Máscara de **todos los bits** de S&H | Se usa con `&= ~` para limpiar antes de configurar. |
| **`ADCCTL1`** | **Registro de control 1** del ADC | |
| `ADCSSEL_2` | Fuente de reloj = **SMCLK** | Reloj que alimenta el conversor. |
| `ADCDIV_7` | Máscara del **divisor de reloj** del ADC | Se usa con `&= ~` para limpiar. |
| `ADCSHP` | **Sampling timer** activo | Usa temporizador interno para controlar el muestreo (más preciso). |
| `ADCCONSEQ_3` | Máscara de **modo de conversión** | Se usa con `&= ~` para seleccionar modo de conversión simple. |
| **`ADCCTL2`** | **Registro de control 2** del ADC | |
| `ADCRES_1` | Resolución = **10 bits** (0–1023) | $V_{in} = \frac{ADC_{result}}{1024} \times V_{ref}$ |
| `ADCRES_2` | Resolución = **12 bits** (0–4095) | Mayor precisión pero más lento. |
| `ADCRES_3` | Máscara de **todos los bits** de resolución | Se usa con `&= ~` para limpiar. |
| **`ADCMCTL0`** | **Registro de multiplexor** del ADC | |
| `ADCINCH_8` | Canal de entrada = **A8** (pin P8.0) | Selecciona qué pin analógico se mide. |
| `ADCREF_7` | Máscara de **referencia de voltaje** | Con `&= ~` selecciona AVcc/AVss (~3.3V). |
| **Interrupciones** | | |
| `ADCIFG &= ~ADCIFG0` | **Limpia** bandera de interrupción | Previene interrupciones espurias. |
| `ADCIE \|= ADCIE0` | **Habilita** interrupción de conversión completa | Genera ISR cuando el resultado está listo. |

### Inicio de Conversión

```c
ADCCTL0 |= ADCENC | ADCSC;     // Habilitar + Iniciar conversión
```

| Instrucción | ¿Qué hace? | ¿Para qué sirve? |
|-------------|-------------|-------------------|
| `ADCENC` | **Enable Conversion** | Debe estar activo para poder convertir. |
| `ADCSC` | **Start Conversion** | Dispara el proceso: muestreo → hold → conversión. |
| `ADCMEM0` | **Registro de resultado** | Contiene el valor digital después de la conversión. |

### ISR del ADC y cálculo de voltaje (Programa7)

```c
// En Sistema.h:
#define Precision 0.003222;     // 3.3V / 1024 = 0.003222 V/bit (10 bits)
volatile unsigned float MuestraADC;
volatile unsigned float Voltaje;

// ISR:
#pragma vector = ADC_VECTOR
__interrupt void ADC(void)
{
    ADCIFG &= ~ADCIFG0;        // Limpiar bandera
    MuestraADC = ADCMEM0;      // Leer resultado (0–1023)
    BanderaADC = 1;             // Señalar al main
}

// En Funciones():
void Funciones(void)
{
    if(BanderaADC == 1)
    {
        Voltaje = MuestraADC * Precision;   // Convertir a voltios
        BanderaADC = 0;
    }
}
```

> [!IMPORTANT]
> **Fórmula de conversión ADC → Voltaje:**
>
> $$V_{in} = \frac{ADC_{result}}{2^{n}} \times V_{ref}$$
>
> Para 10 bits con $V_{ref}$ = 3.3V:
> $$\text{Precisión} = \frac{3.3}{1024} = 0.003222 \text{ V/bit}$$

---

## 8️⃣ Operaciones Bitwise (Operadores Fundamentales)

Estas operaciones son la **base** de toda la programación del MSP430:

| Operación | Sintaxis | Efecto | Ejemplo del proyecto |
|-----------|----------|--------|---------------------|
| **SET** (poner en 1) | `REG \|= BITn` | Activa bit(s) sin modificar otros | `P1DIR \|= BIT0` → salida |
| **CLEAR** (poner en 0) | `REG &= ~BITn` | Desactiva bit(s) sin modificar otros | `P1OUT &= ~BIT0` → LED OFF |
| **TOGGLE** (invertir) | `REG ^= BITn` | Invierte bit(s) | `P7OUT ^= BIT0` → parpadeo |
| **TEST** (verificar) | `REG & BITn` | Lee el valor del bit | `P2IFG & INT1` → ¿activa? |
| **MASK + SET** | `REG = PASS \| (REG & MASK) \| VAL` | Preserva bits + agrega nuevos | `WDTCTL = WDTPW \| (WDTCTL & 0x00FF) \| WDTTMSEL` |
| **MULTI-BIT SET** | `REG \|= (BITa\|BITb\|BITc)` | Activa múltiples bits | `P2REN \|= (BIT0\|BIT1\|BIT2)` |
| **MULTI-BIT CLEAR** | `REG &= ~(BITa\|BITb)` | Limpia múltiples bits | `P7OUT &= ~(BIT0\|BIT1)` |

### Constantes de Bits

| Constante | Valor Hex | Binario |
|-----------|-----------|---------|
| `BIT0` | `0x0001` | `0000 0001` |
| `BIT1` | `0x0002` | `0000 0010` |
| `BIT2` | `0x0004` | `0000 0100` |
| `BIT3` | `0x0008` | `0000 1000` |
| `BIT4` | `0x0010` | `0001 0000` |
| `BIT5` | `0x0020` | `0010 0000` |
| `BIT6` | `0x0040` | `0100 0000` |
| `BIT7` | `0x0080` | `1000 0000` |

---

## 9️⃣ Funciones Intrínsecas del Compilador

| Función | ¿Qué hace? | Usado en |
|---------|-------------|----------|
| `__bis_SR_register(bits)` | **Bit Set** en registro de estado (SR) | Entrar a LPM3, deshabilitar FLL (`SCG0`), habilitar GIE |
| `__bic_SR_register(bits)` | **Bit Clear** en SR | Reactivar el FLL |
| `__bic_SR_register_on_exit(bits)` | Limpia bits del SR **al salir de ISR** | Despertar de LPM3 en ISR |
| `__delay_cycles(n)` | Espera exactamente **n ciclos** de reloj | Estabilización FLL, retardos (Programa4: 8,000,000 = 1s a 8 MHz) |
| `__enable_interrupt()` | Pone `GIE = 1` | Equivalente a `__bis_SR_register(GIE)` |

---

## 🔟 Variables Globales y Macros Personalizadas

### Definiciones en `Sistema.h`

```c
// Programa3 — Macros para pines:
#define INT1  BIT4        // Botón 1 en P2.4
#define INT2  BIT5        // Botón 2 en P2.5
#define OUT1  BIT0        // Salida 1 en P7.0
#define OUT2  BIT1        // Salida 2 en P7.1
#define RELAY BIT5        // Relevador en P1.5

// Programa7 — Precisión del ADC:
#define Precision 0.003222    // Voltios por bit (3.3V / 1024)
```

### Variables globales compartidas

```c
volatile unsigned char Bandera;         // Programa3, 3b, 5, 6
volatile unsigned char BanderaADC;      // Programa7
volatile unsigned float MuestraADC;     // Programa7
volatile unsigned float Voltaje;        // Programa7
```

| Elemento | ¿Qué hace? | ¿Para qué sirve? |
|----------|-------------|-------------------|
| `volatile` | Indica que la variable puede cambiar **fuera del flujo normal** | **Obligatorio** para variables modificadas en ISRs. Sin `volatile`, el compilador podría optimizar (eliminar) lecturas de esta variable. |
| `#define` | Crea una **constante simbólica** (macro) | Hace el código más legible: `INT1` es más claro que `BIT4`. |
| `extern` | Declara una variable definida en **otro archivo** | Permite compartir variables entre archivos `.c`. |

---

## 1️⃣1️⃣ Estructura General del Proyecto

### Patrón de inicialización (todos los programas)

```c
void main(void)
{
    Bandera = 0;         // 0. Inicializar variables globales
    WDT_Stop();          // 1. SIEMPRE primero: detener el watchdog
    GPIO_Init();         // 2. Configurar pines (incluye PM5CTL0 &= ~LOCKLPM5)
    CS_Init();           // 3. Configurar sistema de reloj (Programa4+)
    TimerA1_Init();      // 4. Configurar Timer (Programa6+)
    ADC_Init();          // 5. Configurar ADC (Programa7)

    __bis_SR_register(GIE);   // 6. Habilitar interrupciones globales

    for(;;)              // 7. Bucle infinito
    {
        Funciones();     // Lógica principal (verifica banderas)
    }
}
```

### Organización de archivos (estructura modular)

```mermaid
graph TB
    subgraph "Bibliotecas (Headers .h)"
        SH["Sistema.h<br>#include todos los .h<br>#define macros<br>Variables globales"]
        GH["GPIO.h"]
        WH["WDT.h"]
        CH["CS.h"]
        TH["TimerA1.h"]
        AH["ADC.h"]
        FH["Funciones.h"]
    end
    
    subgraph "C (Implementaciones .c)"
        MC["main.c<br>Inicialización + ISRs"]
        GC["GPIO.c<br>GPIO_Init()"]
        WC["WDT.c<br>WDT_Stop() / WDT_Init()"]
        CC["CS.c<br>CS_Init()"]
        TC["TimerA1.c<br>TimerA1_Init()"]
        AC["ADC.c<br>ADC_Init()"]
        FC["Funciones.c<br>Funciones()"]
    end
    
    MC --> SH
    GC --> SH
    WC --> SH
    CC --> SH
    TC --> SH
    AC --> SH
    FC --> SH
    
    SH --> GH
    SH --> WH
    SH --> CH
    SH --> TH
    SH --> AH
    SH --> FH
    
    style SH fill:#8b1a1a,color:#fff
    style MC fill:#2d5016,color:#fff
```

> [!IMPORTANT]
> **Orden obligatorio de inicialización:**
> 1. `WDT_Stop()` — Si no, el micro se reinicia cada ~32 ms
> 2. `GPIO_Init()` — Configurar puertos + `PM5CTL0 &= ~LOCKLPM5` al final
> 3. `CS_Init()` — Configurar sistema de reloj
> 4. `TimerA1_Init()` / `ADC_Init()` — Periféricos adicionales
> 5. `__bis_SR_register(GIE)` — Habilitar interrupciones al final

---

## 📌 Mapa de Pines Usados en los Proyectos

| Pin | Función | Configuración | Proyectos |
|-----|---------|--------------|-----------|
| **P1.0** | LED rojo / Salida digital | `P1DIR \|= BIT0` | Practica1, Programa2 |
| **P1.4** | Salida MCLK | `P1SEL0 \|= BIT4` | Programa4 |
| **P1.5** | Relevador (RELAY) | `P1DIR \|= BIT5` | Programa3, 3b, 6 |
| **P2.0–P2.5** | Entradas con pull-up (botones) | `P2DIR &= ~(bits)` + `P2REN` + `P2OUT` | Programa3, 3b, 4 |
| **P2.4** | Interrupción INT1 | `P2IE \|= BIT4` | Programa3, 3b |
| **P2.5** | Interrupción INT2 | `P2IE \|= BIT5` | Programa3 |
| **P4.0** | Salida Timer A1 (TA1.1 / PWM) | `P4SEL0 \|= BIT0` | Programa6 |
| **P5.5** | Salida digital (toggle) | `P5OUT ^= BIT5` | Programa5 |
| **P7.0–P7.4** | Salidas digitales (LEDs) | `P7DIR \|= (bits)` | Programa3, 4, 5, 6, 7 |
| **P8.0** | Entrada analógica ADC (A8) | `P8SEL0 \|= BIT0` + `SYSCFG2` | Programa7 |
| **P8.1** | Salida ACLK / LED | `P8SEL0 \|= BIT1` o `P8DIR` | Programa4, 6, 7 |
| **P8.2** | Salida digital (toggle) | `P8OUT ^= BIT2` | Programa5 |

---

> [!NOTE]
> **Microcontrolador:** MSP430FR4133 (LaunchPad MSP-EXP430FR4133)
> **IDE:** Code Composer Studio (CCS)
> **Curso:** Sistemas Digitales con Microcontroladores — UAM Azcapotzalco, Trimestre 26P
