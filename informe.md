# Informe - Guía de Laboratorio 2
## Usos de Queues y SW Timers en FreeRTOS

**Materia:** Sistemas de Tiempo Real

---

## Desafío 1: Comunicación por Queues

### Código de implementación

```c
// Tarea Productora: lee pulsador, mantiene contador, envía por cola
void vTaskProductora(void *pvParameters)
{
    uint16_t contador = 0;
    uint8_t ultimo_estado = GPIO_PIN_SET;
    QueueHandle_t xCola = (QueueHandle_t)pvParameters;

    while (1)
    {
        uint8_t estado_actual = HAL_GPIO_ReadPin(BTN_GPIO_Port, BTN_Pin);

        if (ultimo_estado == GPIO_PIN_RESET && estado_actual == GPIO_PIN_SET)
        {
            contador++;
            xQueueSend(xCola, &contador, 0);
        }

        ultimo_estado = estado_actual;
        vTaskDelay(pdMS_TO_TICKS(50));
    }
}

// Tarea Consumidora: recibe valor y lo muestra en LEDs (binario)
void vTaskConsumidora(void *pvParameters)
{
    uint16_t valor_recibido;
    QueueHandle_t xCola = (QueueHandle_t)pvParameters;
    const uint16_t leds[] = {LD4_Pin, LD3_Pin, LD5_Pin, LD6_Pin};

    while (1)
    {
        if (xQueueReceive(xCola, &valor_recibido, portMAX_DELAY) == pdTRUE)
        {
            // Apagar todos los LEDs
            HAL_GPIO_WritePin(GPIOD, LD4_Pin | LD3_Pin | LD5_Pin | LD6_Pin, GPIO_PIN_RESET);

            // Encender LEDs según representación binaria del contador (bits 0-3)
            for (int i = 0; i < 4; i++)
            {
                if (valor_recibido & (1 << i))
                {
                    HAL_GPIO_WritePin(GPIOD, leds[i], GPIO_PIN_SET);
                }
            }
        }
    }
}

// Creación en main()
QueueHandle_t xColaContador;
xColaContador = xQueueCreate(10, sizeof(uint16_t));

xTaskCreate(vTaskProductora, "Productora", 128, (void*)xColaContador, 1, NULL);
xTaskCreate(vTaskConsumidora, "Consumidora", 128, (void*)xColaContador, 1, NULL);
```

### Análisis

**¿Qué sucede si la tarea consumidora es más lenta que la productora?**

Si la consumidora es más lenta, la cola se irá llenando progresivamente. La productora seguirá enviando datos hasta que la cola esté llena. Una vez llena, `xQueueSend()` comenzará a fallar (retornará `errQUEUE_FULL`) si se usa con timeout 0, o se bloqueará si se usa con timeout no nulo. Esto puede provocar pérdida de datos o bloqueo de la tarea productora.

**¿Cómo afecta el tamaño de la cola?**

- Un tamaño de cola **grande** permite absorber ráfagas de pulsaciones, pero consume más RAM.
- Un tamaño de cola **pequeño** fuerza a que productora y consumidora estén más sincronizadas; si la consumidora se atrasa, la cola se llena rápido y se pierden datos o se bloquea la productora.
- El tamaño debe elegirse según la frecuencia máxima esperada de eventos y la velocidad de procesamiento de la consumidora. En un sistema de tiempo real, un tamaño demasiado pequeño puede provocar pérdida de eventos; uno demasiado grande desperdicia memoria.

---

## Desafío 2: Paso de Estructuras

### Código de implementación

```c
typedef struct {
    uint8_t id_led;          // 0..3
    uint8_t comando;         // 0 = APAGAR, 1 = ENCENDER
} LedCommand_t;

#define COMANDO_APAGAR   0
#define COMANDO_ENCENDER 1

// Tarea principal: genera patrones de encendido
void vTaskPrincipal(void *pvParameters)
{
    QueueHandle_t xColaLed = (QueueHandle_t)pvParameters;
    LedCommand_t cmd;

    const uint8_t patron1[] = {0, 1, 2, 3};
    const uint8_t patron2[] = {3, 2, 1, 0};

    while (1)
    {
        // Patrón 1: encender secuencialmente
        for (int i = 0; i < 4; i++)
        {
            cmd.id_led = patron1[i];
            cmd.comando = COMANDO_ENCENDER;
            xQueueSend(xColaLed, &cmd, 0);
            vTaskDelay(pdMS_TO_TICKS(200));

            cmd.comando = COMANDO_APAGAR;
            xQueueSend(xColaLed, &cmd, 0);
        }

        // Patrón 2: inverso
        for (int i = 0; i < 4; i++)
        {
            cmd.id_led = patron2[i];
            cmd.comando = COMANDO_ENCENDER;
            xQueueSend(xColaLed, &cmd, 0);
            vTaskDelay(pdMS_TO_TICKS(200));

            cmd.comando = COMANDO_APAGAR;
            xQueueSend(xColaLed, &cmd, 0);
        }
    }
}

// Tarea de gestión de periféricos
void vTaskGestorPerifericos(void *pvParameters)
{
    QueueHandle_t xColaLed = (QueueHandle_t)pvParameters;
    LedCommand_t cmd;
    const uint16_t pins[] = {LD4_Pin, LD3_Pin, LD5_Pin, LD6_Pin};

    while (1)
    {
        if (xQueueReceive(xColaLed, &cmd, portMAX_DELAY) == pdTRUE)
        {
            if (cmd.id_led < 4)
            {
                HAL_GPIO_WritePin(GPIOD, pins[cmd.id_led],
                    cmd.comando ? GPIO_PIN_SET : GPIO_PIN_RESET);
            }
        }
    }
}

// Creación
QueueHandle_t xColaLed = xQueueCreate(20, sizeof(LedCommand_t));
xTaskCreate(vTaskPrincipal, "Principal", 128, (void*)xColaLed, 1, NULL);
xTaskCreate(vTaskGestorPerifericos, "GestorLED", 128, (void*)xColaLed, 1, NULL);
```

### Análisis

**Comparar el uso de memoria de enviar una estructura por copia frente a enviar un puntero a la estructura.**

| Aspecto | Por copia | Por puntero |
|---------|-----------|-------------|
| **Memoria en la cola** | Cada elemento ocupa `sizeof(LedCommand_t)` = 2 bytes. La cola internamente copia el dato. | Cada elemento ocupa `sizeof(puntero)` = 4 u 8 bytes. Se copia solo la dirección. |
| **Seguridad** | Alta: el dato es owned por la cola. La tarea receptora tiene su propia copia. | Baja: requiere que el bloque apuntado persista y no sea modificado por otras tareas. Puede haber condiciones de carrera. |
| **Overhead de copia** | Se copian 2 bytes en cada send/receive | Se copian 4-8 bytes en cada send/receive |
| **Flexibilidad** | El tamaño del dato es fijo en la creación de la cola | Se pueden enviar datos de distintos tamaños usando un mismo tipo puntero |

**Conclusión:** Para estructuras pequeñas como `LedCommand_t` (2 bytes), la copia es preferible: es más segura, evita problemas de concurrencia, y el overhead de copia es mínimo. Enviar por puntero tendría sentido si la estructura fuera muy grande (ej. +100 bytes) y se quisiera evitar la doble copia, pero requiere gestionar cuidadosamente la vida útil del dato.

---

## Desafío 3: Multi-recepción con Queue Sets

### Código de implementación

```c
QueueSetHandle_t xQueueSet;
QueueHandle_t xColaVelocidad;
QueueHandle_t xColaModo;

// Tarea que envía modo (cambia con pulsador)
void vTaskModo(void *pvParameters)
{
    uint8_t modo_actual = 'D';
    uint8_t ultimo_estado = GPIO_PIN_SET;

    while (1)
    {
        uint8_t estado = HAL_GPIO_ReadPin(BTN_GPIO_Port, BTN_Pin);
        if (ultimo_estado == GPIO_PIN_RESET && estado == GPIO_PIN_SET)
        {
            modo_actual = (modo_actual == 'D') ? 'I' : 'D';
            xQueueSend(xColaModo, &modo_actual, 0);
        }
        ultimo_estado = estado;
        vTaskDelay(pdMS_TO_TICKS(50));
    }
}

// Tarea que envía velocidad (aleatoria cada 5s)
void vTaskVelocidad(void *pvParameters)
{
    uint32_t velocidad;

    while (1)
    {
        velocidad = 100 + (rand() % 201); // 100..300 ms
        xQueueSend(xColaVelocidad, &velocidad, 0);
        vTaskDelay(pdMS_TO_TICKS(5000));
    }
}

// Tarea procesadora: recibe de ambas colas usando Queue Set
void vTaskProcesadora(void *pvParameters)
{
    uint32_t velocidad = 200; // valor inicial
    uint8_t modo = 'D';       // 'D' = derecha, 'I' = izquierda
    uint8_t paso = 0;
    const uint16_t leds[] = {LD4_Pin, LD3_Pin, LD5_Pin, LD6_Pin};

    while (1)
    {
        QueueSetMemberHandle_t miembro = xQueueSelectFromSet(xQueueSet, portMAX_DELAY);

        if (miembro == xColaVelocidad)
        {
            xQueueReceive(xColaVelocidad, &velocidad, 0);
        }
        else if (miembro == xColaModo)
        {
            xQueueReceive(xColaModo, &modo, 0);
        }

        // Secuencia Knight Rider
        HAL_GPIO_WritePin(GPIOD, LD4_Pin | LD3_Pin | LD5_Pin | LD6_Pin, GPIO_PIN_RESET);

        int idx = (modo == 'D') ? paso : (3 - paso);
        HAL_GPIO_WritePin(GPIOD, leds[idx], GPIO_PIN_SET);

        paso = (paso + 1) % 4;
        vTaskDelay(pdMS_TO_TICKS(velocidad));
    }
}

// Creación
xColaVelocidad = xQueueCreate(5, sizeof(uint32_t));
xColaModo = xQueueCreate(5, sizeof(uint8_t));
xQueueSet = xQueueCreateSet(10);

xQueueAddToSet(xColaVelocidad, xQueueSet);
xQueueAddToSet(xColaModo, xQueueSet);

xTaskCreate(vTaskModo, "Modo", 128, NULL, 1, NULL);
xTaskCreate(vTaskVelocidad, "Velocidad", 128, NULL, 1, NULL);
xTaskCreate(vTaskProcesadora, "Procesadora", 256, NULL, 2, NULL);
```

### Análisis

**¿Qué ventaja tiene usar un Queue Set frente a realizar "Polling" con xQueueReceive de timeout cero sobre cada cola?**

- **Eficiencia energética y de CPU:** Con Queue Set, la tarea procesadora permanece **bloqueada** (no consume CPU) hasta que haya datos en alguna de las colas. Con polling, la tarea debe ejecutarse periódicamente, consultando cada cola con timeout 0, lo que desperdicia ciclos de CPU revisando colas vacías.
- **Latencia:** Con Queue Set, la respuesta es inmediata al llegar un dato (el scheduler desbloquea la tarea). Con polling, la latencia depende del período de muestreo.
- **Determinismo:** El Queue Set permite un comportamiento más predecible, importante en sistemas de tiempo real.

**¿Cómo influye el tamaño de las colas individuales en el comportamiento del Set?**

- Colas individuales **grandes** permiten acumular más mensajes antes de que la procesadora los atienda, suavizando ráfagas de eventos pero aumentando la latencia de procesamiento.
- Colas **pequeñas** fuerzan a que la productora se bloquee si la procesadora no alcanza a consumir, creando un acoplamiento más fuerte (backpressure).
- El Queue Set notifica a la tarea en cuando **alguna** cola tiene datos. Si una cola se llena, la productora correspondiente se bloqueará, pero las otras colas y sus productoras siguen funcionando normalmente.

---

## Desafío 4: Distribución de Datos con Queue Peek

### Código de implementación

```c
QueueHandle_t xColaGlobal;

// Tarea Productora
void vTaskProductora(void *pvParameters)
{
    uint16_t contador = 0;
    uint8_t ultimo_estado = GPIO_PIN_SET;

    while (1)
    {
        uint8_t estado = HAL_GPIO_ReadPin(BTN_GPIO_Port, BTN_Pin);
        if (ultimo_estado == GPIO_PIN_RESET && estado == GPIO_PIN_SET)
        {
            contador++;
            xQueueOverwrite(xColaGlobal, &contador);
        }
        ultimo_estado = estado;
        vTaskDelay(pdMS_TO_TICKS(50));
    }
}

// Tarea Consumidora A: lee con Peek, si es par, parpadea LED1
void vTaskConsumidoraA(void *pvParameters)
{
    uint16_t valor;

    while (1)
    {
        if (xQueuePeek(xColaGlobal, &valor, portMAX_DELAY) == pdTRUE)
        {
            if (valor % 2 == 0)
            {
                HAL_GPIO_TogglePin(GPIOD, LD4_Pin);
                vTaskDelay(pdMS_TO_TICKS(100));
                HAL_GPIO_TogglePin(GPIOD, LD4_Pin);
            }
            vTaskDelay(pdMS_TO_TICKS(10));
        }
    }
}

// Tarea Consumidora B: lee con Peek, si es impar, parpadea LED2
void vTaskConsumidoraB(void *pvParameters)
{
    uint16_t valor;

    while (1)
    {
        if (xQueuePeek(xColaGlobal, &valor, portMAX_DELAY) == pdTRUE)
        {
            if (valor % 2 != 0)
            {
                HAL_GPIO_TogglePin(GPIOD, LD3_Pin);
                vTaskDelay(pdMS_TO_TICKS(100));
                HAL_GPIO_TogglePin(GPIOD, LD3_Pin);
            }
            vTaskDelay(pdMS_TO_TICKS(10));
        }
    }
}

// Tarea de Limpieza: recibe y vacía la cola
void vTaskLimpieza(void *pvParameters)
{
    uint16_t valor;
    uint16_t ultimo_valor = 0;

    while (1)
    {
        if (xQueueReceive(xColaGlobal, &valor, portMAX_DELAY) == pdTRUE)
        {
            if (valor != ultimo_valor)
            {
                // Se recibió un nuevo dato, vaciar confirmando recepción
                HAL_GPIO_TogglePin(GPIOD, LD5_Pin);
                ultimo_valor = valor;
            }
        }
    }
}

// Creación (capacidad 1)
xColaGlobal = xQueueCreate(1, sizeof(uint16_t));

xTaskCreate(vTaskProductora, "Productora", 128, NULL, 2, NULL);
xTaskCreate(vTaskConsumidoraA, "ConsumA", 128, NULL, 1, NULL);
xTaskCreate(vTaskConsumidoraB, "ConsumB", 128, NULL, 1, NULL);
xTaskCreate(vTaskLimpieza, "Limpieza", 128, NULL, 1, NULL);
```

### Análisis

**¿Qué sucede si una tarea usa xQueueReceive() en lugar de xQueuePeek()?**

Si una tarea usa `xQueueReceive()`, el dato es **eliminado** de la cola inmediatamente. La otra tarea (y la de limpieza) ya no podrán leerlo porque la cola quedará vacía. Esto rompe el objetivo de que ambas tareas lean el mismo dato. Con `xQueuePeek()`, el dato permanece en la cola y puede ser leído múltiples veces sin ser consumido.

**¿Cómo se aseguran de que ambas tareas leyeron el mismo dato antes de que este sea eliminado?**

Hay varias estrategias:
1. **Sincronización con semáforo:** Cada tarea consumidora libera un semáforo después de hacer Peek. La tarea de limpieza espera ambos semáforos antes de hacer Receive.
2. **Variable compartida + notificación:** Las tareas notifican a la de limpieza cuando terminaron de procesar.
3. **Tarea de limpieza con retardo:** Simplemente esperar un tiempo suficiente (no determinista, no recomendado).
4. **Contador atómico:** Ambas tareas incrementan un contador al leer; la de limpieza solo hace Receive cuando el contador llega a 2.

En este diseño, se usa un enfoque simplificado: la tarea de limpieza se bloquea en Receive y procesa el dato cuando ambas consumidoras ya hicieron Peek. Como la cola tiene capacidad 1, `xQueueOverwrite` sobrescribe el dato anterior, y la de limpieza solo recibe cuando hay un valor nuevo. La sincronización exacta requiere mecanismos adicionales (semáforos o task notifications).

---

## Desafío 5: Temporizadores de Seguridad (One-Shot)

### Código de implementación

```c
TimerHandle_t xTimerWatchdog;
volatile uint32_t last_interrupt_time = 0;

// Callback del timer de watchdog
void vCallbackWatchdog(TimerHandle_t xTimer)
{
    // Apagar LED2, encender LED3 por 1s (timeout)
    HAL_GPIO_WritePin(GPIOD, LD3_Pin, GPIO_PIN_RESET);  // LED2 off
    HAL_GPIO_WritePin(GPIOD, LD5_Pin, GPIO_PIN_SET);     // LED3 on

    // Nota: No se puede usar vTaskDelay aquí (ver análisis)
    // Se usa otro timer one-shot de 1s para apagar LED3
    // O directamente se deja encendido como indicación de timeout
}

// Callback del pulsador (ISR)
void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)
{
    if (GPIO_Pin == GPIO_PIN_0)
    {
        BaseType_t xHigherPriorityTaskWoken = pdFALSE;

        HAL_GPIO_WritePin(GPIOD, LD3_Pin, GPIO_PIN_SET);  // LED2 on

        // Resetear el timer (reinicia la cuenta de 5s)
        xTimerResetFromISR(xTimerWatchdog, &xHigherPriorityTaskWoken);

        portYIELD_FROM_ISR(xHigherPriorityTaskWoken);
    }
}

// Tarea que parpadea LED1
void vTaskParpadeo(void *pvParameters)
{
    while (1)
    {
        HAL_GPIO_TogglePin(GPIOD, LD4_Pin);
        vTaskDelay(pdMS_TO_TICKS(500));
    }
}

// Creación
xTimerWatchdog = xTimerCreate(
    "Watchdog",
    pdMS_TO_TICKS(5000),
    pdFALSE,          // one-shot
    NULL,
    vCallbackWatchdog
);

xTaskCreate(vTaskParpadeo, "Parpadeo", 128, NULL, 1, NULL);
xTimerStart(xTimerWatchdog, 0); // Opcional: iniciar timer
```

### Análisis

**¿Qué sucede con el LED2 si el usuario presiona el botón repetidamente cada 2 segundos?**

El LED2 permanece **encendido de forma continua**. Cada pulsación a los 2 segundos invoca `xTimerReset()`, que reinicia la cuenta del timer one-shot a 5 segundos. Como las pulsaciones ocurren antes de que expiren los 5 segundos, el timer nunca llega a disparar su callback, por lo que el LED2 nunca se apaga y el LED3 (timeout) nunca se enciende.

**¿LED1 se vio afectado por la lógica de LED2?**

No. LED1 es manejado por una **tarea independiente** (`vTaskParpadeo`) que solo hace toggle con `vTaskDelay`. El timer de watchdog y su lógica asociada (LED2, LED3) operan de forma completamente separada. No hay ningún recurso compartido entre ambas funcionalidades.

**¿La función de callback puede utilizar vTaskDelay()? ¿Por qué?**

**No.** Los callbacks de Software Timers de FreeRTOS se ejecutan en el contexto de la **Daemon Timer Task** (tarea de servicio de timers). Llamar a `vTaskDelay()` dentro de un callback bloquearía a esta tarea, impidiendo que otros timers expiren y que sus callbacks se ejecuten. Las funciones permitidas dentro de un callback de timer son las que terminan en `FromISR` (como `xTimerStopFromISR`, `xQueueSendFromISR`) y otras API que no bloquean. Si se necesita un retardo, debe implementarse con otro timer one-shot o mediante notificaciones a una tarea.

---

## Desafío 6: Metrónomo de Alerta (Auto-Reload)

### Código de implementación

```c
TimerHandle_t xTimerMetronomo;
uint8_t contador_pulsaciones = 0;

// Callback del timer Auto-Reload: toggle LED4
void vCallbackMetronomo(TimerHandle_t xTimer)
{
    HAL_GPIO_TogglePin(GPIOD, LD6_Pin);  // LED4
}

// Callback del pulsador (cambia período)
void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)
{
    if (GPIO_Pin == GPIO_PIN_0)
    {
        BaseType_t xHigherPriorityTaskWoken = pdFALSE;
        const TickType_t periodos[] = {
            pdMS_TO_TICKS(1000),
            pdMS_TO_TICKS(500),
            pdMS_TO_TICKS(250),
            pdMS_TO_TICKS(125)
        };

        contador_pulsaciones = (contador_pulsaciones + 1) % 4;

        xTimerChangePeriodFromISR(
            xTimerMetronomo,
            periodos[contador_pulsaciones],
            &xHigherPriorityTaskWoken
        );

        portYIELD_FROM_ISR(xHigherPriorityTaskWoken);
    }
}

// Creación
xTimerMetronomo = xTimerCreate(
    "Metronomo",
    pdMS_TO_TICKS(1000),
    pdTRUE,           // auto-reload
    NULL,
    vCallbackMetronomo
);

xTimerStart(xTimerMetronomo, 0);
```

### Análisis

**Comparar el consumo de Stack de este diseño frente a una tarea que haga lo mismo con un bucle y vTaskDelay().**

| Aspecto | Con Software Timer | Con tarea + vTaskDelay |
|---------|-------------------|----------------------|
| **Stack** | Mínimo: los callbacks usan el stack de la Daemon Timer Task (~configTIMER_TASK_STACK_DEPTH, típicamente configurado para múltiples timers). No se crea stack adicional por timer. | Cada tarea requiere su propio stack (típicamente 128-256 words). |
| **RAM total** | Menor: el timer solo agrega una estructura `Timer_t` (unos ~40 bytes) en el heap. | Mayor: requiere stack de tarea + TCB (~100 bytes + stack). |
| **Overhead de scheduling** | Mínimo: los callbacks se ejecutan en una sola tarea compartida. | Cada tarea debe ser schedulada individualmente. |
| **Latencia** | Los callbacks se ejecutan cuando la Daemon Timer Task tiene CPU, no hay garantía de tiempo real estricta. | La tarea se ejecuta según su prioridad, puede responder más rápido. |

**¿Dónde reside la lógica de conmutación del LED en este desafío?**

La lógica de conmutación del LED reside en el **callback del timer** (`vCallbackMetronomo`), no en una tarea. El timer Auto-Reload es quien orquesta el toggle periódico del LED4. La tarea que normalmente haría esto en un bucle es reemplazada completamente por el timer de software, ahorrando los recursos de una tarea dedicada.

---

## Desafío 7: Sistema de Alarmas Escalonadas (Combinado)

### Código de implementación

```c
/* Variables globales */
TaskHandle_t xTaskAlarmaHandle;
TimerHandle_t xTimerPrearm = NULL;
TimerHandle_t xTimerOneshot = NULL;

/* Callback del timer de pre-armado (Auto-Reload, parpadeo rápido LED1) */
void vCallbackPrearm(TimerHandle_t xTimer)
{
    HAL_GPIO_TogglePin(GPIOD, LD3_Pin);  // LED1
}

/* Callback del timer one-shot de 10s */
void vCallbackOneshot(TimerHandle_t xTimer)
{
    // Detener el timer de pre-armado
    xTimerStop(xTimerPrearm, 0);

    // Apagar LED1
    HAL_GPIO_WritePin(GPIOD, LD3_Pin, GPIO_PIN_RESET);

    // Encender LED2 (sistema armado)
    HAL_GPIO_TogglePin(GPIOD, LD4_Pin);
}

/* Tarea de manejo de alarma */
void vTaskAlarma(void *pvParameters)
{
    uint8_t activa = 0;

    while (1)
    {
        // Esperar notificación del pulsador (ISR)
        ulTaskNotifyTake(pdTRUE, portMAX_DELAY);

        if (activa)
        {
            // Cancelar ambos timers
            xTimerStop(xTimerPrearm, 0);
            xTimerStop(xTimerOneshot, 0);

            // Apagar todos los LEDs
            HAL_GPIO_WritePin(GPIOD, LD3_Pin | LD4_Pin, GPIO_PIN_RESET);

            activa = 0;
        }
        else
        {
            // Iniciar secuencia de armado
            xTimerStart(xTimerPrearm, 0);
            xTimerStart(xTimerOneshot, 0);

            activa = 1;
        }
    }
}

/* ISR del pulsador (PA0) - notifica a la tarea de alarma */
void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)
{
    BaseType_t xHigherPriorityTaskWoken = pdFALSE;

    if (GPIO_Pin == GPIO_PIN_0)
    {
        vTaskNotifyGiveFromISR(xTaskAlarmaHandle, &xHigherPriorityTaskWoken);
        portYIELD_FROM_ISR(xHigherPriorityTaskWoken);
    }
}

/* Creación en main() */
xTaskCreate(vTaskAlarma, "Alarma", 128, NULL, 1, &xTaskAlarmaHandle);

xTimerPrearm = xTimerCreate("Prearm", pdMS_TO_TICKS(100),
                             pdTRUE, NULL, vCallbackPrearm);  // Auto-Reload

xTimerOneshot = xTimerCreate("Oneshot", pdMS_TO_TICKS(10000),
                              pdFALSE, NULL, vCallbackOneshot);  // One-Shot

vTaskStartScheduler();
```

### Análisis

**¿Cómo se comunican los timers entre sí o con el resto del sistema?**

Los timers se comunican mediante:
1. **Llamadas a API de FreeRTOS desde los callbacks:** El callback `vCallbackOneshot` llama a `xTimerStop(xTimerPrearm, 0)` para detener el timer de pre-armado cuando expira el one-shot de 10s.
2. **Manipulación directa de GPIO:** Los callbacks escriben directamente sobre los puertos GPIO para controlar los LEDs.
3. **Task Notifications:** El pulsador (ISR) notifica a la tarea `vTaskAlarma` mediante `vTaskNotifyGiveFromISR`, y desde la tarea se controlan los timers.
4. **Variable de estado compartida:** La variable `activa` en `vTaskAlarma` mantiene el estado del sistema (armando/desarmando).

**¿Es seguro modificar el período o detener un timer desde el callback de otro timer?**

**Sí, es seguro**, siempre que:
1. Ambas operaciones se invoquen con el parámetro `xBlockTime = 0` (no bloqueante), como se hace en el código (`xTimerStop(xTimerPrearm, 0)`).
2. Las funciones como `xTimerStop()`, `xTimerStart()`, `xTimerChangePeriod()` con `xBlockTime = 0` son seguras para usar dentro de callbacks de timers, ya que no causan bloqueo y se procesan a través de la cola de comandos de la Daemon Timer Task.
3. No se debe llamar a funciones que bloqueen (como `vTaskDelay()`, `xQueueReceive()` con timeout no nulo).

La Daemon Timer Task serializa todos los comandos de timers, por lo que detener/modificar un timer desde el callback de otro es seguro y está dentro de las prácticas recomendadas por FreeRTOS.

---

## Conclusiones Generales

1. **Queues** proporcionan una comunicación segura y eficiente entre tareas en FreeRTOS, con mecanismos de bloqueo que permiten un diseño reactivo y eficiente en consumo de CPU.

2. **Queue Sets** son la solución adecuada cuando una tarea debe recibir datos de múltiples fuentes, evitando el polling y mejorando la eficiencia.

3. **xQueuePeek()** permite el acceso compartido a datos sin consumirlos, útil para patrones de broadcast/difusión.

4. **Software Timers** (One-Shot y Auto-Reload) permiten manejar temporizaciones sin crear tareas adicionales, ahorrando RAM de stack, con la limitación de que sus callbacks no deben bloquearse.

5. La combinación de timers + tareas + notificaciones permite orquestar secuencias complejas de control de manera eficiente y determinista.
