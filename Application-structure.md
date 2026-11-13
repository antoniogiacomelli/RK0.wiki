This page describes the general structure of an application using RK0.

## Application example: publisher-subscriber

Three tasks are interested in two sensor classes. An application timer will fire as an interrupt, updating the sensor values by incrementing them.
Tasks are woken by event flags and read from the mailboxes they're interested on.


## Configuring the kernel

Knowing that we want to use the Application Logger Facility:

`LoggerTask` is configured as follows:
```C
//@file app/inc/logger.h

#define CONF_LOGGER 1 /* Turn logger on/off */

#if (CONF_LOGGER == 1)
#define LOGLEN 64    /* Max length of a single log message */
#define LOGPOOLSIZ 16 /* Number of log buffers  */
#define LOG_STACKSIZE 256 /* Size of the stack */
```

Regarding kernel services, we need:

- Application Timer

in `kconfig.h`
```C
#define RK_CONF_CALLOUT_TIMER (ON)
```

## Application code

Depending on how you structure your application, this can vary a little. Here, the  `main()` function is already within the application.c file. If not, and both compilation units need to be exposed to the same dependencies, you might want to append them in `application.h`. 


```c
#include <kapi.h>
#include <logger.h>

#define N_CONSUMERS 3U
#define STACK_WORDS 256U
#define CONSUMER_PRIORITY 2U
#define SENSOR_PERIOD_MS 100UL
#define SENSOR_BIT(CLASS) ((RK_TASK_EVENT)1UL << (UINT)(CLASS))

#if (RK_CONF_N_USRTASKS_MAX < N_CONSUMERS + 1) //+1 BECAUSE LOGGER TASK
#error "The sensor application requires at least three user-task slots"
#endif
#if (RK_CONF_CALLOUT_TIMER != ON)
#error "The sensor application requires application timer support"
#endif

/* Keep the sensor IDs used by the application; ID 2 is unused. */
typedef enum sensorClass
{
    HUMIDITY = 0,
    PRESSURE = 1,
    CO2 = 3,
    AIRFLOW = 4,
    TEMPERATURE = 5,
    ALL_CLASSES = 6
} SensorClass_t;

typedef struct
{
    ULONG value;
    ULONG sequence;
    RK_TICK tick;
} SensorSample;

RK_DECLARE_TASK(consumer1Handle, ConsumerTask, consumer1Stack, STACK_WORDS)
RK_DECLARE_TASK(consumer2Handle, ConsumerTask, consumer2Stack, STACK_WORDS)
RK_DECLARE_TASK(consumer3Handle, ConsumerTask, consumer3Stack, STACK_WORDS)

typedef struct
{
    RK_TASK_HANDLE *handlePtr;
    RK_STACK *stackPtr;
    CHAR *name;
    RK_TASK_EVENT interests;
} ConsumerConfig;

static ConsumerConfig const consumers[N_CONSUMERS] =
{
    {&consumer1Handle, consumer1Stack, "HumTemp",
     SENSOR_BIT(HUMIDITY) | SENSOR_BIT(TEMPERATURE)},
    {&consumer2Handle, consumer2Stack, "PresTmp",
     SENSOR_BIT(PRESSURE) | SENSOR_BIT(TEMPERATURE)},
    {&consumer3Handle, consumer3Stack, "CO2Air",
     SENSOR_BIT(CO2) | SENSOR_BIT(AIRFLOW)}
};
static UINT consumerIds[N_CONSUMERS] = {0U, 1U, 2U};

static SensorClass_t const sensorOrder[] =
{
    HUMIDITY, PRESSURE, CO2, AIRFLOW, TEMPERATURE
};
#define N_SENSOR_CLASSES (sizeof(sensorOrder) / sizeof(sensorOrder[0]))

static CHAR const *const sensorNames[ALL_CLASSES] =
{
    [HUMIDITY] = "humidity_pct",
    [PRESSURE] = "pressure_hpa",
    [CO2] = "co2_ppm",
    [AIRFLOW] = "airflow_cmps",
    [TEMPERATURE] = "temperature_c"
};
static ULONG const sensorBase[ALL_CLASSES] =
{
    [HUMIDITY] = 40UL,
    [PRESSURE] = 1000UL,
    [CO2] = 400UL,
    [AIRFLOW] = 100UL,
    [TEMPERATURE] = 20UL
};

/* One latest sample per class. Events retain change bits, not sample history.
 * Publication and snapshots protect the whole value/sequence/tick tuple.
 */
static SensorSample mailbox[ALL_CLASSES];
static RK_TIMER sensorTimer;

static VOID AppRequire_(RK_ERR const err)
{
    if (err != RK_ERR_SUCCESS)
    {
        kErrHandler(RK_FAULT_APP_CRASH);
        RK_ABORT
    }
}

static VOID PublishSensor_(SensorClass_t const sensor, ULONG const value)
{
    RK_TASK_EVENT const changed = SENSOR_BIT(sensor);
    RK_CR_AREA
    RK_CR_ENTER
    mailbox[sensor].value = value;
    mailbox[sensor].sequence++;
    mailbox[sensor].tick = kTickGet();
    RK_CR_EXIT

    /* Notify only subscribers, with interrupts enabled between event calls.
     * kEventSet() retains its bit even if a consumer is not waiting yet.
     */
    for (UINT i = 0U; i < N_CONSUMERS; i++)
        if ((consumers[i].interests & changed) != 0UL)
            AppRequire_(kEventSet(*consumers[i].handlePtr, changed));
}

static SensorSample SnapshotSensor_(SensorClass_t const sensor)
{
    SensorSample sample;
    RK_CR_AREA
    RK_CR_ENTER
    sample = mailbox[sensor];
    RK_CR_EXIT
    return (sample);
}

/* Application timers call this in non-preemptible PostProc task context,
 * not in an ISR. Simulate one sensor update per expiry without blocking or
 * printing here. A real sensor ISR could publish through PublishSensor_().
 */
static VOID SensorTimerCallout_(VOID *args)
{
    RK_UNUSEARGS
    static UINT nextSensor;
    static ULONG reading;
    SensorClass_t const sensor = sensorOrder[nextSensor];

    PublishSensor_(sensor, sensorBase[sensor] + (reading % 20UL));
    reading++;
    nextSensor = (nextSensor + 1U) % N_SENSOR_CLASSES;
}

VOID ConsumerTask(VOID *args)
{
    UINT const id = *(UINT const *)args;
    RK_TASK_EVENT const interests = consumers[id].interests;

    while (1)
    {
        RK_TASK_EVENT changed = 0UL;
        AppRequire_(kEventGet(interests, RK_EVENT_ANY, &changed, RK_WAIT_FOREVER));
        changed &= interests;

        for (UINT i = 0U; i < N_SENSOR_CLASSES; i++)
        {
            SensorClass_t const sensor = sensorOrder[i];
            if ((changed & SENSOR_BIT(sensor)) != 0UL)
            {
                SensorSample const sample = SnapshotSensor_(sensor);
                logPost("consumer=%u sensor=%s value=%lu seq=%lu tick=%lu\r\n",
                       id + 1U, sensorNames[sensor], sample.value,
                       sample.sequence, sample.tick);
            }
        }
        /* Repeated updates can coalesce while processing. The next wait
         * consumes pending bits and snapshots the latest values again.
         */
    }
}

VOID kApplicationInit(VOID)
{
    /* Equal-priority consumers do not preempt each other's printf calls.
     * The timer may preempt them, but it performs no console output.
     */
    for (UINT i = 0U; i < N_CONSUMERS; i++)
        AppRequire_(kTaskInit(consumers[i].handlePtr, ConsumerTask,
                              &consumerIds[i], consumers[i].name,
                              consumers[i].stackPtr, STACK_WORDS,
                              CONSUMER_PRIORITY, RK_PREEMPT));
    /*initialise timer callout */
    AppRequire_(kTimerInit(&sensorTimer, 0UL, RK_MS_TO_TICKS(SENSOR_PERIOD_MS),
                           SensorTimerCallout_, RK_NO_ARGS, RK_TIMER_RELOAD));
    logInit(CONSUMER_PRIORITY+1); /*initialise logger at priority CONSUMER_PRIORITY+1 */
}

int main(void)
{
    kCoreInit();
    kInit();
    AppRequire_(RK_ERR_ERROR);
    return (0);
}
```

Output

```shell

  114000 ms :: consumer=2 sensor=temperature_c value=39 seq=228 tick=11400
 
  114100 ms :: consumer=1 sensor=humidity_pct value=40 seq=229 tick=11410
 
  114200 ms :: consumer=2 sensor=pressure_hpa value=1001 seq=229 tick=11420
 
  114300 ms :: consumer=3 sensor=co2_ppm value=402 seq=229 tick=11430
 
  114400 ms :: consumer=3 sensor=airflow_cmps value=103 seq=229 tick=11440
 
  114500 ms :: consumer=1 sensor=temperature_c value=24 seq=229 tick=11450

```