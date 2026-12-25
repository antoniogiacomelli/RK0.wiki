# Conclusion 1st 
(who reads? couldnt make a meme)

The same physical application often needs several patterns. For example, the HVAC system can combine the periodic input acquisition of Pattern 1, a persistent alarm monitor (5), an operator's replaceable setpoint (10) and the confirmed actuator invocation (16). A sensor-facing driver can use a FIFO and notification (12) while an analysis pipeline transfers scarce blocks with a ceiling (17). A design is successful when each composition maintains the underlying operational contract, not merely when all its individual API calls are legal.
 

# Now, Intro 

https://rkernel0.org/wp-content/uploads/2026/12/dptrns.zip
# Interaction-driven design in RK0: twenty patterns for embedded systems

An embedded application is not principally a collection of threads using peripherals. It consists of cooperating activities whose relationships have meaning: a sensor supplies a measurement to a controller; a client requires a device to execute a command; a buffer becomes available only when its last user releases it; an alarm remains relevant even after somebody has observed it.

Those relationships determine the software architecture. A message queue, mutex, semaphore or event bit is an implementation choice, not the starting point of the design.

The aim of this catalogue is to show how to identify recurrent interactions in real embedded applications and implement them using RK0. It draws on the original RK0 DocBook's HVAC supervisor, automotive speed distribution, cascaded robot servo, producer–consumer, synchronisation barrier, mail queue and resource-management examples. The recovered March 2026 DocBook also contains the four-sensor averaging pipeline and the pressure/temperature/airflow supervisor event hub. The averaging pipeline has been reimplemented using current primitives; the alarm pattern extends the event-hub rationale to persistent state and acknowledgements. Additional patterns extend it to practical peripheral and device-service architectures.

## How to apply the catalogue

For each pattern, identify:

- **The engineering problem:** the physical or functional requirement.
- **The interacting participants:** who produces, observes, owns or consumes information, and which participant must progress to satisfy another.
- **The contract:** what may be replaced, what must survive, when ownership changes, and what constitutes completion.
- **The RK0 design:** choose the mechanism and configure it to represent that contract. Where coordination involves multiple mechanisms, explain the invariant the application maintains.
- **The consequences:** where the pattern works, where it does not, and what must be verified.

### Reading the serial output

The 22 examples below ran on a NUCLEO-F103RB with RK0 v0.95.0 and a 100 Hz tick. Each listing is followed by the output captured from USART2 at 115200 baud, 8N1. The accompanying [source archive](https://rkernel0.org/wp-content/uploads/2026/12/dptrns.zip) includes the board integration and test checks.

The applications use repeatable inputs for external devices, including the modem and terminal byte streams. Pattern 18B uses the hardware timers for PWM generation and capture. Pattern 20 reads back the actuator pin. Each `PASS` records the outcome of the checks for that run. The tick values include the effects of instrumentation.

### Reading the UML sequence diagrams

_Disclaimer_: UML was generated using the code as the input.

Each example includes a UML-style sequence diagram in editable Mermaid syntax, with separate diagrams for the alternative contracts in Patterns 3 and 18. Solid arrows identify calls or application operations, open arrows identify asynchronous notifications, and dashed arrows identify returns or delivery. Notes identify blocking, admission, ownership and priority transitions; combined fragments show alternatives. The sequence represents one admissible interaction, **not a measured trace or a timing guarantee**. Some kernel object lifelines group related state and synchronisation objects. The C listings remain authoritative for exact API arguments, initialisation and error handling.

---

## 1. Multirate control — cascaded robot servo

### Engineering problem

A robot that follows the surface of an object must integrate force/torque information and the direction estimated by vision. A supervisory controller computes the next Cartesian reference. The force acquisition and direction estimation have different execution costs and release periods; telemetry does not need their urgency. Making the robot wait for every new camera frame would couple the control period to the camera.

### Interactions and design rationale

Force and Vision are periodic producers; Motion is a periodic reader of their latest complete estimates; Display is an independent reader. Force and Vision each own an MRM publication. Motion needs the newest usable estimate at its own release, not a queue containing every earlier estimate. Display may skip observations without delaying Motion. The common scheduler epoch defines release alignment, not simultaneous sampling or execution.

The board acquisition helpers supply the actual observation timestamp, not the end of an arbitrary later computation. For an illustrative supervisory loop, sample force every 20 ms (2 ticks), estimate direction every 50 ms (5 ticks), calculate the reference every 20 ms and refresh telemetry every 200 ms. The motor's faster inner servo is outside this example; validate actual rates against plant dynamics. Check both measurement ages and their allowable temporal relationship before calculating the reference.

### Implementation

**UML sequence — representative interaction**

```mermaid
sequenceDiagram
participant F as ForceTask (p2)
participant FM as forceMrm
participant M as MotionTask (p3)
participant VM as directionMrm
participant V as VisionTask (p4)
participant D as DisplayTask (p12)
Note over F,D: Independent periodic tasks, MRM initialised by its publisher
F->>FM: kMRMInit()
F-)M: kEventSet(FORCE_READY)
V->>VM: kMRMInit()
V-)M: kEventSet(VISION_READY)
M-)D: kEventSet(DISPLAY_READY)
F->>FM: kMRMReserve() / kMRMPublish(force, stamp)
V->>VM: kMRMReserve() / kMRMPublish(direction, stamp)
Note over F,V: Representative later release after the first publications. Force period 2 ticks, vision 5 ticks.
M->>FM: kMRMGet()
FM-->>M: Coherent force copy + reference
M->>FM: kMRMUnget()
M->>VM: kMRMGet()
VM-->>M: Coherent direction copy + reference
M->>VM: kMRMUnget()
M->>M: Check age and skew — compute reference
D->>FM: kMRMGet() / kMRMUnget()
D->>VM: kMRMGet() / kMRMUnget()
Note over M,D: Motion releases every 2 ticks — display every 20. Readers need not observe every publication.
```



```c
typedef struct
{
    ULONG value;
    RK_TICK stamp;
} ESTIMATE;

DECLARE_TASK(ForceTask, forceTask)
DECLARE_TASK(VisionTask, visionTask)
DECLARE_TASK(MotionTask, motionTask)
DECLARE_TASK(DisplayTask, displayTask)

#define ESTIMATE_WORDS (sizeof(ESTIMATE) / sizeof(ULONG))
#define N_BUFFERS 4U
#define FORCE_READY 1UL
#define VISION_READY 2UL
#define DISPLAY_READY 1UL
static RK_MRM forceMrm, directionMrm;
static RK_MRM_BUF forceDescriptors[N_BUFFERS];
static RK_MRM_BUF directionDescriptors[N_BUFFERS];
static ULONG forceStorage[N_BUFFERS][ESTIMATE_WORDS];
static ULONG directionStorage[N_BUFFERS][ESTIMATE_WORDS];

static VOID Publish_(RK_MRM *mrmPtr, ULONG value, RK_TICK stamp)
{
    ESTIMATE sample = {value, stamp};
    RK_MRM_BUF *bufPtr = kMRMReserve(mrmPtr);
    if (bufPtr != NULL)
    {
        kMRMPublish(mrmPtr, bufPtr, &sample);
    }
    else
    {
        ReportPublicationFailure();
    }
}

static RK_BOOL Read_(RK_MRM *mrmPtr, ESTIMATE *samplePtr)
{
    RK_MRM_BUF *bufPtr = kMRMGet(mrmPtr, samplePtr);
    if (bufPtr == NULL)
    {
        return RK_FALSE;
    }
    kMRMUnget(mrmPtr, bufPtr);
    return RK_TRUE;
}

VOID ForceTask(VOID *argsPtr)
{
    kMRMInit(&forceMrm, forceDescriptors, forceStorage,
             N_BUFFERS, ESTIMATE_WORDS);
    kEventSet(motionTaskHandle, FORCE_READY);
    while(1)
    {
        RK_TICK stamp;
        ULONG force = ReadContactForce(&stamp);
        Publish_(&forceMrm, force, stamp);
        kSleepRelease(2U);
    }
}

VOID VisionTask(VOID *argsPtr)
{
    kMRMInit(&directionMrm, directionDescriptors, directionStorage,
             N_BUFFERS, ESTIMATE_WORDS);
    kEventSet(motionTaskHandle, VISION_READY);
    while(1)
    {
        RK_TICK stamp;
        ULONG direction = EstimateSurfaceDirection(&stamp);
        Publish_(&directionMrm, direction, stamp);
        kSleepRelease(5U);
    }
}

VOID MotionTask(VOID *argsPtr)
{
    kEventGet(FORCE_READY | VISION_READY, RK_EVENT_ALL, NULL, RK_WAIT_FOREVER);
    kEventSet(displayTaskHandle, DISPLAY_READY);
    while(1)
    {
        ESTIMATE force, direction;
        if (Read_(&forceMrm, &force) &&
            Read_(&directionMrm, &direction) &&
            EstimatesUsable(force.stamp, direction.stamp, kTickGet()))
        {
            UpdateCartesianReference(force.value, direction.value);
        }
        else
        {
            RequestSupervisoryHold();
        }
        kSleepRelease(2U);
    }
}

VOID DisplayTask(VOID *argsPtr)
{
    kEventGet(DISPLAY_READY, RK_EVENT_ALL, NULL, RK_WAIT_FOREVER);
    while(1)
    {
        ESTIMATE force, direction;
        if (Read_(&forceMrm, &force) &&
            Read_(&directionMrm, &direction))
        {
            DisplayEstimates(force.value, direction.value);
        }
        kSleepRelease(20U);
    }
}

VOID kApplicationInit(VOID)
{
    INIT_TASK(ForceTask, forceTask, 2U);
    INIT_TASK(VisionTask, visionTask, 4U);
    INIT_TASK(MotionTask, motionTask, 3U);
    INIT_TASK(DisplayTask, displayTask, 12U);
    /* Publishers initialise their own MRMs before signalling Motion. */
}
```

### STM32F103RB serial output — 1

Firmware source `01_multirate.c`.

```text
RK0 interaction design | 01_multirate | 100 Hz
tick=0 motion hold
tick=0 display force=100 direction=200
tick=2 motion force=102 direction=200
tick=4 motion force=104 direction=200
tick=6 motion force=106 direction=205
tick=8 motion force=108 direction=205
tick=10 motion force=110 direction=205
tick=12 motion force=112 direction=210
tick=20 display force=120 direction=220
tick=40 display force=140 direction=240
PASS
```

The startup handshake is explicit: Motion waits for both publisher initialisations, then releases Display. A ready event signifies object initialisation, not necessarily the existence of a first valid publication; `Read_()` checks that separately.

### Consequences and verification

MRM preserves each publication's integrity and decouples publication from reading; it cannot make two independent measurements simultaneous or guarantee fresh-enough data. The controller must reject unsuitable timestamps. `kSleepRelease()` maintains its phase grid while skipped releases are not accumulated into obsolete control jobs. Verify worst-case producer and controller response times, measurement age and the behaviour when one source stops. This adapts the original DocBook's cascaded robot example (§9.10.1.3); no robotic plant results are claimed.

## 2. Discarding obsolete work — a process display

### Engineering problem

A field instrument samples pressure faster than its LCD can refresh. During a display operation that occasionally runs long, multiple refresh opportunities may pass. Displaying every old pressure value afterwards makes the screen lag behind the physical process and can starve other activities without conveying additional useful information.

### Interactions and design rationale

The measurement task owns new observations. The display is interested in the last observation and has no obligation to show every one. Represent the pending reading using an overwrite mailbox; use periodic releases rather than a catch-up loop. A separate historical recorder would have a different contract and would require a loss-accounted record stream.

The mailbox contains a complete pressure reading, including its acquisition tick. Its ownership binding identifies the display as its consumer if a consuming receive is added later; this example peeks, leaving the latest value available.

### Implementation

**UML sequence — representative interaction**

```mermaid
sequenceDiagram
participant P as PressureTask (p3)
participant B as pressureBox (mailbox)
participant D as DisplayTask (p10)
participant LCD as LCD
Note over P,D: One replaceable record. Pressure period 2 ticks — display period 10 ticks.
P->>B: kMailboxOverwrite(reading A)
D->>B: kMailboxPeek()
B-->>D: Copy A — slot remains populated
D->>LCD: DrawPressure(A)
P->>B: kMailboxOverwrite(reading B)
P->>B: kMailboxOverwrite(reading C)
P->>B: kMailboxOverwrite(reading D)
LCD-->>D: Refresh completes after overrun
D->>D: kSleepRelease(10U) — no catch-up backlog
D->>B: kMailboxPeek()
B-->>D: Latest reading D and stamp
alt Fresh reading
D->>LCD: DrawPressure(D)
else Empty or expired
D->>LCD: DrawPressureUnavailable()
end
```



```c
typedef struct
{
    ULONG pressurePa;
    RK_TICK stamp;
} PRESSURE_READING;

DECLARE_TASK(PressureTask, pressureTask)
DECLARE_TASK(DisplayTask, displayTask)
static RK_MAILBOX pressureBox;
static ULONG pressureStorage[2];

VOID PressureTask(VOID *argsPtr)
{
    while(1)
    {
        PRESSURE_READING reading;
        reading.pressurePa = ReadPressurePa(&reading.stamp);
        kMailboxOverwrite(&pressureBox, &reading);
        kSleepRelease(2U);
    }
}

VOID DisplayTask(VOID *argsPtr)
{
    while(1)
    {
        PRESSURE_READING reading;
        if (kMailboxPeek(&pressureBox, &reading) == RK_ERR_SUCCESS &&
            (RK_TICK)(kTickGet() - reading.stamp) <= 25U)
        {
            DrawPressure(reading.pressurePa);
        }
        else
        {
            DrawPressureUnavailable();
        }
        kSleepRelease(10U);
    }
}

VOID kApplicationInit(VOID)
{
    INIT_TASK(PressureTask, pressureTask, 3U);
    INIT_TASK(DisplayTask, displayTask, 10U);
    kMailboxInit(&pressureBox, pressureStorage, 2U, displayTaskHandle);
}
```

### STM32F103RB serial output — 2

Firmware source `02_process_display.c`.

```text
RK0 interaction design | 02_process_display | 100 Hz
tick=0 draw=100000 Pa age=0 ticks
display busy for 27 ticks
tick=30 draw=100300 Pa age=0 ticks
tick=40 draw=100400 Pa age=0 ticks
tick=50 draw=100500 Pa age=0 ticks
PASS
```

### Consequences and verification

The pressure stream deliberately coalesces; the screen's next update is related to the present physical value. A `kSleepUntil()` loop which advances a local anchor on each iteration follows a different policy: a missed target may return `RK_ERR_ELAPSED_PERIOD` without suspending, so unbounded catch-up would not be suitable for this display. Delay the display and verify that it never renders a backlog of obsolete samples. The pressure age threshold is an example UI requirement, not a measured bound.

## 3. Averaging sensor streams — environmental monitoring and measurement fusion

### Engineering problem

A ventilation or environmental monitor periodically acquires temperature, humidity, CO₂ concentration and airflow. Raw readings arrive more frequently than useful reported averages. A slower analysis task must calculate a ten-sample average **separately for each sensor** without confusing unlike physical quantities or silently treating a gap as an uninterrupted sampling window.

The historical RK0 DocBook actually contains this application: a periodic interrupt (emulated by a timer), an urgent forwarding task and a lower-priority consumer that computes separate per-sensor averages. In the older interface the forwarding stage used a mailbox followed by a message queue, dropping a sample when the queue filled. Current RK0 provides a one-slot mailbox and bounded asynchronous messages by transferable ownership, which preserve the distinction between interrupt admission, buffered work and analysis.

### Interactions and design rationale

The sampling interrupt produces a completed reading and per-sensor sequence number; ForwardTask receives one copied record at a time and transfers it through a bounded pool to AverageTask. The interrupt is not permitted to wait for storage. ForwardTask also uses non-blocking allocation: when there is insufficient buffering, a lost record must be observable rather than creating backpressure against the physical sampling rate. A lower-priority average task processes each sensor in its own acquisition sequence. The number of records in a window is not the number of notifications.

Do not average temperature, humidity, CO₂ and airflow into a single numeric quantity. Each average is in its own calibrated unit. A sequence gap invalidates a partial contiguous window. Use acquisition timestamps for freshness; a sensor that stops sending must be detected independently of later records.

### Implementation A — windowed averages of four independent streams

**UML sequence — representative interaction**

```mermaid
sequenceDiagram
participant I as SensorCapture IRQ
participant B as rawBox (mailbox)
participant F as ForwardTask (p3)
participant P as samplePool
participant E as averageEndpoint
participant A as AverageTask (p7)
Note over I,A: rawBox: 1 record, owned by ForwardTask. Pool: 16 blocks, no ceiling.
F->>B: kMailboxRecv(FOREVER)
A->>E: kMesgWait(ForwardTask, FOREVER)
I->>I: Read sample — increment per-sensor sequence
I->>B: kMailboxSend(sample, NO_WAIT)
alt Mailbox admitted
B-->>F: Receive copied sensor record
F->>P: kMesgAlloc(NO_WAIT)
alt Free block
P-->>F: Allocated block — fill payload
F->>E: kMesgSend(AverageTask, block)
E-->>A: kMesgWait returns owned message
A->>A: Copy SENSOR_SAMPLE locally
A->>P: kMesgFree(block)
A->>A: Check sequence and validity — accumulate
Note over A: Publish each sensor's own 10-sample mean
Note over F,P: On send failure, free the allocated block and count poolDrops.
else No free block
F->>F: Count poolDrops
end
else Mailbox full
I->>I: Count interruptDrops — never block
end
```



```c
#define N_SENSORS 4U
#define WINDOW_SIZE 10U
#define N_BLOCKS 16U
#define TEMPERATURE 0U
#define HUMIDITY    1U
#define CO2         2U
#define AIRFLOW     3U

typedef struct
{
    ULONG sensorId, sequence, value;
    RK_TICK stamp;
} SENSOR_SAMPLE;

typedef struct
{
    ULONG lastSequence, count, sum;
    RK_TICK lastStamp;
} SENSOR_WINDOW;

DECLARE_TASK(ForwardTask, forwardTask)
DECLARE_TASK(AverageTask, averageTask)
static RK_MAILBOX rawBox;
static ULONG rawStorage[4];
static RK_MESG_ENDPOINT forwardEndpoint, averageEndpoint;
RK_DECLARE_MESG_POOL(samplePool, sampleStorage, SENSOR_SAMPLE, N_BLOCKS)

static ULONG sequence[N_SENSORS];
static volatile ULONG interruptDrops, poolDrops;
static SENSOR_WINDOW windows[N_SENSORS];

/* Driver returns a completed sensor conversion; never performs a slow
   blocking I/O transaction from the interrupt. */
VOID SensorCapture_IRQHandler(VOID)
{
    SENSOR_SAMPLE sample;
    if (ReadCompletedSensorSample(&sample.sensorId, &sample.value,
                                   &sample.stamp) &&
        sample.sensorId < N_SENSORS)
    {
        sample.sequence = ++sequence[sample.sensorId];
        if (kMailboxSend(&rawBox, &sample, RK_NO_WAIT) != RK_ERR_SUCCESS)
        {
            ++interruptDrops;
        }
    }
}

VOID ForwardTask(VOID *argsPtr)
{
    EnableSensorCaptureInterrupt();
    while(1)
    {
        SENSOR_SAMPLE sample;
        kMailboxRecv(&rawBox, &sample, RK_WAIT_FOREVER);
        RK_MESG *mesgPtr = NULL;
        if (kMesgAlloc(&samplePool, &mesgPtr, RK_NO_WAIT) != RK_ERR_SUCCESS)
        {
            ++poolDrops;
            continue;
        }
        *RK_MESG_PAYLOAD(mesgPtr, SENSOR_SAMPLE) = sample;
        if (kMesgSend(averageTaskHandle, mesgPtr) != RK_ERR_SUCCESS)
        {
            kMesgFree(mesgPtr);
            ++poolDrops;
        }
    }
}

static VOID Accumulate_(SENSOR_SAMPLE const *samplePtr)
{
    SENSOR_WINDOW *windowPtr = &windows[samplePtr->sensorId];
    if (samplePtr->sequence != windowPtr->lastSequence + 1UL)
    {
        windowPtr->count = 0UL;
        windowPtr->sum = 0UL;
        ReportSensorSequenceGap(samplePtr->sensorId);
    }
    windowPtr->lastSequence = samplePtr->sequence;
    windowPtr->lastStamp = samplePtr->stamp;
    /* Board validation restricts value range so ten values fit in ULONG. */
    if (!SensorValueValid(samplePtr->sensorId, samplePtr->value))
    {
        windowPtr->count = 0UL;
        windowPtr->sum = 0UL;
        ReportInvalidSensorValue(samplePtr->sensorId);
        return;
    }
    windowPtr->sum += samplePtr->value;
    if (++windowPtr->count == WINDOW_SIZE)
    {
        PublishSensorAverage(samplePtr->sensorId,
                             windowPtr->sum / WINDOW_SIZE,
                             windowPtr->lastStamp);
        windowPtr->count = 0UL;
        windowPtr->sum = 0UL;
    }
}

VOID AverageTask(VOID *argsPtr)
{
    while(1)
    {
        RK_MESG *mesgPtr = NULL;
        kMesgWait(forwardTaskHandle, &mesgPtr, RK_WAIT_FOREVER);
        SENSOR_SAMPLE sample = *RK_MESG_PAYLOAD(mesgPtr, SENSOR_SAMPLE);
        kMesgFree(mesgPtr);
        Accumulate_(&sample);
    }
}

VOID kApplicationInit(VOID)
{
    INIT_TASK(ForwardTask, forwardTask, 3U);
    INIT_TASK(AverageTask, averageTask, 7U);
    kMailboxInit(&rawBox, rawStorage, 4U, forwardTaskHandle);
    kMesgEndpointInit(&forwardEndpoint, forwardTaskHandle, RK_MESG_SEND_ONLY);
    kMesgEndpointInit(&averageEndpoint, averageTaskHandle, RK_MESG_SEND_RECV);
    kMesgPoolInit(&samplePool, sampleStorage, sizeof(SENSOR_SAMPLE),
                  N_BLOCKS, RK_MESG_PRIO_CEILING_NONE);
}
```

### STM32F103RB serial output — 3A

Firmware source `03a_sensor_average.c`.

```text
RK0 interaction design | 03a_sensor_average | 100 Hz
sensor=2 sequence gap; restart window
sensor=0 mean=1005 last-seq=10 tick=69
sensor=1 mean=2005 last-seq=10 tick=71
sensor=3 mean=4005 last-seq=10 tick=75
sensor=2 mean=3010 last-seq=15 tick=113
interrupt-drops=1 pool-drops=0 gaps=1
PASS
```

In contrast to the historical notification-driven queue consumer, the current endpoint can directly wait for the next transferred block. There is no separate event needed to announce a queued message, and no application-managed wakeup race between checking the endpoint and waiting. The pool uses **no priority ceiling**, since the application tolerates accounted loss rather than retaining a scarce block at protected urgency. Monitor `interruptDrops` and `poolDrops` through a suitable counter-snapshot interface. Check window continuity, pool exhaustion, interleaved sensor sequences, invalid readings and stopped sources. This restores the March DocBook's §7.1.3.7.2, rather than merely using an invented averaging demo.

### Variant B — fusion of comparable measurements in one round

Three calibrated temperature probes measure the same well-mixed process chamber. The control system uses their mean only when all three measurements belong to the same acquisition round and are valid. An old reading, a duplicate from one probe or a failed conversion must not count as a third independent measurement.

**Design rationale.**

Fusion owns the round number and requests one measurement from each independent sensor task. Each producer replies with its sensor identity, round, temperature and acquisition timestamp. A one-record mailbox suffices because the collectors and producers may use backpressure, and the highest-priority Fusion task drains it. It is not the definition of a round: that definition is maintained by Fusion's membership mask. Each sensor sends exactly one response for each request, including a failure record. No new round is opened before all three responses have been accounted for.

A shared release does not imply physical simultaneity. The driver must timestamp the actual acquisition and the aggregator must check the spread and admissibility. If simultaneous sampling is a physical requirement, use hardware-triggered conversions. Averaging is appropriate only for comparable calibrated measurements; outlier and failure policy are application requirements.

### Implementation B — averaging three redundant probes in one acquisition round

**UML sequence — representative interaction**

```mermaid
sequenceDiagram
participant F as FusionTask (p2)
participant B as sampleBox (mailbox)
participant A as ProbeATask (p4)
participant C as ProbeBTask (p5)
participant D as ProbeCTask (p6)
Note over F,D: One copied pending sample, owned by FusionTask. Round number remains stable until all responses are accounted for.
F->>F: Increment round — clear receivedMask and validMask
F-)A: kEventSet(ACQUIRE)
F-)C: kEventSet(ACQUIRE)
F-)D: kEventSet(ACQUIRE)
F->>B: kMailboxRecv(FOREVER)
A->>B: kMailboxSend(round, sensorId=0, value, stamp)
B-->>F: Record A — check identity and validity
F->>B: kMailboxRecv(FOREVER)
C->>B: kMailboxSend(round, sensorId=1, value, stamp)
B-->>F: Record B — update masks
F->>B: kMailboxRecv(FOREVER)
D->>B: kMailboxSend(round, sensorId=2, value, stamp)
B-->>F: Record C — update masks
alt All three valid and skew acceptable
F->>F: Publish mean of comparable measurements
else Complete but invalid or excessive skew
F->>F: ReportInvalidMeasurementRound()
end
Note over F,D: Reject stale IDs and duplicates — order of probe responses need not be A, B, C.
```



```c
#define ACQUIRE 1UL
#define N_SENSORS 3U
#define ALL_SENSORS 7UL
#define INVALID_TEMP 0xFFFFFFFFUL
#define FUSION_PERIOD 20U

typedef struct
{
    ULONG round, sensorId, milliC;
    RK_TICK stamp;
} SAMPLE;

DECLARE_TASK(ProbeATask, probeATask)
DECLARE_TASK(ProbeBTask, probeBTask)
DECLARE_TASK(ProbeCTask, probeCTask)
DECLARE_TASK(FusionTask, fusionTask)

static RK_MAILBOX sampleBox;
static ULONG sampleStorage[4];
static ULONG round;

static VOID Acquire_(UINT sensorId)
{
    while(1)
    {
        kEventGet(ACQUIRE, RK_EVENT_ALL, NULL, RK_WAIT_FOREVER);
        SAMPLE sample = {0};
        sample.round = round;
        sample.sensorId = sensorId;
        /* On failure, return INVALID_TEMP; capture the actual sample tick. */
        sample.milliC = ReadProbeMilliC(sensorId, &sample.stamp);
        kMailboxSend(&sampleBox, &sample, RK_WAIT_FOREVER);
    }
}

VOID ProbeATask(VOID *argsPtr)
{
    Acquire_(0U);
}

VOID ProbeBTask(VOID *argsPtr)
{
    Acquire_(1U);
}

VOID ProbeCTask(VOID *argsPtr)
{
    Acquire_(2U);
}

VOID FusionTask(VOID *argsPtr)
{
    while(1)
    {
        ++round;
        kEventSet(probeATaskHandle, ACQUIRE);
        kEventSet(probeBTaskHandle, ACQUIRE);
        kEventSet(probeCTaskHandle, ACQUIRE);

        ULONG receivedMask = 0UL;
        ULONG validMask = 0UL;
        ULONG sum = 0UL;
        RK_TICK stamps[N_SENSORS];

        while (receivedMask != ALL_SENSORS)
        {
            SAMPLE sample;
            kMailboxRecv(&sampleBox, &sample, RK_WAIT_FOREVER);
            if (sample.round != round ||
                sample.sensorId >= N_SENSORS)
            {
                continue;
            }
            ULONG bit = 1UL << sample.sensorId;
            if (receivedMask & bit)
            {
                continue;
            }
            receivedMask |= bit;
            stamps[sample.sensorId] = sample.stamp;
            if (sample.milliC != INVALID_TEMP && TemperatureInRange(sample.milliC))
            {
                validMask |= bit;
                sum += sample.milliC;
            }
        }
        if (validMask == ALL_SENSORS && AcquisitionSkewAcceptable(stamps))
        {
            PublishAverageMilliC(sum / N_SENSORS);
        }
        else
        {
            ReportInvalidMeasurementRound();
        }
        kSleepRelease(FUSION_PERIOD);
    }
}

VOID kApplicationInit(VOID)
{
    INIT_TASK(FusionTask, fusionTask, 2U);
    INIT_TASK(ProbeATask, probeATask, 4U);
    INIT_TASK(ProbeBTask, probeBTask, 5U);
    INIT_TASK(ProbeCTask, probeCTask, 6U);
    kMailboxInit(&sampleBox, sampleStorage, 4U, fusionTaskHandle);
}
```

### STM32F103RB serial output — 3B

Firmware source `03b_probe_fusion.c`.

```text
RK0 interaction design | 03b_probe_fusion | 100 Hz
round=1 probe=0 value=24000 tick=0
round=1 probe=1 value=24300 tick=0
round=1 probe=2 value=24600 tick=0
round=1 accepted mean=24300 mC
round=2 probe=0 value=24000 tick=20
round=2 probe=1 value=4294967295 tick=20
round=2 probe=2 value=24600 tick=20
round=2 rejected
round=3 probe=0 value=24000 tick=40
round=3 probe=1 value=24300 tick=40
round=3 probe=2 value=24600 tick=44
round=3 rejected
round=4 probe=0 value=24000 tick=60
round=4 probe=1 value=24300 tick=60
round=4 probe=2 value=24600 tick=60
round=4 accepted mean=24300 mC
PASS
```

**Consequences and verification.**

The mask encodes participant identity; the mailbox encodes storage and admission. Three semaphore posts alone cannot establish round membership. The shared round number is not modified while a requested probe is still constructing its response. A probe permanently failing to respond prevents the next round: a production design must arrange a bounded conversion and failure response or independent fault recovery; changing `RK_WAIT_FOREVER` to a timeout alone does not repair the round protocol. Inject duplicates, stale IDs, failed probes and acquisition skew; only a complete admissible round may publish an average.

## 4. Latest-state publication — vehicle speed distribution

### Engineering problem

Vehicle speed is needed by a cruise-control function, speed-dependent wiper behaviour and infotainment volume adjustment. The consumers run at different rates and have different urgency. They should not compete to remove readings from one queue, nor should a slower consumer force every module to process the full speed history.

### Interactions and design rationale

The speed acquisition task is the sole publisher; the three consumers independently acquire the most recent coherent speed and timestamp. Readers have no obligation to observe every publication. MRM provides these semantics directly, including reader reference lifetimes. The producer does not hold a reader's lock while computing a measurement.

A startup protocol allows the publisher to initialise the MRM in its own context before readers access it. The buffers cover one current publication, potentially pinned earlier publications and a new reservation, subject to the maximum concurrent references. All readers copy into local records and release their references promptly.

### Implementation

**UML sequence — representative interaction**

```mermaid
sequenceDiagram
participant S as SpeedTask (p2)
participant M as speedMrm
participant C as CruiseTask (p3)
participant W as WiperTask (p7)
participant A as AudioTask (p12)
S->>M: kMRMInit() — 5 buffers
S-)C: kEventSet(READY)
S-)W: kEventSet(READY)
S-)A: kEventSet(READY)
S->>M: kMRMReserve() / kMRMPublish(speed A)
C->>M: kMRMGet()
M-->>C: Copy A + reference
C->>M: kMRMUnget()
S->>M: kMRMReserve() / kMRMPublish(speed B)
W->>M: kMRMGet()
M-->>W: Copy B + reference
W->>M: kMRMUnget()
S->>M: kMRMReserve() / kMRMPublish(speed C)
A->>M: kMRMGet()
M-->>A: Copy C + reference
A->>M: kMRMUnget()
Note over S,A: Readers run at different periods (2, 10, 30 ticks). None consumes the publication for another reader.
```



```c
typedef struct
{
    ULONG speedMmPerSecond;
    RK_TICK stamp;
} SPEED_READING;

#define N_BUFFERS 5U
#define SPEED_WORDS (sizeof(SPEED_READING) / sizeof(ULONG))
#define READY 1UL
DECLARE_TASK(SpeedTask, speedTask)
DECLARE_TASK(CruiseTask, cruiseTask)
DECLARE_TASK(WiperTask, wiperTask)
DECLARE_TASK(AudioTask, audioTask)

static RK_MRM speedMrm;
static RK_MRM_BUF speedDescriptors[N_BUFFERS];
static ULONG speedStorage[N_BUFFERS][SPEED_WORDS];

static RK_BOOL ReadSpeed_(SPEED_READING *readingPtr)
{
    RK_MRM_BUF *bufPtr = kMRMGet(&speedMrm, readingPtr);
    if (bufPtr == NULL)
    {
        return RK_FALSE;
    }
    kMRMUnget(&speedMrm, bufPtr);
    return RK_TRUE;
}

VOID SpeedTask(VOID *argsPtr)
{
    kMRMInit(&speedMrm, speedDescriptors, speedStorage,
             N_BUFFERS, SPEED_WORDS);
    kEventSet(cruiseTaskHandle, READY);
    kEventSet(wiperTaskHandle, READY);
    kEventSet(audioTaskHandle, READY);
    while(1)
    {
        SPEED_READING reading;
        reading.speedMmPerSecond = MeasureVehicleSpeed(&reading.stamp);
        RK_MRM_BUF *bufPtr = kMRMReserve(&speedMrm);
        if (bufPtr != NULL)
        {
            kMRMPublish(&speedMrm, bufPtr, &reading);
        }
        else
        {
            ReportSpeedPublicationFailure();
        }
        kSleepRelease(2U);
    }
}

VOID CruiseTask(VOID *argsPtr)
{
    kEventGet(READY, RK_EVENT_ALL, NULL, RK_WAIT_FOREVER);
    while(1)
    {
        SPEED_READING reading;
        if (ReadSpeed_(&reading) && SpeedValidForCruise(reading.stamp))
        {
            EvaluateCruiseReference(reading.speedMmPerSecond);
        }
        else
        {
            ReportSpeedUnavailable();
        }
        kSleepRelease(2U);
    }
}

VOID WiperTask(VOID *argsPtr)
{
    kEventGet(READY, RK_EVENT_ALL, NULL, RK_WAIT_FOREVER);
    while(1)
    {
        SPEED_READING reading;
        if (ReadSpeed_(&reading) && SpeedValidForWipers(reading.stamp))
        {
            AdjustWiperMode(reading.speedMmPerSecond);
        }
        kSleepRelease(10U);
    }
}

VOID AudioTask(VOID *argsPtr)
{
    kEventGet(READY, RK_EVENT_ALL, NULL, RK_WAIT_FOREVER);
    while(1)
    {
        SPEED_READING reading;
        if (ReadSpeed_(&reading) && SpeedValidForAudio(reading.stamp))
        {
            AdjustVolumeCompensation(reading.speedMmPerSecond);
        }
        kSleepRelease(30U);
    }
}

VOID kApplicationInit(VOID)
{
    INIT_TASK(SpeedTask, speedTask, 2U);
    INIT_TASK(CruiseTask, cruiseTask, 3U);
    INIT_TASK(WiperTask, wiperTask, 7U);
    INIT_TASK(AudioTask, audioTask, 12U);
}
```

### STM32F103RB serial output — 4

Firmware source `04_vehicle_speed.c`.

```text
RK0 interaction design | 04_vehicle_speed | 100 Hz
tick=0 cruise=10000 mm/s
tick=0 wiper speed=10000
tick=0 audio speed=10000
tick=2 cruise=10200 mm/s
tick=4 cruise=10400 mm/s
tick=6 cruise=10600 mm/s
tick=10 wiper speed=11000
tick=20 wiper speed=12000
tick=30 wiper speed=13000
tick=30 audio speed=13000
tick=40 wiper speed=14000
tick=50 wiper speed=15000
tick=60 wiper speed=16000
tick=60 audio speed=16000
PASS
```

### Consequences and verification

A reader that takes a copy can be preempted by a new publication without corrupting the acquired record. A slow audio task does not drain messages that Cruise needs. Compare this with a common FIFO, which would represent consumption history rather than independent access to present state. Publication age and input validity are still checked by each consumer according to its own requirements. This is the original DocBook's immediate state-transfer example (§9.10.1.2), adapted to the current publisher-owned MRM API. It is an architecture illustration, not road-vehicle control software or a safety claim.

## 5. Persistent alarm state — detection, observation and acknowledgement

### Engineering problem

An industrial panel receives over-temperature and low-pressure indications. A short-lived alarm must remain visible until acknowledged even if the physical condition clears. Acknowledgement is not clearance: an active condition remains active after the operator acknowledges it. Both the panel and a remote monitoring task need to see the state without consuming it.

### Interactions and design rationale

AlarmSensorTask is responsible for physical conditions; OperatorTask is responsible for acknowledgement; PanelTask and TelemetryTask observe snapshots. The authoritative state is a monitor-protected record of active and unacknowledged conditions, not a collection of consumable task-event bits. A condition-variable broadcast announces a state transition; each observer maintains its own last-seen generation. The mutex protects both changes and copying.

The earlier DocBook supervisor is an event hub for pressure, temperature and airflow notifications. A simple event hub is sufficient for hints directing a handler to an authoritative source; it is not in itself an alarm-state model. This pattern deliberately represents state rather than a chronological alarm history. If regulation or maintenance requires every transition, add a persistent journal separately rather than treating the generation number as a history. The example uses a bit per alarm source and combines repeated unacknowledged occurrences; per-occurrence acknowledgement instead needs identities.

### Implementation

**UML sequence — representative interaction**

```mermaid
sequenceDiagram
participant S as AlarmSensorTask (p2)
participant M as alarmMutex + alarms + alarmChanged
participant P as PanelTask (p6)
participant T as TelemetryTask (p10)
participant O as OperatorTask (p5)
Note over S,O: Condition variable + PIP mutex. Both observers have already read the initial generation.
P->>M: kMutexLock() — generation unchanged
P->>M: kCondVarWait() — atomically release mutex
T->>M: kMutexLock() — generation unchanged
T->>M: kCondVarWait() — release mutex
S->>M: kMutexLock()
S->>M: Set active and unacknowledged — generation++
S->>M: kCondVarBroadcast()
S->>M: kMutexUnlock()
M-->>P: Wait completes with mutex reacquired
P->>M: Copy state — kMutexUnlock()
M-->>T: Wait completes with mutex reacquired
T->>M: Copy state — kMutexUnlock()
O->>M: kMutexLock() — acknowledge selected generation
alt Generation still matches
O->>M: Clear selected unacknowledged bits — generation++
O->>M: kCondVarBroadcast()
else Obsolete acknowledgement
Note over M,O: Leave state unchanged
end
O->>M: kMutexUnlock()
Note over S,O: Acknowledgement does not clear active physical cause. Both observers re-read the protected state.
```



```c
#define OVER_TEMP 1UL
#define LOW_PRESS 2UL
#define ALL_ALARMS (OVER_TEMP | LOW_PRESS)

typedef struct
{
    ULONG active, unacknowledged, generation;
} ALARM_STATE;

DECLARE_TASK(AlarmSensorTask, alarmSensorTask)
DECLARE_TASK(OperatorTask, operatorTask)
DECLARE_TASK(PanelTask, panelTask)
DECLARE_TASK(TelemetryTask, telemetryTask)
static RK_MUTEX alarmMutex;
static RK_SLEEP_QUEUE alarmChanged;
static ALARM_STATE alarms;

static VOID UpdatePhysical_(ULONG present)
{
    kMutexLock(&alarmMutex, RK_WAIT_FOREVER);
    ULONG rising = present & ~alarms.active;
    if (present != alarms.active)
    {
        alarms.active = present;
        alarms.unacknowledged |= rising;
        ++alarms.generation;
        kCondVarBroadcast(&alarmChanged);
    }
    kMutexUnlock(&alarmMutex);
}

static VOID Acknowledge_(ULONG selected, ULONG observedGeneration)
{
    kMutexLock(&alarmMutex, RK_WAIT_FOREVER);
    /* Do not acknowledge a later alarm using an obsolete display snapshot. */
    if (alarms.generation == observedGeneration &&
        (alarms.unacknowledged & selected))
    {
        alarms.unacknowledged &= ~selected;
        ++alarms.generation;
        kCondVarBroadcast(&alarmChanged);
    }
    kMutexUnlock(&alarmMutex);
}

static VOID Observe_(ULONG *seenPtr, ALARM_STATE *snapshotPtr)
{
    kMutexLock(&alarmMutex, RK_WAIT_FOREVER);
    while (*seenPtr == alarms.generation)
    {
        kCondVarWait(&alarmChanged, &alarmMutex, RK_WAIT_FOREVER);
    }
    *snapshotPtr = alarms;
    *seenPtr = alarms.generation;
    kMutexUnlock(&alarmMutex);
}

VOID AlarmSensorTask(VOID *argsPtr)
{
    while(1)
    {
        UpdatePhysical_(ReadAlarmInputs() & ALL_ALARMS);
        kSleepRelease(1U);
    }
}

VOID OperatorTask(VOID *argsPtr)
{
    while(1)
    {
        /* HMI supplies the selected bits and snapshot generation it showed. */
        ULONG selected, observedGeneration;
        WaitForOperatorAcknowledgement(&selected, &observedGeneration);
        Acknowledge_(selected, observedGeneration);
    }
}

VOID PanelTask(VOID *argsPtr)
{
    ULONG seen = 0UL;
    while(1)
    {
        ALARM_STATE snapshot;
        Observe_(&seen, &snapshot);
        RenderAlarmPanel(&snapshot);
    }
}

VOID TelemetryTask(VOID *argsPtr)
{
    ULONG seen = 0UL;
    while(1)
    {
        ALARM_STATE snapshot;
        Observe_(&seen, &snapshot);
        ReportAlarmState(&snapshot);
    }
}

VOID kApplicationInit(VOID)
{
    INIT_TASK(AlarmSensorTask, alarmSensorTask, 2U);
    INIT_TASK(OperatorTask, operatorTask, 5U);
    INIT_TASK(PanelTask, panelTask, 6U);
    INIT_TASK(TelemetryTask, telemetryTask, 10U);
    alarms.generation = 1UL; /* every observer receives initial state */
    kCondVarInit(&alarmChanged, &alarmMutex);
    /* This RK0 initialiser also initialises the priority-inheriting mutex. */
}
```

### STM32F103RB serial output — 5

Firmware source `05_alarms.c`.

```text
RK0 interaction design | 05_alarms | 100 Hz
panel gen=1 active=0 unack=0
telemetry gen=1 active=0 unack=0
panel gen=2 active=1 unack=1
telemetry gen=2 active=1 unack=1
panel gen=3 active=0 unack=1
telemetry gen=3 active=0 unack=1
operator acknowledge=1 generation=3
panel gen=4 active=0 unack=0
telemetry gen=4 active=0 unack=0
panel gen=5 active=2 unack=2
telemetry gen=5 active=2 unack=2
operator acknowledge=2 generation=5
panel gen=6 active=2 unack=0
telemetry gen=6 active=2 unack=0
PASS
```

### Consequences and verification

The panel may be delayed or disconnected without clearing the alarm for other observers. An acknowledged but physically active alarm remains in `active`; a cleared but unacknowledged alarm remains in `unacknowledged`. Observer I/O occurs after release of the monitor. The generation check conservatively rejects acknowledgements of obsolete snapshots; the HMI must refresh and allow a new acknowledgement. Specify generation wrap and recovery if the system must handle indefinitely disconnected observers. Test cause active/clear, acknowledge before and after clearance, simultaneous sources and delayed observers. Independent hardware protection is necessary wherever alarm detection is a safety requirement.

## 6. Preserving occurrences — flow-meter pulse accounting

### Engineering problem

A turbine flow meter produces an electrical pulse for a calibrated increment of volume. Several pulses may arrive while the accounting activity is preempted. The accumulated volume must include each detected increment, not merely record that flow occurred.

### Interactions and design rationale

The pulse interrupt produces interchangeable occurrences; the MeterTask consumes each occurrence and updates the total volume. The interaction transfers a **token**, not a sample record. A counting semaphore with an initial value of zero and a bounded maximum preserves multiplicity within its capacity. If a pulse timestamp or direction matters, a token alone is insufficient.

Size capacity against maximum pulse rate and maximum consumer delay, with margin. Here 32 credits are illustrative. Overflow is a measurement-integrity failure; it must not silently turn into a valid smaller total.

### Implementation

**UML sequence — representative interaction**

```mermaid
sequenceDiagram
participant I as FlowPulse IRQ
participant S as pulses (counting semaphore)
participant M as MeterTask (p4)
Note over I,M: kSemaphoreInit(pulses, 0, 32, FIFO). Each admitted pulse is one credit.
M->>M: Enable flow-pulse interrupt
I->>S: kSemaphorePost() — pulse 1
I->>S: kSemaphorePost() — pulse 2
I->>S: kSemaphorePost() — pulse 3
Note over I,M: MeterTask delayed — semaphore retains three arrivals
M->>S: kSemaphorePend(FOREVER)
S-->>M: Credit 1
M->>M: Add calibrated volume
M->>S: kSemaphorePend(FOREVER)
S-->>M: Credit 2
M->>M: Add calibrated volume
M->>S: kSemaphorePend(FOREVER)
S-->>M: Credit 3
M->>M: Add calibrated volume
alt Further burst exceeds capacity
I->>S: kSemaphorePost()
S-->>I: RK_ERR_SEMA_FULL
I->>I: Latch pulseLoss
Note over I,M: Meter marks total unreliable — ISR never waits
end
```



```c
#define MAX_PENDING_PULSES 32U
#define MICROLITRES_PER_PULSE 250UL
DECLARE_TASK(MeterTask, meterTask)
static RK_SEMAPHORE pulses;
static volatile RK_BOOL pulseLoss;
static ULONG totalMicrolitres;

VOID FlowPulse_IRQHandler(VOID)
{
    ClearFlowPulseInterrupt();
    if (kSemaphorePost(&pulses) != RK_ERR_SUCCESS)
    {
        pulseLoss = RK_TRUE;
    }
}

VOID MeterTask(VOID *argsPtr)
{
    EnableFlowPulseInterrupt();
    while(1)
    {
        kSemaphorePend(&pulses, RK_WAIT_FOREVER);
        totalMicrolitres += MICROLITRES_PER_PULSE;
        if (pulseLoss)
        {
            MarkVolumeUnreliable();
        }
        else
        {
            UpdateVolumeEstimate(totalMicrolitres);
        }
    }
}

VOID kApplicationInit(VOID)
{
    INIT_TASK(MeterTask, meterTask, 4U);
    pulseLoss = RK_FALSE;
    totalMicrolitres = 0UL;
    kSemaphoreInit(&pulses, 0U, MAX_PENDING_PULSES, RK_WAIT_FIFO);
    /* Enable the peripheral only after the kernel and object are ready. */
}
```

### STM32F103RB serial output — 6

Firmware source `06_flow_meter.c`.

```text
RK0 interaction design | 06_flow_meter | 100 Hz
volume=250 uL
volume=500 uL
volume=750 uL
volume=1000 uL
volume=1250 uL
attempted=45 accepted=38 lost=7 measured=9500 uL unreliable
PASS
```

### Consequences and verification

A binary semaphore or one event bit cannot retain multiple unconsumed pulses. The counting semaphore does so up to its configured maximum; the application's accumulator is owned by MeterTask. In a real instrument use a suitable cumulative-volume range or explicit rollover accounting. A peripheral hardware counter may better suit very high pulse rates; it can still notify a task to read accumulated counts. Test bursts while MeterTask is delayed, including a deliberate overload, and compare accepted pulses with a calibrated reference. Never infer a lossless measurement from a successful wakeup.

## 7. Observer registration — removable temperature-monitor callbacks

### Engineering problem

A thermal test instrument permits a diagnostic module to subscribe to a threshold crossing while it is checking a sensor. The module removes its subscription after receiving the required observation. Production monitoring should continue regardless of diagnostic subscription lifetime.

### Interactions and design rationale

MonitorTask owns the measurement cycle and invokes a short observer callback in its own context. DiagnosticTask installs the callback and later receives a notification. The registry mutex protects subscription selection, but the callback must run after the mutex has been released; this allows the selected one-shot observer to unregister itself without recursively locking the registry.

The callback transfers exactly one immutable sample to the diagnostic task before setting its event. This is not a general dynamic callback registry: the callback has static code lifetime, and there is one diagnostic subscription with at most one outstanding notification.

### Implementation

**UML sequence — representative interaction**

```mermaid
sequenceDiagram
participant D as DiagnosticTask (p9)
participant R as registryMutex + observerPtr
participant M as MonitorTask (p4)
participant C as ThresholdObserver_ callback
D->>R: kMutexLock() — register callback
D->>R: kMutexUnlock()
D->>D: kEventGet(THRESHOLD_REACHED, FOREVER)
M->>M: Acquire temperature — threshold crossed
M->>R: kMutexLock() — copy observerPtr
M->>R: kMutexUnlock()
M->>C: Invoke selected callback outside lock
Note over M,C: Callback executes in MonitorTask context, not a new task
C->>C: Store immutable diagnosticTemperature
C->>R: kMutexLock() — unregister self
C->>R: kMutexUnlock()
C-)D: kEventSet(THRESHOLD_REACHED)
C-->>M: Return
D->>D: Process observation
M->>R: Next threshold: copy NULL callback
Note over R,D: No second invocation — monitoring continues
```



```c
#define THRESHOLD_REACHED 1UL
typedef VOID (*OBSERVER)(ULONG temperatureMilliC);

DECLARE_TASK(MonitorTask, monitorTask)
DECLARE_TASK(DiagnosticTask, diagnosticTask)
static RK_MUTEX registryMutex;
static OBSERVER observerPtr;
static ULONG diagnosticTemperature;

static VOID Subscribe_(OBSERVER callbackPtr)
{
    kMutexLock(&registryMutex, RK_WAIT_FOREVER);
    observerPtr = callbackPtr;
    kMutexUnlock(&registryMutex);
}

static VOID ThresholdObserver_(ULONG temperatureMilliC)
{
    diagnosticTemperature = temperatureMilliC;
    Subscribe_(NULL); /* static one-shot observer, selected outside lock */
    kEventSet(diagnosticTaskHandle, THRESHOLD_REACHED);
}

static VOID Notify_(ULONG temperatureMilliC)
{
    kMutexLock(&registryMutex, RK_WAIT_FOREVER);
    OBSERVER selectedPtr = observerPtr;
    kMutexUnlock(&registryMutex);
    if (selectedPtr != NULL)
    {
        selectedPtr(temperatureMilliC);
    }
}

VOID MonitorTask(VOID *argsPtr)
{
    RK_BOOL wasAbove = RK_FALSE;
    while(1)
    {
        ULONG temperatureMilliC = ReadTemperatureMilliC();
        RK_BOOL above = AboveDiagnosticThreshold(temperatureMilliC);
        if (above && !wasAbove)
        {
            Notify_(temperatureMilliC);
        }
        wasAbove = above;
        RunNormalTemperatureMonitoring(temperatureMilliC);
        kSleepRelease(5U);
    }
}

VOID DiagnosticTask(VOID *argsPtr)
{
    while(1)
    {
        WaitForDiagnosticTestRequest();
        Subscribe_(ThresholdObserver_);
        kEventGet(THRESHOLD_REACHED, RK_EVENT_ALL, NULL, RK_WAIT_FOREVER);
        RecordThresholdObservation(diagnosticTemperature);
    }
}

VOID kApplicationInit(VOID)
{
    INIT_TASK(MonitorTask, monitorTask, 4U);
    INIT_TASK(DiagnosticTask, diagnosticTask, 9U);
    kMutexInit(&registryMutex, RK_PRIO_INHERITANCE, RK_NO_CEILING);
    observerPtr = NULL;
}
```

### STM32F103RB serial output — 7

Firmware source `07_observer.c`.

```text
RK0 interaction design | 07_observer | 100 Hz
tick=0 monitor=24000 mC
tick=1 diagnostic subscribed
tick=5 monitor=24000 mC
tick=10 monitor=31000 mC
tick=10 diagnostic observation=31000 mC
tick=15 monitor=31000 mC
tick=20 monitor=24000 mC
tick=25 monitor=24000 mC
tick=30 monitor=31000 mC
tick=35 monitor=31000 mC
tick=40 monitor=24000 mC
tick=40 diagnostic subscribed
tick=45 monitor=24000 mC
tick=50 monitor=31000 mC
tick=50 diagnostic observation=31000 mC
PASS
```

### Consequences and verification

The observer only captures a threshold transition occurring after its subscription; if a diagnostic requires notification when the condition is already true, it must sample and subscribe atomically or use the persistent-state monitor from Pattern 5. The registry is protected by PIP, but the callback itself is not protected by that mutex; no arbitrary slow I/O belongs in it. Static lifetime and one-shot operation permit the selected callback to remain valid after unlocking. A dynamic registry needs an in-flight reference policy. Test unregistering during notification, delayed diagnostic dispatch and a new subscription after the old event has been consumed.

## 8. Publication and acknowledgement — changing a calibration table

### Engineering problem

A field instrument loads a calibration table from non-volatile storage. A measurement processor and a diagnostic view must adopt the same new table before the configuration task may overwrite its shared staging storage for a subsequent update. A notification saying that a table is ready is not proof that either participant has copied it.

### Interactions and design rationale

ConfigTask owns one staging table. MeasurementTask and DiagnosticTask each receive an independent notification and must acknowledge completion of their last staging-buffer access. Separate acknowledgement bits identify the two obligations; a count of two could mistake duplicate acknowledgements for two distinct readers. The configuration task permits one publication at a time, so no generation is needed in the acknowledgement bits.

The measurement task adopts the table at a defined processing boundary, not halfway through a computation. The example waits for a replacement before starting normal operation and retains its local table. A task-event notification is appropriate because the next publication cannot occur until both participants have acknowledged the current one.

### Implementation

**UML sequence — representative interaction**

```mermaid
sequenceDiagram
participant C as ConfigTask (p5)
participant S as staging table
participant M as MeasurementTask (p3)
participant D as DiagnosticTask (p10)
C->>S: Load and validate table
C-)M: kEventSet(TABLE_READY)
C-)D: kEventSet(TABLE_READY)
C->>C: kEventGet(MEASUREMENT_ACK | DIAGNOSTIC_ACK, ALL)
M->>S: Copy at processing boundary
S-->>M: Local calibration table
M-)C: kEventSet(MEASUREMENT_ACK)
Note over C,D: One acknowledgement is insufficient — staging must remain unchanged
D->>S: Copy table
S-->>D: Local diagnostic copy
D-)C: kEventSet(DIAGNOSTIC_ACK)
C->>C: ALL bits observed — wait completes
C->>S: Staging may now be overwritten
Note over M,D: Subsequent computations use private copies, not retained staging pointers
```



```c
#define TABLE_READY 1UL
#define MEASUREMENT_ACK 1UL
#define DIAGNOSTIC_ACK 2UL
#define N_COEFFICIENTS 8U

typedef struct
{
    ULONG version;
    INT coefficient[N_COEFFICIENTS];
} CALIBRATION;

DECLARE_TASK(ConfigTask, configTask)
DECLARE_TASK(MeasurementTask, measurementTask)
DECLARE_TASK(DiagnosticTask, diagnosticTask)
static CALIBRATION staging;

VOID ConfigTask(VOID *argsPtr)
{
    while(1)
    {
        /* Waits for a commissioning/configuration request. */
        WaitForCalibrationUpdate(&staging);
        kEventSet(measurementTaskHandle, TABLE_READY);
        kEventSet(diagnosticTaskHandle, TABLE_READY);
        kEventGet(MEASUREMENT_ACK | DIAGNOSTIC_ACK, RK_EVENT_ALL,
                  NULL, RK_WAIT_FOREVER);
        /* Both copies are complete. Staging can now be overwritten. */
    }
}

VOID MeasurementTask(VOID *argsPtr)
{
    CALIBRATION localTable;
    kEventGet(TABLE_READY, RK_EVENT_ALL, NULL, RK_WAIT_FOREVER);
    localTable = staging;
    kEventSet(configTaskHandle, MEASUREMENT_ACK);
    while(1)
    {
        /* Copy at a boundary between measurements. */
        if (kEventGet(TABLE_READY, RK_EVENT_ALL, NULL, RK_NO_WAIT) ==
            RK_ERR_SUCCESS)
        {
            localTable = staging;
            kEventSet(configTaskHandle, MEASUREMENT_ACK);
        }
        PerformCalibratedMeasurement(&localTable);
        kSleepRelease(2U);
    }
}

VOID DiagnosticTask(VOID *argsPtr)
{
    while(1)
    {
        CALIBRATION localTable;
        kEventGet(TABLE_READY, RK_EVENT_ALL, NULL, RK_WAIT_FOREVER);
        localTable = staging;
        kEventSet(configTaskHandle, DIAGNOSTIC_ACK);
        DisplayCalibration(&localTable);
    }
}

VOID kApplicationInit(VOID)
{
    INIT_TASK(MeasurementTask, measurementTask, 3U);
    INIT_TASK(ConfigTask, configTask, 5U);
    INIT_TASK(DiagnosticTask, diagnosticTask, 10U);
    /* Task-event flags belong to each task; no separate flag object. */
}
```

### STM32F103RB serial output — 8

Firmware source `08_calibration.c`.

```text
RK0 interaction design | 08_calibration | 100 Hz
publish calibration version=1
measurement copied version=1
measurement using version=1
diagnostic copied version=1
both ACKs received for version=1
publish calibration version=2
measurement copied version=2
measurement using version=2
diagnostic copied version=2
both ACKs received for version=2
publish calibration version=3
measurement copied version=3
measurement using version=3
diagnostic copied version=3
both ACKs received for version=3
PASS
```

### Consequences and verification

The acknowledgement explicitly ends one reader's use of the staging buffer, not the lifetime of the adopted local table and not necessarily physical recalibration. If configuration must switch both participants at exactly the same logical phase, add a commit boundary rather than using acknowledgement alone. A slow or missing participant postpones the next update; event acknowledgement does not automatically donate the configuration task's priority to the readers. Test a delayed reader, changed table versions and the absence of overwrites before both acknowledgements. Compare with MRM (Pattern 4), where reader adoption of every version is not required.

## 9. Retaining work with bounded admission — a label printer

### Engineering problem

A barcode workstation requests a printed label for each accepted unit. Printing is slower than reading a barcode, and command storage on a small controller is limited. Losing an accepted label command or replacing it with the newest one would break traceability. Conversely, adding an arbitrarily large queue only hides overload.

### Interactions and design rationale

The ScannerTask translates a scan into a label command; PrinterTask owns the printer and serialises label production. The pending mailbox stores one complete job, copied on successful send. When that slot is full, another scanner send waits. Binding the mailbox to PrinterTask identifies the consumer to whom blocked sender urgency may propagate.

A successful send establishes admission, not that the label has been physically produced. ScannerTask may report acceptance only as admission; PrinterTask reports print outcomes after its driver completes the operation. If the scanner must await the outcome before scanning again, use a transactional request-response relationship instead.

### Implementation

**UML sequence — representative interaction**

```mermaid
sequenceDiagram
participant S as ScannerTask (p4)
participant B as printBox (owned mailbox)
participant P as PrinterTask (p8)
participant H as Printer device
Note over S,P: One pending copied job. PrinterTask is its bound receiver.
S->>B: kMailboxSend(job A, FOREVER)
B-->>S: Admitted A
P->>B: kMailboxRecv(FOREVER)
B-->>P: A copied into local job — slot free
P->>H: Physically print A
S->>B: kMailboxSend(job B, FOREVER)
B-->>S: Admitted B (slot full)
S->>B: kMailboxSend(job C, FOREVER)
Note over S,P: C waits for slot — blocked sender urgency may propagate to owner
H-->>P: Print A completes
P->>P: Report outcome for A
P->>B: kMailboxRecv()
B-->>P: Job B
B-->>S: C admitted into newly available slot
P->>H: Print B
Note over S,H: Admission is not physical completion — no admitted command is overwritten
```



```c
typedef struct
{
    ULONG productId, serialNumber;
} LABEL_JOB;

DECLARE_TASK(ScannerTask, scannerTask)
DECLARE_TASK(PrinterTask, printerTask)
static RK_MAILBOX printBox;
static ULONG printStorage[2];

VOID ScannerTask(VOID *argsPtr)
{
    while(1)
    {
        LABEL_JOB job;
        WaitForBarcode(&job.productId, &job.serialNumber);
        kMailboxSend(&printBox, &job, RK_WAIT_FOREVER);
        ShowLabelAccepted(job.serialNumber);
    }
}

VOID PrinterTask(VOID *argsPtr)
{
    while(1)
    {
        LABEL_JOB job;
        kMailboxRecv(&printBox, &job, RK_WAIT_FOREVER);
        RK_BOOL printed = PrintLabelAndWaitForOutcome(&job);
        RecordPrintOutcome(job.serialNumber, printed);
    }
}

VOID kApplicationInit(VOID)
{
    INIT_TASK(ScannerTask, scannerTask, 4U);
    INIT_TASK(PrinterTask, printerTask, 8U);
    kMailboxInit(&printBox, printStorage, 2U, printerTaskHandle);
}
```

### STM32F103RB serial output — 9

Firmware source `09_printer.c`.

```text
RK0 interaction design | 09_printer | 100 Hz
tick=0 scan serial=1
tick=0 admitted serial=1
tick=0 scan serial=2
tick=0 admitted serial=2
tick=0 scan serial=3
tick=1 print start serial=1
tick=9 printed serial=1
tick=9 admitted serial=3
tick=9 scan serial=4
tick=9 print start serial=2
tick=17 printed serial=2
tick=17 admitted serial=4
tick=17 scan serial=5
tick=17 print start serial=3
tick=25 printed serial=3
tick=25 admitted serial=5
tick=25 print start serial=4
tick=33 printed serial=4
tick=33 print start serial=5
tick=41 printed serial=5
PASS
```

### Consequences and verification

Only one pending job plus the job in the printer's local storage can be admitted at a time. A scanner blocked on a full owned mailbox can raise the receiver's effective priority, but priority cannot shorten the physical print cycle or eliminate an offline printer. The hardware driver must bound operations or provide a fault path, and the station must regulate incoming units when it cannot accept another label. Test a burst of scans while the printer operates slowly; no admitted command may be overwritten. The one-slot mailbox is the modern RK0 service corresponding to the earlier DocBook's mailbox/producer–consumer discussion.

## 10. Superseding commands — ventilation setpoint from a CAN gateway

### Engineering problem

An operator adjusts a variable-speed ventilation fan through a CAN-connected controller. Intermediate absolute speed targets are no longer useful once replaced by newer targets. Replaying a sequence of obsolete targets delays convergence to the operator's current intention.

### Interactions and design rationale

GatewayTask publishes the requested absolute reference and its reception time. FanTask owns the output and executes at its own rate. A one-slot overwrite mailbox represents one replaceable command. Peek implements a persistent desired reference, while age checking distinguishes a still-admissible command from loss of communication.

This replacement policy is valid for an absolute target, not a relative adjustment such as “increase by 100 rpm”, a toggle, or a command with an individual acknowledgement obligation. Those require preserving each command or a separately identified transaction.

### Implementation

**UML sequence — representative interaction**

```mermaid
sequenceDiagram
participant C as CAN network
participant G as GatewayTask (p4)
participant B as fanReference (mailbox)
participant F as FanTask (p5)
participant H as Fan output
C-)G: Absolute target 900 rpm
G->>B: kMailboxOverwrite(900, stamp)
C-)G: Absolute target 1200 rpm
G->>B: kMailboxOverwrite(1200, stamp)
C-)G: Absolute target 1000 rpm
G->>B: kMailboxOverwrite(1000, stamp)
F->>B: kMailboxPeek()
B-->>F: Latest target 1000 — not consumed
alt Reference age admissible
F->>H: ApplyFanReference(1000)
else Missing or stale reference
F->>H: ApplyCommunicationLossPolicy()
end
F->>F: kSleepRelease(5U)
Note over G,H: Absolute target replacement is valid — increments and individually acknowledged commands require retention.
```



```c
typedef struct
{
    ULONG targetRpm;
    RK_TICK stamp;
} FAN_REFERENCE;

DECLARE_TASK(GatewayTask, gatewayTask)
DECLARE_TASK(FanTask, fanTask)
static RK_MAILBOX fanReference;
static ULONG referenceStorage[2];

VOID GatewayTask(VOID *argsPtr)
{
    while(1)
    {
        FAN_REFERENCE reference;
        WaitForCanFanCommand(&reference.targetRpm);
        reference.stamp = kTickGet();
        if (FanTargetAdmissible(reference.targetRpm))
        {
            kMailboxOverwrite(&fanReference, &reference);
        }
    }
}

VOID FanTask(VOID *argsPtr)
{
    while(1)
    {
        FAN_REFERENCE reference;
        if (kMailboxPeek(&fanReference, &reference) == RK_ERR_SUCCESS &&
            ReferenceAgeAdmissible(reference.stamp, kTickGet()))
        {
            ApplyFanReference(reference.targetRpm);
        }
        else
        {
            ApplyCommunicationLossPolicy();
        }
        kSleepRelease(5U);
    }
}

VOID kApplicationInit(VOID)
{
    INIT_TASK(GatewayTask, gatewayTask, 4U);
    INIT_TASK(FanTask, fanTask, 5U);
    kMailboxInit(&fanReference, referenceStorage, 2U, fanTaskHandle);
}
```

### STM32F103RB serial output — 10

Firmware source `10_fan_setpoint.c`.

```text
RK0 interaction design | 10_fan_setpoint | 100 Hz
tick=0 CAN target=1000 rpm
tick=0 CAN target=2000 rpm
tick=0 CAN target=3000 rpm
tick=0 applied target=3000 rpm
tick=5 applied target=3000 rpm
tick=10 applied target=3000 rpm
tick=15 applied target=3000 rpm
tick=20 reference expired; simulated fan safe state
PASS
```

### Consequences and verification

Storage remains bounded and the consumer is not made to execute discarded intermediate intentions. The mailbox does not promise that a target was physically reached, nor does it specify what should happen after loss of communication. The hardware control and fault strategy remain application requirements. Test abrupt changes and stop sending commands; the consumer should use the newest admissible absolute target, never replay a backlog. Compare with retained printer commands in Pattern 9.

## 11. Selecting commands with different semantics — a motor service

### Engineering problem

A motor drive accepts frequent absolute speed commands from a CAN control network and an occasional calibration command from a commissioning interface. A speed update may replace an older pending setpoint; a calibration request must be retained. Mixing them in an overwrite mailbox would permit a setpoint update to erase the calibration. Putting them in one retained queue would force the motor service to process obsolete setpoints.

### Interactions and design rationale

CanTask publishes a replaceable desired speed and CommissionTask submits retained calibration requests. MotorTask owns both receive points. Each mailbox defines its own admission and replacement policy; a short send callback posts a task-event bit identifying which source needs attention. Events are hints, not records. On wakeup MotorTask inspects both indicated sources and gives the retained commissioning request precedence; calibration is modelled as a permitted, bounded operation in a commissioning mode, not a blocking action within a fast motor inner loop.

### Implementation

**UML sequence — representative interaction**

```mermaid
sequenceDiagram
participant C as CanTask (p4)
participant S as speedBox (overwrite)
participant M as MotorTask (p5)
participant B as calibrationBox (retained)
participant K as CommissionTask (p6)
Note over C,K: Both owned by MotorTask — send callbacks installed on both mailboxes
Note over C,K: Motor may be blocked in a bounded commissioning/device operation while inputs accumulate.
C->>S: kMailboxOverwrite(target A)
C-)M: NotifyMotor_ posts SPEED_CHANGED
C->>S: kMailboxOverwrite(target B)
C-)M: NotifyMotor_ posts SPEED_CHANGED
K->>B: kMailboxSend(calibration ID, FOREVER)
K-)M: NotifyMotor_ posts CALIB_PENDING
Note over C,K: Callbacks execute in committing sender context — representative coalesced event set
M->>M: kEventGet(ANY, SPEED_CHANGED | CALIB_PENDING)
M->>B: kMailboxRecv(NO_WAIT)
B-->>M: Retained calibration
M->>M: Execute or reject calibration first
M->>S: kMailboxRecv(NO_WAIT)
S-->>M: Latest target B
M->>M: UpdateMotorDemand(B)
Note over C,K: Inspect both indicated sources — no-wait receive also handles stale hints
```



```c
#define SPEED_CHANGED 1UL
#define CALIB_PENDING 2UL
DECLARE_TASK(CanTask, canTask)
DECLARE_TASK(CommissionTask, commissionTask)
DECLARE_TASK(MotorTask, motorTask)

static RK_MAILBOX speedBox, calibrationBox;
static ULONG speedStorage[1], calibrationStorage[1];

static VOID NotifyMotor_(RK_MAILBOX *mboxPtr)
{
    kEventSet(motorTaskHandle,
              mboxPtr == &speedBox ? SPEED_CHANGED : CALIB_PENDING);
}

VOID CanTask(VOID *argsPtr)
{
    while(1)
    {
        ULONG targetRpm = WaitForAbsoluteSpeedCommand();
        kMailboxOverwrite(&speedBox, &targetRpm);
    }
}

VOID CommissionTask(VOID *argsPtr)
{
    while(1)
    {
        ULONG calibrationId = WaitForCalibrationCommand();
        kMailboxSend(&calibrationBox, &calibrationId, RK_WAIT_FOREVER);
    }
}

VOID MotorTask(VOID *argsPtr)
{
    while(1)
    {
        RK_TASK_EVENT events;
        ULONG command;
        kEventGet(SPEED_CHANGED | CALIB_PENDING, RK_EVENT_ANY,
                  &events, RK_WAIT_FOREVER);
        if ((events & CALIB_PENDING) &&
            kMailboxRecv(&calibrationBox, &command, RK_NO_WAIT) ==
            RK_ERR_SUCCESS)
        {
            if (CommissioningModeAllowsCalibration())
            {
                ExecuteBoundedCalibration(command);
            }
            else
            {
                ReportCalibrationRejected(command);
            }
        }
        if ((events & SPEED_CHANGED) &&
            kMailboxRecv(&speedBox, &command, RK_NO_WAIT) == RK_ERR_SUCCESS)
        {
            UpdateMotorDemand(command);
        }
    }
}

VOID kApplicationInit(VOID)
{
    INIT_TASK(CanTask, canTask, 4U);
    INIT_TASK(CommissionTask, commissionTask, 6U);
    INIT_TASK(MotorTask, motorTask, 5U);
    kMailboxInit(&speedBox, speedStorage, 1U, motorTaskHandle);
    kMailboxInit(&calibrationBox, calibrationStorage, 1U, motorTaskHandle);
    kMboxInstallSendCbk(&speedBox, NotifyMotor_);
    kMboxInstallSendCbk(&calibrationBox, NotifyMotor_);
}
```

### STM32F103RB serial output — 11

Firmware source `11_motor_service.c`.

```text
RK0 interaction design | 11_motor_service | 100 Hz
tick=0 calibration start id=17
tick=3 CAN target=1000
tick=3 CAN target=2000
tick=3 CAN target=3000
tick=8 calibration complete id=17
tick=8 motor demand=3000
PASS
```

### Consequences and verification

The sources retain distinct meanings rather than being encoded as undifferentiated messages. The send callback runs in the committing context with interrupts masked; it must be non-blocking and short. If both source bits are present, handling only one branch without examining the other can leave work pending. A sender awakened by mailbox space may immediately fill the slot again, posting a further hint. Consumer no-wait checks handle stale hints. Analyse the time spent in commissioning work; if normal motor demand cannot tolerate it, separate commissioning and real-time control or use an explicit asynchronous procedure. This adapts the DocBook's queue-selection-via-notify-callback idea to current mailboxes.

## 12. Interrupt-driven stream transport — a UART modem

### Engineering problem

A microcontroller exchanges frames with a serial modem. UART reception and transmission occur in interrupt context, whereas frame parsing, checksum checks and response construction are application work. Several bytes can arrive before the protocol task runs. Conversely, a response may be longer than the hardware transmit register can accept.

### Interactions and design rationale

The UART ISR is the RX producer and TX consumer; ProtocolTask is the RX consumer and TX producer. Two byte FIFOs preserve ordering and provide bounded storage. Task events announce that receive data or transmit space may exist; they need not count individual bytes since the FIFOs retain them. All shared FIFO operations, including queries and interrupt enable/disable decisions, are serialised. The TX-space event is latched so a space notification occurring between a failed write and the task's wait is not lost.

### Implementation

**UML sequence — representative interaction**

```mermaid
sequenceDiagram
participant U as UART peripheral
participant I as UART IRQ
participant R as rxFifo
participant P as ProtocolTask (p5)
participant T as txFifo
Note over I,T: RX and TX are bounded byte FIFOs (128 bytes each) — serialise shared FIFO accesses
U-)I: RX ready
I->>R: kFIFOWrite(byte) in critical section
I-)P: kEventSet(RX_READY)
P->>R: kFIFORead() in critical section
R-->>P: Ordered byte
P->>P: Feed parser — validate completed frame
P->>T: kFIFOWrite(response byte) + enable TX IRQ
U-)I: TX ready
I->>T: kFIFORead()
T-->>I: Next byte
I->>U: Write transmit register
I-)P: kEventSet(TX_SPACE)
Note over P,T: If TX FIFO full, wait on latched TX_SPACE and retry
alt RX overflow or peripheral error
I->>I: Set rxLost
I-)P: kEventSet(RX_LOST)
P->>R: Flush backlog under critical section
P->>P: Reset parser — require valid boundary
end
```



```c
#define RX_READY 1UL
#define TX_SPACE 2UL
#define RX_LOST  4UL
#define FIFO_BYTES 128U
#define ISR_BUDGET 16U
DECLARE_TASK(ProtocolTask, protocolTask)

static RK_FIFO rxFifo, txFifo;
static BYTE rxStorage[FIFO_BYTES] K_ALIGN(RK_WORD_SIZE);
static BYTE txStorage[FIFO_BYTES] K_ALIGN(RK_WORD_SIZE);
static volatile RK_BOOL rxLost;

VOID UART_IRQHandler(VOID)
{
    RK_CR_AREA
    UINT received = 0U, sent = 0U, errors = 0U;
    RK_BOOL lost = RK_FALSE;
    BYTE byte;
    RK_CR_ENTER
    for (UINT i = 0U; i < ISR_BUDGET; ++i)
    {
        INT data = ReadUartByte(&errors); /* negative: no unread byte */
        if (data < 0)
        {
            break;
        }
        byte = (BYTE)data;
        if (kFIFOWrite(&rxFifo, &byte, 1U) != 1U)
        {
            lost = RK_TRUE;
        }
        ++received;
    }
    while (sent < ISR_BUDGET && UartCanTransmit() &&
           kFIFORead(&txFifo, &byte, 1U) == 1U)
    {
        WriteUartRegister(byte);
        ++sent;
    }
    if (kFIFOIsEmpty(&txFifo))
    {
        DisableTxReadyInterrupt();
    }
    if (lost || errors)
    {
        rxLost = RK_TRUE;
    }
    RK_CR_EXIT
    if (received)
    {
        kEventSet(protocolTaskHandle, RX_READY);
    }
    if (lost || errors)
    {
        kEventSet(protocolTaskHandle, RX_LOST);
    }
    if (sent)
    {
        kEventSet(protocolTaskHandle, TX_SPACE);
    }
}

static ULONG ReadByte_(BYTE *bytePtr, RK_BOOL *lostPtr)
{
    RK_CR_AREA
    RK_CR_ENTER
    *lostPtr = rxLost;
    if (rxLost)
    {
        /* No position marker exists for the gap; flush the bounded FIFO. */
        while (kFIFORead(&rxFifo, bytePtr, 1U))
        {
        }
        rxLost = RK_FALSE;
    }
    ULONG count = kFIFORead(&rxFifo, bytePtr, 1U);
    RK_CR_EXIT
    return count;
}

static VOID SendByte_(BYTE byte)
{
    while(1)
    {
        RK_CR_AREA
        RK_CR_ENTER
        ULONG count = kFIFOWrite(&txFifo, &byte, 1U);
        if (count)
        {
            EnableTxReadyInterrupt();
        }
        RK_CR_EXIT
        if (count)
        {
            return;
        }
        kEventGet(TX_SPACE, RK_EVENT_ALL, NULL, RK_WAIT_FOREVER);
    }
}

VOID ProtocolTask(VOID *argsPtr)
{
    EnableUartRxInterrupt();
    while(1)
    {
        RK_TASK_EVENT events;
        kEventGet(RX_READY | RX_LOST, RK_EVENT_ANY, &events, RK_WAIT_FOREVER);
        while(1)
        {
            BYTE byte;
            RK_BOOL lost;
            ULONG count = ReadByte_(&byte, &lost);
            if (lost)
            {
                /* Discard partial framing, then require a new valid boundary. */
                ResetParserAfterReceiveLoss();
            }
            if (!count)
            {
                break;
            }
            if (ParserFeedByte(byte) && ParserFrameValid())
            {
                BYTE response[64];
                ULONG size = BuildModemResponse(response, sizeof response);
                for (ULONG i = 0UL; i < size; ++i)
                {
                    SendByte_(response[i]);
                }
            }
        }
    }
}

VOID kApplicationInit(VOID)
{
    INIT_TASK(ProtocolTask, protocolTask, 5U);
    kFIFOInit(&rxFifo, rxStorage, sizeof rxStorage);
    kFIFOInit(&txFifo, txStorage, sizeof txStorage);
}
```

### STM32F103RB serial output — 12

Firmware source `12_uart_modem.c`.

```text
RK0 interaction design | 12_uart_modem | 100 Hz
valid modem frame=PING
TX bytes=3 (expected 3)
RX loss: FIFO flushed and parser reset
valid modem frame=NEXT
TX bytes=6 (expected 6)
PASS
```

### Consequences and verification

The interrupt does bounded work per activation, while the task handles potentially expensive protocol processing. The board interrupt service must acknowledge causes properly and re-enter when unread hardware data remains. Capacity and flow control must cover RX backlog while ProtocolTask is blocked on TX. The loss event is an indication, not a position marker within the byte stream; the task checks the latched loss flag with the FIFO protected, discards its bounded backlog and resets partial framing. The protocol-specific recovery must re-establish a valid boundary before acting on a command. Measure the exceptional flush duration and size the FIFO accordingly. Test bidirectional bursts, error recovery, an interrupt between a full-FIFO test and wait, and the transition from an empty TX FIFO to an armed interrupt. This pattern makes the distinction between storage and coordination explicit.

## 13. Line discipline — a terminal for an embedded instrument

### Engineering problem

A maintenance technician connects to an instrument through a serial terminal and enters commands such as a status query or a calibration request. Keystrokes, backspaces and CR/LF sequences are editing activity, not commands. The command interpreter should receive only complete committed lines.

### Interactions and design rationale

The UART receive ISR writes bytes to a FIFO and notifies LineTask. LineTask owns the editable line, recognises submission and copies one completed line to a ShellTask-owned mailbox. ShellTask executes commands sequentially on its own local buffer; it never observes intermediate editing or a partially modified line. The mailbox provides backpressure when a command is already pending.

This excerpt supports the common line-editing subset. An incomplete or overlong line is discarded at the next terminator. RX-overflow recovery discards pending bytes and requires a new line delimiter before accepting another command, so an interrupted command is not executed as a valid shorter line.

### Implementation

**UML sequence — representative interaction**

```mermaid
sequenceDiagram
participant U as UART IRQ
participant F as rxFifo
participant L as LineTask (p4)
participant B as lineBox (mailbox)
participant S as ShellTask (p7)
Note over U,S: ISR receives bytes. LineTask owns editing. ShellTask owns command consumption.
U->>F: kFIFOWrite() for each byte: S E R backspace T CR
U-)L: kEventSet(RX_READY)
L->>F: kFIFORead() until drained
F-->>L: Ordered keystrokes
L->>L: EditByte_ — SER, erase R, append T
L->>L: CR commits complete line SET
L->>B: kMailboxSend(SET, FOREVER)
Note over L,B: Full pending line blocks sender — no partial line submitted
S->>B: kMailboxRecv(FOREVER)
B-->>S: Private copy of SET
S->>S: Execute command sequentially
alt Receive loss or malformed line
U-)L: Notify RX_READY with loss flag
L->>F: Flush damaged backlog
L->>L: Discard until new line delimiter
end
```



```c
#define RX_READY 1UL
#define LINE_WORDS 8U
#define LINE_BYTES (LINE_WORDS * sizeof(ULONG))
DECLARE_TASK(LineTask, lineTask)
DECLARE_TASK(ShellTask, shellTask)

static RK_FIFO rxFifo;
static BYTE rxStorage[128] K_ALIGN(RK_WORD_SIZE);
static RK_MAILBOX lineBox;
static ULONG lineStorage[LINE_WORDS];
static ULONG editStorage[LINE_WORDS];
static ULONG length;
static RK_BOOL wasCr, discardLine;
static volatile RK_BOOL rxLost;

VOID UART_IRQHandler(VOID)
{
    RK_CR_AREA
    UINT errors = 0U;
    RK_CR_ENTER
    for (UINT i = 0U; i < 16U; ++i)
    {
        INT data = ReadUartByte(&errors);
        if (data < 0)
        {
            break;
        }
        BYTE byte = (BYTE)data;
        if (kFIFOWrite(&rxFifo, &byte, 1U) != 1U)
        {
            rxLost = RK_TRUE;
        }
    }
    if (errors)
    {
        rxLost = RK_TRUE;
    }
    RK_CR_EXIT
    kEventSet(lineTaskHandle, RX_READY);
}

static VOID EditByte_(CHAR ch, RK_BOOL *submittedPtr)
{
    CHAR *linePtr = (CHAR *)editStorage;
    *submittedPtr = RK_FALSE;
    if (ch == '\n' && wasCr)
    {
        wasCr = RK_FALSE;
        return;
    }
    wasCr = (ch == '\r');
    if (ch == '\r' || ch == '\n')
    {
        if (!discardLine && length != 0U)
        {
            linePtr[length] = 0;
            *submittedPtr = RK_TRUE;
        }
        length = 0U;
        discardLine = RK_FALSE;
    }
    else if (!discardLine)
    {
        if (ch == '\b' || ch == 127)
        {
            if (length)
            {
                --length;
            }
        }
        else if (length + 1U < LINE_BYTES)
        {
            linePtr[length++] = ch;
        }
        else
        {
            discardLine = RK_TRUE;
        }
    }
}

VOID LineTask(VOID *argsPtr)
{
    EnableUartRxInterrupt();
    while(1)
    {
        kEventGet(RX_READY, RK_EVENT_ALL, NULL, RK_WAIT_FOREVER);
        while(1)
        {
            RK_CR_AREA
            BYTE byte;
            ULONG count;
            RK_BOOL submitted = RK_FALSE;
            RK_CR_ENTER
            if (rxLost)
            {
                /* Discard bytes on both sides of the unknown gap. */
                while (kFIFORead(&rxFifo, &byte, 1U))
                {
                }
                length = 0U;
                wasCr = RK_FALSE;
                discardLine = RK_TRUE;
                rxLost = RK_FALSE;
            }
            count = kFIFORead(&rxFifo, &byte, 1U);
            if (count)
            {
                EditByte_((CHAR)byte, &submitted);
            }
            RK_CR_EXIT
            if (!count)
            {
                break;
            }
            if (submitted)
            {
                /* Completed before any later receive loss; copy before reuse. */
                kMailboxSend(&lineBox, editStorage, RK_WAIT_FOREVER);
                memset(editStorage, 0, sizeof editStorage);
            }
        }
    }
}

VOID ShellTask(VOID *argsPtr)
{
    ULONG command[LINE_WORDS];
    while(1)
    {
        kMailboxRecv(&lineBox, command, RK_WAIT_FOREVER);
        ExecuteInstrumentCommand((CHAR const *)command);
    }
}

VOID kApplicationInit(VOID)
{
    INIT_TASK(LineTask, lineTask, 4U);
    INIT_TASK(ShellTask, shellTask, 7U);
    kFIFOInit(&rxFifo, rxStorage, sizeof rxStorage);
    kMailboxInit(&lineBox, lineStorage, LINE_WORDS, shellTaskHandle);
}
```

### STM32F103RB serial output — 13

Firmware source `13_terminal.c`.

```text
RK0 interaction design | 13_terminal | 100 Hz
shell committed line=status
shell committed line=CAL
overlong lines discarded=1 RX loss recoveries=1
PASS
```

### Consequences and verification

The Shell depends on complete-line delivery, not a UART or keyboard implementation. Moving the line discipline to USB CDC, for example, changes the byte transport rather than the interpreter's contract. Backpressure against a slow shell can fill the RX FIFO, so apply flow control or explicit loss policy. The example flushes a bounded FIFO with interrupts masked on detected loss; measure that exceptional critical-section duration against the UART's timing needs. Test backspace, CR/LF, a long line, burst reception and loss during line editing. An admitted line must survive subsequent edits and the shell must never act on an incomplete command.

## 14. Asynchronous device completion — external flash programming

### Engineering problem

A firmware loader receives pages for an external SPI flash device. A page-program operation takes much longer than issuing its command. The flash service must remain able to process a completion indication while the hardware is busy, and the loader must know when the data has been accepted and when programming has actually completed.

### Interactions and design rationale

LoaderTask supplies one request at a time. FlashTask owns the peripheral and a persistent active request; a mailbox admits one complete programming record. A short callback announces pending commands. The device-completion interrupt publishes a completion status and notifies FlashTask. The active object does not wait inside its START handler for an event that only its dispatcher can process; it returns to the outer event wait with an explicit BUSY state. The request is copied into service-owned storage and kept alive until actual completion.

The small fixed-size payload is illustrative; a real firmware loader uses page-sized owned blocks or DMA descriptors. Only one operation may be outstanding. The hardware-specific completion event must be reliably associated with that operation; no retry/reset overlap is permitted here.

### Implementation

**UML sequence — representative interaction**

```mermaid
sequenceDiagram
participant L as LoaderTask (p4)
participant B as requestBox (mailbox)
participant F as FlashTask (p5)
participant H as SPI flash / driver
participant I as FlashCompletion IRQ
Note over L,I: One outstanding operation — activeRequest retained by FlashTask
L->>B: kMailboxSend(program request, FOREVER)
L-)F: RequestPending_ posts PROGRAM_PENDING
L->>L: kEventGet(RESULT_READY, FOREVER)
F->>B: kMailboxRecv(NO_WAIT) when not busy
B-->>F: Copy into activeRequest
F->>F: Set busy = TRUE
F->>H: StartExternalFlashProgram(activeRequest)
H-->>F: Start returns before physical completion
F->>F: Return to outer kEventGet(ANY)
H-)I: Actual programming completed
I->>I: Read and acknowledge completion status
I-)F: kEventSet(PROGRAM_DONE)
F->>F: Match activeRequest — result = ID + status — busy = FALSE
F-)L: kEventSet(RESULT_READY)
L->>L: Report programming result
Note over L,I: An SPI transmit-complete IRQ alone does not prove flash programming completed.
```



```c
#define PROGRAM_PENDING 1UL
#define PROGRAM_DONE 2UL
#define RESULT_READY 4UL
#define PAGE_DATA_WORDS 6U

typedef struct
{
    ULONG sequence, address;
    ULONG data[PAGE_DATA_WORDS];
} PROGRAM_REQUEST;

typedef struct
{
    ULONG sequence, status;
} PROGRAM_RESULT;

DECLARE_TASK(LoaderTask, loaderTask)
DECLARE_TASK(FlashTask, flashTask)
static RK_MAILBOX requestBox;
static ULONG requestStorage[8];
static PROGRAM_REQUEST activeRequest;
static PROGRAM_RESULT result;
static volatile ULONG deviceStatus;
static RK_BOOL busy;

static VOID RequestPending_(RK_MAILBOX *mboxPtr)
{
    kEventSet(flashTaskHandle, PROGRAM_PENDING);
}

/* Board completion hook: asserted when the program operation has ended,
   not merely when its SPI command has been transmitted. */
VOID FlashCompletion_IRQHandler(VOID)
{
    deviceStatus = ReadAndAcknowledgeFlashCompletion();
    kEventSet(flashTaskHandle, PROGRAM_DONE);
}

VOID LoaderTask(VOID *argsPtr)
{
    while(1)
    {
        PROGRAM_REQUEST request;
        WaitForValidatedProgramRequest(&request);
        kMailboxSend(&requestBox, &request, RK_WAIT_FOREVER);
        kEventGet(RESULT_READY, RK_EVENT_ALL, NULL, RK_WAIT_FOREVER);
        ReportProgrammingResult(result.sequence, result.status);
    }
}

VOID FlashTask(VOID *argsPtr)
{
    while(1)
    {
        RK_TASK_EVENT events;
        kEventGet(PROGRAM_PENDING | PROGRAM_DONE, RK_EVENT_ANY,
                  &events, RK_WAIT_FOREVER);
        if ((events & PROGRAM_DONE) && busy)
        {
            result.sequence = activeRequest.sequence;
            result.status = deviceStatus;
            busy = RK_FALSE;
            kEventSet(loaderTaskHandle, RESULT_READY);
        }
        if (!busy &&
            kMailboxRecv(&requestBox, &activeRequest, RK_NO_WAIT) ==
            RK_ERR_SUCCESS)
        {
            busy = RK_TRUE;
            /* Starts background programming; returns before completion. */
            StartExternalFlashProgram(&activeRequest);
        }
    }
}

VOID kApplicationInit(VOID)
{
    INIT_TASK(LoaderTask, loaderTask, 4U);
    INIT_TASK(FlashTask, flashTask, 5U);
    kMailboxInit(&requestBox, requestStorage, 8U, flashTaskHandle);
    kMboxInstallSendCbk(&requestBox, RequestPending_);
    busy = RK_FALSE;
}
```

### STM32F103RB serial output — 14

Firmware source `14_flash_completion.c`.

```text
RK0 interaction design | 14_flash_completion | 100 Hz
tick=0 loader submitted seq=1
tick=0 flash start seq=1 addr=0x1020
tick=5 completion delivered seq=1 status=0
tick=5 loader submitted seq=2
tick=6 flash start seq=2 addr=0x1040
tick=11 completion delivered seq=2 status=1
tick=11 loader submitted seq=3
tick=12 flash start seq=3 addr=0x1060
tick=17 completion delivered seq=3 status=0
PASS
```

### Consequences and verification

Admission, peripheral start, physical completion and response delivery are separate transitions. A start handler that blocks the same dispatcher until it handles completion would prevent its own progress. The board driver must guarantee a completion indication even for failure, or provide a recovery protocol including operation IDs and peripheral reset. Check the chosen flash's actual busy and completion mechanism; not all devices expose a direct completion IRQ. An SPI transfer-complete interrupt alone does not prove programming completed. Test delayed completion, a failed program, and a queued request while busy. Authenticating firmware, address-range validation, rollback protection and power-loss-safe updates are outside this coordination example.

## 15. Shared worker latency — diagnostic export versus flash log maintenance

### Engineering problem

A data logger receives an urgent service request to export a diagnostic snapshot while a shared background worker is performing log maintenance. Raising the export client's priority will not make the sequential worker abandon its current operation or safely interrupt a flash erase.

### Interactions and design rationale

MaintenanceTask posts log-maintenance work, DiagnosticClientTask posts an export request; WorkerTask owns a single admitted-job mailbox. Both commands must be retained and executed by one service task. The latency of a diagnostic request includes any current handler and admitted work ahead of it, not only scheduler latency. PIP can address intermediate-priority CPU interference with an owner, but not the serialisation of incompatible operations within the same executor.

The maintenance job is bounded by the device and application. An export deadline shorter than this non-interruptible work is an architectural conflict, not a priority-tuning problem. Separate workers only where access to the hardware resource can also progress independently.

### Implementation

**UML sequence — representative interaction**

```mermaid
sequenceDiagram
participant M as MaintenanceTask (p7)
participant D as DiagnosticClientTask (p3)
participant B as workBox (owned mailbox)
participant W as WorkerTask (p9)
participant H as Log storage
M->>B: kMailboxSend(LOG_MAINTENANCE)
W->>B: kMailboxRecv()
B-->>W: Maintenance job
W->>H: MaintainLogStorage()
D->>B: kMailboxSend(EXPORT_SNAPSHOT)
B-->>D: Export admitted
D->>D: ReportExportAccepted()
Note over D,H: Urgent export waits behind handler already in progress. Admission is not start or completion.
H-->>W: Existing maintenance completes
W->>B: kMailboxRecv()
B-->>W: Diagnostic export job
W->>W: ExportDiagnosticSnapshot()
Note over D,W: Priority changes cannot interrupt an incompatible physical operation safely.
```



```c
#define LOG_MAINTENANCE 1UL
#define EXPORT_SNAPSHOT 2UL
typedef struct
{
    ULONG kind, requestId;
} WORK_REQUEST;

DECLARE_TASK(MaintenanceTask, maintenanceTask)
DECLARE_TASK(DiagnosticClientTask, diagnosticClientTask)
DECLARE_TASK(WorkerTask, workerTask)
static RK_MAILBOX workBox;
static ULONG workStorage[2];

VOID MaintenanceTask(VOID *argsPtr)
{
    ULONG requestId = 0UL;
    while(1)
    {
        kSleepRelease(1000U);
        WORK_REQUEST request = {LOG_MAINTENANCE, ++requestId};
        kMailboxSend(&workBox, &request, RK_WAIT_FOREVER);
    }
}

VOID DiagnosticClientTask(VOID *argsPtr)
{
    while(1)
    {
        WORK_REQUEST request = {EXPORT_SNAPSHOT, WaitForDiagnosticRequest()};
        kMailboxSend(&workBox, &request, RK_WAIT_FOREVER);
        ReportExportAccepted(request.requestId);
    }
}

VOID WorkerTask(VOID *argsPtr)
{
    while(1)
    {
        WORK_REQUEST request;
        kMailboxRecv(&workBox, &request, RK_WAIT_FOREVER);
        if (request.kind == LOG_MAINTENANCE)
        {
            MaintainLogStorage();
        }
        else if (request.kind == EXPORT_SNAPSHOT)
        {
            ExportDiagnosticSnapshot(request.requestId);
        }
    }
}

VOID kApplicationInit(VOID)
{
    INIT_TASK(DiagnosticClientTask, diagnosticClientTask, 3U);
    INIT_TASK(MaintenanceTask, maintenanceTask, 7U);
    INIT_TASK(WorkerTask, workerTask, 9U);
    kMailboxInit(&workBox, workStorage, 2U, workerTaskHandle);
}
```

### STM32F103RB serial output — 15

Firmware source `15_shared_worker.c`.

```text
RK0 interaction design | 15_shared_worker | 100 Hz
tick=1000 worker maintenance start
tick=1002 urgent export requested
tick=1002 export admitted id=1
tick=1012 worker maintenance end
tick=1012 export id=1 wait=10 ticks
PASS
```

### Consequences and verification

Priority inheritance for a full owned mailbox is scheduling protection; it is not an internal priority queue for already accepted jobs. The diagnostic client reports admission, not completion. A one-slot mailbox bounds pending storage but not the execution duration of arbitrary jobs. Measure request-to-start and request-to-completion under maintenance; if the service requirement is incompatible, partition the work, use hardware permitting parallel access, or design maintenance as resumable bounded steps. Preserve any required flash-write ordering when splitting the handler.

## 16. Single-writer actuation — HVAC supervisory command-response

### Engineering problem

A building HVAC controller must combine temperature and occupancy information, determine a requested fan speed and apply a coordinated actuator command. The temperature and occupancy sensors operate at their respective rates. Writing outputs independently from every sensor would permit inconsistent plant updates and make it difficult to determine which computed command was applied.

### Interactions and design rationale

TemperatureTask and OccupancyTask write a common input store under a PIP mutex. SupervisorTask periodically obtains a coherent software snapshot and computes a control command. ActuatorTask alone owns the physical outputs. A synchronous invocation channel expresses the supervisor's requirement to receive the actuator's execution result. The actuator accepts the complete request, validates it, applies one state transition and replies with the observed result. A CRC can detect accidental frame corruption within its specified coverage; it does not authenticate the command or prove that the physical plant followed the requested state.

The supervisor releases the input mutex *before* calling the actuator. Apart from avoiding a cross-resource dependency, current RK0 disallows channel operations while the caller owns a mutex. The original DocBook used a request buffer and older channel signatures; this implementation uses the current server-bound invocation channel and explicit copied request and reply buffers.

### Implementation

**UML sequence — representative interaction**

```mermaid
sequenceDiagram
participant T as TemperatureTask (p3)
participant O as OccupancyTask (p4)
participant I as inputsMutex + input store
participant S as SupervisorTask (p1)
participant C as actuatorChannel
participant A as ActuatorTask (p8)
T->>I: kMutexLock() — update temperature
T->>I: kMutexUnlock()
O->>I: kMutexLock() — update occupancy
O->>I: kMutexUnlock()
S->>I: kMutexLock() — copy coherent inputs
S->>I: kMutexUnlock()
S->>S: Check freshness — compute APDU + CRC
A->>C: kChannelAccept(FOREVER)
S->>C: kChannelCall(request, FOREVER)
Note over S,A: Supervisor owns no mutex — queued caller urgency propagates
C-->>A: Accepted copied request — effective priority follows caller
A->>A: Validate request — apply one actuator command
A->>C: kChannelReply(result + CRC)
Note over S,A: Reply committed — server retains invocation priority until caller retrieves
C-->>S: Call returns with copied reply
C-->>A: Reply returns — invocation contribution removed
S->>S: Validate reported outcome
```



```c
#define APPLY_CONTROL 0x30UL
#define SETPOINT_MILLI_C 24000UL
#define TEMP_VALID 1UL
#define OCC_VALID  2UL

typedef struct
{
    ULONG temperatureMilliC, occupied, valid;
    RK_TICK temperatureStamp, occupancyStamp;
} HVAC_INPUTS;

typedef struct
{
    ULONG instruction, setpointMilliC, currentMilliC, fanPercent;
    ULONG occupied, sequence, crc, reserved;
} HVAC_APDU;

typedef struct
{
    ULONG sequence, status, appliedFanPercent, crc;
} HVAC_REPLY;

DECLARE_TASK(TemperatureTask, temperatureTask)
DECLARE_TASK(OccupancyTask, occupancyTask)
DECLARE_TASK(SupervisorTask, supervisorTask)
DECLARE_TASK(ActuatorTask, actuatorTask)
static RK_MUTEX inputsMutex;
static HVAC_INPUTS inputs;
static RK_CHANNEL actuatorChannel;

VOID TemperatureTask(VOID *argsPtr)
{
    while(1)
    {
        RK_TICK stamp;
        ULONG temperatureMilliC = ReadTemperatureMilliC(&stamp);
        kMutexLock(&inputsMutex, RK_WAIT_FOREVER);
        inputs.temperatureMilliC = temperatureMilliC;
        inputs.temperatureStamp = stamp;
        inputs.valid |= TEMP_VALID;
        kMutexUnlock(&inputsMutex);
        kSleepRelease(15U);
    }
}

VOID OccupancyTask(VOID *argsPtr)
{
    while(1)
    {
        RK_TICK stamp;
        ULONG occupied = ReadOccupancy(&stamp);
        kMutexLock(&inputsMutex, RK_WAIT_FOREVER);
        inputs.occupied = occupied;
        inputs.occupancyStamp = stamp;
        inputs.valid |= OCC_VALID;
        kMutexUnlock(&inputsMutex);
        kSleepRelease(20U);
    }
}

VOID SupervisorTask(VOID *argsPtr)
{
    ULONG sequence = 0UL;
    while(1)
    {
        HVAC_INPUTS snapshot;
        kMutexLock(&inputsMutex, RK_WAIT_FOREVER);
        snapshot = inputs;
        kMutexUnlock(&inputsMutex);

        if (snapshot.valid == (TEMP_VALID | OCC_VALID) &&
            HvacInputsFresh(&snapshot, kTickGet()))
        {
            HVAC_APDU apdu = {0};
            HVAC_REPLY reply = {0};
            ULONG replyBytes = 0UL;
            apdu.instruction = APPLY_CONTROL;
            apdu.setpointMilliC = SETPOINT_MILLI_C;
            apdu.currentMilliC = snapshot.temperatureMilliC;
            apdu.occupied = snapshot.occupied;
            apdu.sequence = ++sequence;
            apdu.fanPercent = ComputeFanDemand(&snapshot, SETPOINT_MILLI_C);
            apdu.crc = ControlRequestCrc(&apdu);
            RK_CHANNEL_ATTR call = {&apdu, sizeof apdu, &reply,
                                    sizeof reply, &replyBytes};

            RK_ERR err = kChannelCall(&actuatorChannel, &call, RK_WAIT_FOREVER);
            if (err == RK_ERR_SUCCESS && replyBytes == sizeof reply &&
                reply.sequence == sequence && ControlReplyValid(&reply))
            {
                RecordActuatorOutcome(&reply);
            }
            else
            {
                ReportActuatorCommunicationFault();
            }
        }
        else
        {
            ReportInvalidHvacInputs();
        }
        kSleepRelease(10U);
    }
}

VOID ActuatorTask(VOID *argsPtr)
{
    while(1)
    {
        RK_CHANNEL_CALL_DATA call;
        HVAC_APDU apdu;
        ULONG requestBytes = 0UL;
        HVAC_REPLY reply = {0};
        kChannelAccept(&actuatorChannel, &call, &apdu, sizeof apdu,
                       &requestBytes, RK_WAIT_FOREVER);
        if (requestBytes == sizeof apdu)
        {
            reply.sequence = apdu.sequence;
        }
        if (requestBytes == sizeof apdu && ControlRequestValid(&apdu))
        {
            /* Only this task changes HVAC outputs. The driver reports outcome. */
            reply.status = ApplyHvacCommand(&apdu, &reply.appliedFanPercent);
        }
        else
        {
            reply.status = InvalidControlRequestStatus();
            reply.appliedFanPercent = ReadAppliedFanDemand();
        }
        reply.crc = ControlResponseCrc(&reply);
        kChannelReply(&call, &reply, sizeof reply);
    }
}

VOID kApplicationInit(VOID)
{
    INIT_TASK(SupervisorTask, supervisorTask, 1U);
    INIT_TASK(TemperatureTask, temperatureTask, 3U);
    INIT_TASK(OccupancyTask, occupancyTask, 4U);
    INIT_TASK(ActuatorTask, actuatorTask, 8U);
    kMutexInit(&inputsMutex, RK_PRIO_INHERITANCE, RK_NO_CEILING);
    kChannelInit(&actuatorChannel, &actuatorTaskHandle, SYNCH_INVOCATION);
}
```

### STM32F103RB serial output — 16

Firmware source `16_hvac.c`.

```text
RK0 interaction design | 16_hvac | 100 Hz
tick=0 waiting for valid HVAC inputs
tick=10 actuator seq=1 fan=20% effective-prio=1
tick=10 supervisor reply seq=1 status=0 fan=20%
tick=20 actuator seq=2 fan=20% effective-prio=1
tick=20 supervisor reply seq=2 status=0 fan=20%
tick=30 actuator seq=3 fan=20% effective-prio=1
tick=30 supervisor reply seq=3 status=0 fan=20%
PASS
```

### Consequences and verification

The sensor snapshot is coherent as software state, but timestamps must establish whether its constituent measurements are sufficiently recent. The actuator is not a permanently high-priority task: the queued caller donates urgency; after acceptance the server follows the caller's effective priority, subject to other contributions. Reply commitment and retrieval are separate: RK0 retains the invocation's scheduling relationship until the client obtains its reply. A channel call alone does not establish actuator response-time bounds.

This version makes the command-response contract explicit and deliberately waits for a reply. The device service must return under its operating/fault assumptions; an independent supervisory recovery design is required if that cannot be assured. Where the caller has a bounded wait, apply the timeout and duplicate-operation reasoning of Pattern 20. Verify serialised output changes, input age, rejected commands and priority behaviour while the actuator handles an invocation. This is a current-API adaptation of the DocBook's HVAC example (§9.9.1), not a new experimental result.

## 17. Transferable resource ownership — vibration acquisition

### Engineering problem

An industrial vibration monitor captures blocks of accelerometer readings and computes their energy or spectral features. Copying large blocks repeatedly wastes scarce MCU memory and processor time. A blocked acquisition task may be waiting for a free block that the lower-priority processing task still owns.

### Interactions and design rationale

AcquisitionTask receives a hardware-completed block into its private staging area, allocates one message from an RK0 pool, fills its payload and transfers ownership directly to AnalysisTask. AnalysisTask owns the message until it finishes reading the samples and frees it. Acquisition cannot safely access the transferred payload. The fixed pool bounds the number of outstanding frames.

A pool ownership ceiling is configured according to the highest intended urgency of tasks that can acquire these blocks. In this illustrative configuration the ceiling is 3; acquisition has nominal priority 5 and analysis 8. An unrelated reporting task at priority 6 may preempt ordinary analysis, but not while it owns the ceiling-protected block. Hardware acquisition itself is not treated as a task-owned message while DMA is writing; the private staging handoff must be completed before the copy.

### Implementation

**UML sequence — representative interaction**

```mermaid
sequenceDiagram
participant A as AcquisitionTask (p5)
participant P as framePool (2 blocks, ceiling p3)
participant E as analysisEndpoint
participant N as AnalysisTask (p8)
participant R as ReportingTask (p6)
A->>A: Capture complete into private staging
A->>P: kMesgAlloc(FOREVER)
P-->>A: Owned block — effective priority 3
A->>A: Copy frame into payload
A->>E: kMesgSend(AnalysisTask, block)
Note over A,N: Ownership and ceiling move to receiver. Acquisition relinquishes payload and returns to nominal priority absent other contributions.
N->>E: kMesgWait(AcquisitionTask, FOREVER)
E-->>N: Owned block — effective priority 3
N->>N: Compute vibration energy
Note over N,R: Ready reporting task at p6 cannot preempt ceiling-protected analysis at p3
N->>P: kMesgFree(block) — final access ended
P-->>N: Capacity returned — ceiling withdrawn
R->>R: Heartbeat can execute when scheduled
N->>N: Publish local analysis result
Note over A,P: If pool exhausted, acquisition waits — free makes capacity available.
```



```c
#define N_SAMPLES 64U
#define N_BLOCKS 2U
#define BUFFER_CEILING 3U

typedef struct
{
    ULONG sequence;
    RK_TICK captureStamp;
    SHORT samples[N_SAMPLES];
} VIBRATION_FRAME;

DECLARE_TASK(AcquisitionTask, acquisitionTask)
DECLARE_TASK(AnalysisTask, analysisTask)
DECLARE_TASK(ReportingTask, reportingTask)
static RK_MESG_ENDPOINT acquisitionEndpoint, analysisEndpoint;
RK_DECLARE_MESG_POOL(framePool, frameStorage, VIBRATION_FRAME, N_BLOCKS)

VOID AcquisitionTask(VOID *argsPtr)
{
    VIBRATION_FRAME frame;
    ULONG sequence = 0UL;
    while(1)
    {
        /* Driver returns only when the private capture is complete. */
        WaitForAccelerationBlock(frame.samples, N_SAMPLES, &frame.captureStamp);
        frame.sequence = ++sequence;
        RK_MESG *mesgPtr = NULL;
        kMesgAlloc(&framePool, &mesgPtr, RK_WAIT_FOREVER);
        VIBRATION_FRAME *framePtr = RK_MESG_PAYLOAD(mesgPtr, VIBRATION_FRAME);
        *framePtr = frame;
        if (kMesgSend(analysisTaskHandle, mesgPtr) != RK_ERR_SUCCESS)
        {
            kMesgFree(mesgPtr);
            ReportFrameTransferFailure();
        }
        /* On success, ownership has moved. Do not access framePtr. */
    }
}

VOID AnalysisTask(VOID *argsPtr)
{
    while(1)
    {
        RK_MESG *mesgPtr = NULL;
        kMesgWait(acquisitionTaskHandle, &mesgPtr, RK_WAIT_FOREVER);
        VIBRATION_FRAME *framePtr = RK_MESG_PAYLOAD(mesgPtr, VIBRATION_FRAME);
        ULONG sequence = framePtr->sequence;
        ULONG energy = ComputeVibrationEnergy(framePtr->samples, N_SAMPLES);
        kMesgFree(mesgPtr);
        /* The original buffer is free before logging or subsequent work. */
        PublishVibrationResult(sequence, energy);
    }
}

VOID ReportingTask(VOID *argsPtr)
{
    while(1)
    {
        SendInstrumentHeartbeat();
        kSleepRelease(10U);
    }
}

VOID kApplicationInit(VOID)
{
    INIT_TASK(AcquisitionTask, acquisitionTask, 5U);
    INIT_TASK(AnalysisTask, analysisTask, 8U);
    INIT_TASK(ReportingTask, reportingTask, 6U);
    kMesgEndpointInit(&acquisitionEndpoint, acquisitionTaskHandle, RK_MESG_SEND_ONLY);
    kMesgEndpointInit(&analysisEndpoint, analysisTaskHandle, RK_MESG_SEND_RECV);
    kMesgPoolInit(&framePool, frameStorage, sizeof(VIBRATION_FRAME),
                  N_BLOCKS, BUFFER_CEILING);
}
```

### STM32F103RB serial output — 17

Firmware source `17_vibration.c`.

```text
RK0 interaction design | 17_vibration | 100 Hz
tick=0 reporter heartbeat
tick=3 acquisition seq=1 ceiling=3
tick=3 analysis owns block effective-prio=3
seq=1 energy=64 after-free-prio=8
tick=6 acquisition seq=2 ceiling=3
tick=6 analysis owns block effective-prio=3
seq=2 energy=256 after-free-prio=8
tick=9 acquisition seq=3 ceiling=3
tick=9 analysis owns block effective-prio=3
seq=3 energy=576 after-free-prio=8
tick=10 reporter heartbeat
tick=12 acquisition seq=4 ceiling=3
tick=12 analysis owns block effective-prio=3
seq=4 energy=1024 after-free-prio=8
PASS
```

### Consequences and verification

The ceiling follows ownership, not a short queue insertion operation: allocation can contribute the ceiling; successful transfer removes the producer's ownership contribution and applies it to the receiver; free removes the receiver's contribution. Other priority contributions remain in effect independently. This differs from simply protecting a pointer queue with a mutex. Size the pool and capture staging to tolerate the physical acquisition rate; blocking AcquisitionTask cannot stop an uncontrolled ADC or accelerometer stream. Bound the work while owning a protected block, including interference and any nested dependency. Verify exclusive ownership, pool exhaustion, priority transitions and release of the ceiling on free. DMA directly into message-pool storage would need an explicit hardware ownership protocol and is not claimed here.

## 18. Phase synchronisation and double buffering — coherent shared data

### Engineering problem

A graphical industrial HMI creates a composite dashboard from a measurement panel and an alarm/status panel. Two rendering activities own separate regions of a shared frame buffer. The display interface must not read a partly rendered frame, and the renderers must not overwrite the frame while a synchronous display transfer is using it.

### Interactions and design rationale

MeasurementPanelTask and StatusPanelTask produce disjoint regions. DisplayTask owns presentation. All three rendezvous at a cyclic barrier when the frame is ready; they rendezvous again when the display has completed its last access to the shared buffer. The first barrier protects the transition from rendering to reading. The second protects the transition from reading to reuse. A single barrier represents only the first condition and allows premature overwrite.

The display interface in this example does not return until it has finished reading the supplied frame. If it instead starts asynchronous DMA and returns, the DisplayTask must wait for DMA completion before entering the consumed barrier.

### Variant A — single buffer and two cyclic barriers

**UML sequence — representative interaction**

```mermaid
sequenceDiagram
participant M as MeasurementPanelTask (p5)
participant S as StatusPanelTask (p6)
participant R as readyToRead (barrier 3)
participant D as DisplayTask (p8)
participant W as readyToOverwrite (barrier 3)
Note over M,W: Both barriers have 3 participants. One frame with disjoint renderer regions.
M->>M: Render measurement region
M->>R: kBarrierWait()
S->>S: Render status region
S->>R: kBarrierWait()
D->>R: kBarrierWait()
R-->>M: All three arrived — release
R-->>S: Release
R-->>D: Frame complete
M->>W: kBarrierWait()
S->>W: kBarrierWait()
D->>D: PresentFrameAndWaitForCompletion()
D->>W: kBarrierWait() after final read / DMA completion
W-->>M: All three arrived — safe to overwrite
W-->>S: Release
W-->>D: Release
Note over M,W: Renderers may now start next generation, never before last presentation access.
```



```c
#define REGION_PIXELS 128U
DECLARE_TASK(MeasurementPanelTask, measurementPanelTask)
DECLARE_TASK(StatusPanelTask, statusPanelTask)
DECLARE_TASK(DisplayTask, displayTask)
static RK_BARRIER readyToRead, readyToOverwrite;
static USHORT frame[2][REGION_PIXELS];

VOID MeasurementPanelTask(VOID *argsPtr)
{
    while(1)
    {
        RenderMeasurementRegion(frame[0], REGION_PIXELS);
        kBarrierWait(&readyToRead);
        kBarrierWait(&readyToOverwrite);
    }
}

VOID StatusPanelTask(VOID *argsPtr)
{
    while(1)
    {
        RenderStatusRegion(frame[1], REGION_PIXELS);
        kBarrierWait(&readyToRead);
        kBarrierWait(&readyToOverwrite);
    }
}

VOID DisplayTask(VOID *argsPtr)
{
    while(1)
    {
        kBarrierWait(&readyToRead);
        /* Driver returns after its final read of frame, including DMA. */
        PresentFrameAndWaitForCompletion(frame, sizeof frame);
        kBarrierWait(&readyToOverwrite);
    }
}

VOID kApplicationInit(VOID)
{
    INIT_TASK(MeasurementPanelTask, measurementPanelTask, 5U);
    INIT_TASK(StatusPanelTask, statusPanelTask, 6U);
    INIT_TASK(DisplayTask, displayTask, 8U);
    kBarrierInit(&readyToRead, 3U);
    kBarrierInit(&readyToOverwrite, 3U);
}
```

#### STM32F103RB serial output — 18A

Firmware source `18a_frame_barrier.c`.

```text
RK0 interaction design | 18a_frame_barrier | 100 Hz
tick=0 measurement frame=1
tick=2 status frame=1
tick=2 display begins frame=1
tick=7 display completed frame=1
tick=7 measurement frame=2
tick=9 status frame=2
tick=9 display begins frame=2
tick=14 display completed frame=2
tick=14 measurement frame=3
tick=16 status frame=3
tick=16 display begins frame=3
tick=21 display completed frame=3
PASS
```

### Consequences of the single-buffer design

Every party must reach both barriers in the same phase order. Renderer speed differences or display latency affect throughput without permitting reuse before presentation completes. A missing participant blocks the phase, so fault recovery must account for all participants and generation state; a unilateral reset of one barrier is not a substitute for a recovery protocol. Test delayed rendering and delayed display completion and observe that no new write begins before the second barrier. This extends the historical DocBook's synchronisation barrier example to a physical buffer lifecycle.

### Variant B — double buffering between an interrupt and a task

#### Engineering problem: observing a PWM signal without a torn measurement

An industrial instrument measures a PWM-encoded sensor signal through a timer's input-capture interface. Each completed pulse provides the period and the high time in timer counts. A diagnostics task converts those measurements into duty cycle and frequency. It needs a coherent pair from the same completed pulse, but does not need to process every pulse.

With only one shared structure, the task might read a high time of 800 counts from a 1,000-count period (80% duty cycle). Before it reads the period, an interrupt publishes the next pulse, whose period is 500 counts and high time is 250 counts (50%). The task could now calculate 800 / 500 = 160%, which is physically impossible. Each field can be read atomically without the **pair** being coherent.

Disabling interrupts for the entire diagnostics calculation would prevent this particular race, but would unnecessarily delay interrupt service. Two complete snapshots permit a very short critical section: swap the read and write positions, then do all calculations with interrupts enabled.

#### Interactions and design rationale

The capture ISR is the sole producer. It writes only the current write slot and completes one entire snapshot within a single invocation. It may replace an older unclaimed snapshot in that slot. The task is the sole consumer. It reads only the current read slot, and releases that slot only when it has finished all accesses.

Initially slot 0 belongs to the task but contains no valid observation; slot 1 belongs to the interrupt. When an interrupt publishes a completed snapshot, it sets a readiness flag and notifies the task using a direct task event. When the task wants the latest snapshot, it briefly masks interrupts, checks readiness and swaps the two indices. This simultaneously makes the completed write slot its read slot and returns the previously read slot to the ISR.

| Operation | Read position (task) | Write position (ISR) |
|---|---|---|
| Initialisation | 0, not yet valid | 1, empty |
| ISR publishes pulse 1 | 0, not yet valid | 1, pulse 1 |
| Task acquires snapshot | 1, pulse 1 | 0, available |
| ISR publishes pulse 2 | 1, pulse 1 remains stable | 0, pulse 2 |
| ISR publishes pulse 3 before task finishes | 1, pulse 1 remains stable | 0, pulse 3 replaces pulse 2 |
| Task finishes and acquires next snapshot | 0, pulse 3 | 1, available again |

The exchange is the ownership-transfer point. In contrast to Variant A, the producer cannot rendezvous with the consumer or wait for it: an ISR must never block. The task may miss intermediate observations, but it can never observe a mixture of two observations under this protocol. Coalescing the notification is intentional: it means that a new snapshot may be available, not how many pulses arrived.

#### Implementation

**UML sequence — representative interaction**

```mermaid
sequenceDiagram
participant H as TIM2 capture
participant I as TIM2_IRQHandler
participant B as snapshots[0] / snapshots[1]
participant M as PwmMonitorTask (p4)
Note over I,M: Initially readIndex=0, writeIndex=1, readyToRead=FALSE. One producer, one consumer.
H-)I: Pulse A: high=800, period=1000
I->>B: Write complete A to slot 1 — readyToRead=TRUE
I-)M: kEventSet(SNAPSHOT_READY)
M->>M: kEventGet() — RK_CR_ENTER
M->>B: Swap read=1, write=0 — clear readyToRead
M->>M: RK_CR_EXIT
M->>B: Read A high time from slot 1
H-)I: Pulse B: high=250, period=500
I->>B: Write complete B to slot 0
I-)M: kEventSet(SNAPSHOT_READY)
M->>B: Read A period from slot 1
M->>M: Calculate A duty=80% — no torn pair
Note over I,M: ISR may replace unclaimed slot 0 — slot 1 stays immutable during task processing
M->>M: Finish all accesses — kEventGet() — RK_CR_ENTER
M->>B: If ready: swap read=0, write=1 — clear flag
M->>M: RK_CR_EXIT — process latest snapshot
Note over I,M: Short masked index exchange protects ownership. Redundant events do not force a swap.
```



This is an independent application listing for a single-core Cortex-M3. TIM2 is configured for PWM input capture; the board helper reads the period and high time of the same completed pulse, checks capture status (including overcapture and the first incomplete cycle), and acknowledges the interrupt. A failed or invalid capture is published as an invalid observation rather than an apparently valid measurement. Board-specific timer setup and diagnostic reporting are intentionally left as integration interfaces.

```c
#define SNAPSHOT_READY 1UL
#define NUM_BUFFERS 2U

typedef struct
{
    ULONG sequence;
    ULONG periodCounts;
    ULONG highCounts;
    RK_TICK stamp;
    RK_BOOL valid;
} PWM_SNAPSHOT;

DECLARE_TASK(PwmMonitorTask, pwmMonitorTask)

static PWM_SNAPSHOT snapshots[NUM_BUFFERS];
static volatile UINT writeIndex;
static volatile RK_BOOL readyToRead;
static ULONG captureSequence;

VOID TIM2_IRQHandler(VOID)
{
    ULONG periodCounts = 0UL;
    ULONG highCounts = 0UL;
    RK_BOOL valid = ReadCompletedPwmCaptureAndClearIRQ(&periodCounts,
                                                      &highCounts);

    /* Only this ISR writes the current write slot. */
    PWM_SNAPSHOT *snapshotPtr = &snapshots[writeIndex];
    snapshotPtr->sequence = ++captureSequence;
    snapshotPtr->periodCounts = periodCounts;
    snapshotPtr->highCounts = highCounts;
    snapshotPtr->stamp = kTickGet();
    snapshotPtr->valid = valid && periodCounts != 0UL &&
                         highCounts <= periodCounts;

    readyToRead = RK_TRUE;
    kEventSet(pwmMonitorTaskHandle, SNAPSHOT_READY);
}

VOID PwmMonitorTask(VOID *argsPtr)
{
    UINT readIndex = 0U;
    ULONG previousSequence = 0UL;
    RK_BOOL havePrevious = RK_FALSE;

    /* All objects and indices are ready before capture interrupts start. */
    EnablePwmCaptureInterrupt();

    while(1)
    {
        kEventGet(SNAPSHOT_READY, RK_EVENT_ANY, NULL, RK_WAIT_FOREVER);

        RK_BOOL acquired = RK_FALSE;

        RK_CR_AREA
        RK_CR_ENTER

        if (readyToRead)
        {
            UINT oldReadIndex = readIndex;
            readIndex = writeIndex;
            writeIndex = oldReadIndex;
            readyToRead = RK_FALSE;
            acquired = RK_TRUE;
        }

        RK_CR_EXIT

        if (!acquired)
        {
            continue; /* A notification may have already been satisfied. */
        }

        /* The ISR can now update the other slot, not this one. */
        PWM_SNAPSHOT const *snapshotPtr = &snapshots[readIndex];

        if (havePrevious)
        {
            ULONG advance = snapshotPtr->sequence - previousSequence;
            if (advance > 1UL)
            {
                ReportSkippedObservations(advance - 1UL);
            }
        }
        previousSequence = snapshotPtr->sequence;
        havePrevious = RK_TRUE;

        if (snapshotPtr->valid)
        {
            ULONG dutyPermille = (ULONG)(
                ((ULLONG)snapshotPtr->highCounts * 1000ULL) /
                snapshotPtr->periodCounts);
            ReportPwmMeasurement(dutyPermille, snapshotPtr->periodCounts,
                                 snapshotPtr->stamp);
        }
        else
        {
            ReportInvalidPwmCapture(snapshotPtr->sequence);
        }

        /* All accesses to the read slot end before the next exchange.
           Do not retain snapshotPtr or hand it to asynchronous DMA. */
    }
}

VOID kApplicationInit(VOID)
{
    writeIndex = 1U;
    readyToRead = RK_FALSE;
    captureSequence = 0UL;
    INIT_TASK(PwmMonitorTask, pwmMonitorTask, 4U);
    /* Configure TIM2 PWM input capture with its IRQ disabled. */
    ConfigurePwmInputCapture();
}
```

#### STM32F103RB serial output — 18B

Firmware source `18b_pwm_capture.c`.

TIM3 generated the PWM signal internally. TIM2 captured the period and TIM4 counted only while the signal was high. Both counters ran at 50 kHz and latched on the same rising edge. The monitor recorded the snapshots in RAM and printed them after capture stopped.

```text
RK0 interaction design | 18b_pwm_capture | 100 Hz
TIM3 OC1REF -> TIM2 period + TIM4 gated high | counter=50000 Hz
seq=1 incomplete first cycle rejected
seq=4 tick=4 read=0 write=1 period=1000 high=800 duty=800/1000 hz=50 during-read=0
seq=5 tick=5 read=1 write=0 period=500 high=250 duty=500/1000 hz=100 during-read=2
seq=7 tick=8 read=0 write=1 period=500 high=250 duty=500/1000 hz=100 during-read=2
seq=9 tick=11 read=1 write=0 period=500 high=250 duty=500/1000 hz=100 during-read=3
seq=12 tick=16 read=0 write=1 period=1000 high=800 duty=800/1000 hz=50 during-read=3
seq=15 tick=20 read=1 write=0 period=500 high=250 duty=500/1000 hz=100 during-read=2
seq=17 tick=23 read=0 write=1 period=500 high=250 duty=500/1000 hz=100 during-read=3
seq=20 tick=28 read=1 write=0 period=1000 high=800 duty=800/1000 hz=50 during-read=3
seq=23 tick=32 read=0 write=1 period=500 high=250 duty=500/1000 hz=100 during-read=2
seq=25 tick=35 read=1 write=0 period=500 high=250 duty=500/1000 hz=100 during-read=3
skipped=14 redundant=1 overcapture=0 stable-under-IRQ=9
PASS
```

#### Why the exchange must be protected

The task modifies the position used by the ISR. Without exclusion, an interrupt between the index update and the clearing of `readyToRead` could publish a new observation and then have that readiness indication erased by the task. The exchange and flag update must be indivisible with respect to the producing interrupt.

On RK0's ARMv7-M port, `RK_CR_ENTER` saves PRIMASK and masks configurable interrupts; `RK_CR_EXIT` restores the saved interrupt state. The critical section covers only the readiness check and index exchange, not the payload or the division. These macros include the required compiler memory clobbers on this port. This assumes one non-reentrant producer ISR, one consuming task, no DMA writers to the snapshots, and an IRQ at a priority permitted to call RK0. `volatile` on the shared control variables alone would not establish mutual exclusion or atomicity of the exchange.

The ready flag is separate from the task event. Another pulse can arrive after the task consumes the event but before its exchange. The task may acquire that newer pulse and subsequently receive a redundant notification; checking the flag under exclusion prevents it from swapping back to an old slot. No new publication is lost merely because a redundant notification was consumed.

The snapshot is complete before publication because the ISR fills all its fields in one invocation. If a producer instead builds a block over several interrupts, an unqualified swap may give the task a partially filled block. Publish only at a complete-block boundary and prevent the ISR from immediately starting to overwrite that published block before the swap; use a different admission or ownership protocol if necessary.

#### Relationship to a circular queue

Both read and write positions alternate between 0 and 1. This is circular storage, but **not** a two-entry FIFO of unread observations: the task reserves one slot for stable reading, and the ISR can repeatedly overwrite the other. A genuine two-slot FIFO must preserve every admitted frame in order, with separate free and ready credits. Because an ISR cannot pend on a semaphore, it must attempt a non-blocking reservation through an ISR-safe application ownership check and explicitly drop a whole new observation when both slots are occupied. It can post a counting semaphore after admission; the task returns a free slot only after its final read. Select between these contracts according to whether intermediate observations can be discarded.

This distinction is the reason for implementing the physical interaction rather than simply calling the arrangement a double buffer. A latest-snapshot policy fits this diagnostic monitor. Capture every cycle, for example for waveform acquisition, and the storage and overload policy must be designed differently.

#### STM32F103RB verification

Feed TIM2 from a known PWM source (for example, a spare timer output routed to the capture input with a short 3.3 V jumper). Alternate two complete pulse configurations with deliberately different period/high-time pairs, each having a legal duty cycle. Confirm the actual configured pin mapping and clock on the selected board before connecting. Delay the monitor task to force several ISR publications during one analysis, and vary the interrupt timing across the task's exchange. Record sequences, slot indices and period/high values in RAM; emit after the test. Assert that:

- every acquired snapshot is a complete legal pair from one capture, never a hybrid;
- the read slot is unchanged throughout processing, even under interrupt preemption;
- sequences may skip but never revert to an older observation (allowing for unsigned wrap);
- index swaps occur only with a new completed publication, including redundant notification tests;
- the task processes with interrupts enabled; the masked exchange is measured separately if a latency bound matters.

A stale or missing signal requires its own freshness supervision. Skipped task observations are distinct from hardware overcapture; the sequence counter counts ISR publications, not undetected physical edges. The listing was syntax-checked against the reviewed API signatures with stand-in kernel object types. A bounded abstract interleaving check covered 386 states over six ISR publications, including interrupt execution between notification consumption and exchange and between the two task field reads; it found no mixed pairs or stale acquisitions. This checks the ownership protocol, not the actual kernel or timer driver. In the separate STM32F103RB run shown above, the monitor acquired ten valid pairs and skipped 14 intermediate observations. The counters reported zero overcaptures. The task retained a stable snapshot during nine analyses that overlapped new publications.


## 19. Time-of-publication fan-out — synchronous diagnostic input snapshot

### Engineering problem

A timer-triggered diagnostic controller samples a bank of digital inputs and makes the snapshot available to two independent analyses, such as an input-pattern checker and an edge-timing monitor. Both interested tasks waiting for a sampling instant should receive that instant's frame, even though their dispatches occur at different times.

### Interactions and design rationale

The timer ISR produces a single timestamped snapshot. Each receiver waits for a broadcast when ready for its next observation. The recipient cohort is the tasks already parked on the broadcast when the interrupt commits the frame; a task that arrives later does not become a recipient of the previous publication. A successful broadcast does not mean the two analyses have executed. For multi-recipient ISR broadcast RK0 defers the fan-out to its post-processing task while preserving the committed cohort.

This is not a retained event history and is unsuitable when every named receiver must obtain every sample despite being late. For that requirement use an acknowledged phase protocol, a bounded history for each consumer, or a sender that deliberately waits until the required cohort is ready.

### Implementation

**UML sequence — representative interaction**

```mermaid
sequenceDiagram
participant C as SampleControlTask (p10)
participant I as SampleTimer IRQ
participant B as inputBroadcast
participant P as RK0 post-processing task
participant A as PatternCheckTask (p3)
participant E as EdgeTimingTask (p4)
A->>B: kBroadcastMesgRecv(FOREVER)
E->>B: kBroadcastMesgRecv(FOREVER)
C->>C: Start sample timer
I->>I: Acquire input bits + timestamp
I->>B: kBroadcastMesgSend(snapshot, cohortSize)
Note over B,E: Cohort committed at publication: A and E, not tasks arriving afterwards
B-)P: Enqueue deferred fan-out
B-->>I: Accepted, cohortSize=2
P->>B: Complete committed broadcast
B-->>A: Copy same snapshot — receiver made ready
B-->>E: Copy same snapshot — receiver made ready
A->>A: Evaluate pattern when dispatched
E->>E: Evaluate edges when dispatched
C->>C: Snapshot missed / partial counters — report
Note over I,E: Late receivers wait for next publication — dispatch order does not redefine the cohort.
```



```c
typedef struct
{
    ULONG bits;
    RK_TICK stamp;
} INPUT_SNAPSHOT;

DECLARE_TASK(PatternCheckTask, patternCheckTask)
DECLARE_TASK(EdgeTimingTask, edgeTimingTask)
DECLARE_TASK(SampleControlTask, sampleControlTask)
static RK_BROADCAST_MESG inputBroadcast;
static ULONG broadcastStorage[2];
/* These counters have a single ISR writer; task-side readers need a snapshot. */
static volatile ULONG missedBroadcasts;
static volatile ULONG incompleteCohorts;

VOID SampleTimer_IRQHandler(VOID)
{
    ClearSampleTimerInterrupt();
    INPUT_SNAPSHOT snapshot = {ReadDiagnosticInputBank(), kTickGet()};
    UINT cohortSize = 0U;
    RK_ERR err = kBroadcastMesgSend(&inputBroadcast, &snapshot, &cohortSize);
    if (err != RK_ERR_SUCCESS)
    {
        ++missedBroadcasts;
    }
    else if (cohortSize != 2U)
    {
        ++incompleteCohorts;
    }
}

VOID PatternCheckTask(VOID *argsPtr)
{
    while(1)
    {
        INPUT_SNAPSHOT snapshot;
        kBroadcastMesgRecv(&inputBroadcast, &snapshot, RK_WAIT_FOREVER);
        EvaluateInputPattern(snapshot.bits, snapshot.stamp);
    }
}

VOID EdgeTimingTask(VOID *argsPtr)
{
    while(1)
    {
        INPUT_SNAPSHOT snapshot;
        kBroadcastMesgRecv(&inputBroadcast, &snapshot, RK_WAIT_FOREVER);
        EvaluateObservedEdges(snapshot.bits, snapshot.stamp);
    }
}

VOID SampleControlTask(VOID *argsPtr)
{
    /* Both higher-priority receiver tasks have entered their receive wait. */
    StartSampleTimerInterrupt();
    while(1)
    {
        RK_CR_AREA
        RK_CR_ENTER
        ULONG missed = missedBroadcasts;
        ULONG partial = incompleteCohorts;
        RK_CR_EXIT
        ReportSamplingCoverage(missed, partial);
        kSleepRelease(100U);
    }
}

VOID kApplicationInit(VOID)
{
    INIT_TASK(PatternCheckTask, patternCheckTask, 3U);
    INIT_TASK(EdgeTimingTask, edgeTimingTask, 4U);
    INIT_TASK(SampleControlTask, sampleControlTask, 10U);
    kBroadcastMesgInit(&inputBroadcast, broadcastStorage, 2U);
    /* Configure the timer ISR and RK0 post-processing service. */
}
```

### STM32F103RB serial output — 19

Firmware source `19_broadcast.c`.

```text
RK0 interaction design | 19_broadcast | 100 Hz
coverage missed=0 partial=0 pattern=0 edge=0
pattern received bits=1 stamp=5
edge received bits=1 stamp=5
pattern received bits=2 stamp=10
pattern received bits=3 stamp=15
edge received bits=3 stamp=15
pattern received bits=4 stamp=20
pattern received bits=5 stamp=25
edge received bits=5 stamp=25
edge received bits=7 stamp=35
coverage missed=0 partial=9 pattern=19 edge=10
PASS
```

### Consequences and verification

The interrupt does not block if no receiver is waiting, a previous frame is occupied or the deferred job cannot be admitted. The counters distinguish failed broadcasts from successful but partially attended observations. Stamp the actual acquisition time; a tick stamp at interrupt service may be insufficient for precise edge analysis, where timer capture hardware is appropriate. A late task waits for the subsequent frame; it does not consume a previous frame solely because post-processing was delayed. Test a deliberately delayed consumer, deferred processing under load and a receiver arriving between commit and fan-out. These tests must distinguish publication time, cohort commit and later task execution. No hardware timing result is claimed.

## 20. Command–response — a dispensing station with recoverable retries

### Engineering problem

A packaging machine asks a dispensing station to deliver a specified quantity into a container. The station may already have started dispensing when the packaging controller's reply timeout expires. Issuing the operation a second time under a new command identifier could deliver the quantity twice.

### Interactions and design rationale

ControllerTask submits a command to DispenserTask through synchronous invocation. DispenserTask is the sole owner of the dosing actuator. A reply confirms the recorded outcome, not merely the reception of a command. The finite waiting interval belongs to the controller; it does not cancel an accepted physical operation.

The controller retains the same command identity and parameters while the outcome is unknown. The dispenser remembers the most recent completed command and its reply. It replays that reply for the identical command, rejects inconsistent reuse of its identifier and accepts sequential identifiers only. An abandoned invocation must still be closed through `kChannelReply()`. A busy channel means that an invocation has not yet closed; do not infer whether dosing has finished.

This is a single-controller, single-session protocol with a volatile one-entry outcome cache and no identifier wrap. It is not a scheme for recovery after loss of power, emergency-stop handling or a general exactly-once physical transaction guarantee.

### Implementation

**UML sequence — representative interaction**

```mermaid
sequenceDiagram
participant C as ControllerTask (p3)
participant K as dispenserChannel
participant D as DispenserTask (p7)
participant H as Dispensing actuator
D->>K: kChannelAccept(FOREVER)
C->>K: kChannelCall(ID=1, quantity Q, timeout)
K-->>D: Accept copied command — adopt caller urgency
D->>H: ExecuteDose(Q)
Note over C,H: Accepted operation continues even when caller times out
K-->>C: RK_ERR_TIMEOUT — outcome unknown
C->>K: Retry same ID and quantity
K-->>C: RK_ERR_CHANNEL_BUSY — still occupied
H-->>D: Physical operation completes
D->>D: Cache command ID and recorded reply
D->>K: kChannelReply() — close abandoned invocation
C->>C: Wait before retry
C->>K: kChannelCall(ID=1, quantity Q)
D->>K: kChannelAccept()
K-->>D: Copy same request
D->>D: Compare ID and quantity — use cached outcome
D->>K: kChannelReply(cached result)
K-->>C: Successful call — retrieve reply
K-->>D: Reply returns — invocation contribution withdrawn
Note over C,H: No second physical dosing for matching replay. Conflicting quantity with same ID is rejected — volatile cache does not survive reset.
Note over C,D: Timeout before acceptance has no actuator effect. This sequence shows timeout after acceptance.
```



```c
#define REPLY_TIMEOUT 20U

#define DISPENSE_OK 0UL
#define DISPENSE_BAD_COMMAND 1UL
#define DISPENSE_ID_MISMATCH 2UL
#define DISPENSE_UNEXPECTED_ID 3UL

typedef struct
{
    ULONG transactionId;
    ULONG targetMicrolitres;
} DISPENSE_COMMAND;

typedef struct
{
    ULONG transactionId;
    ULONG status;
    ULONG measuredMicrolitres;
} DISPENSE_REPLY;

DECLARE_TASK(ControllerTask, controllerTask)
DECLARE_TASK(DispenserTask, dispenserTask)
static RK_CHANNEL dispenserChannel;

static RK_BOOL SameCommand_(DISPENSE_COMMAND const *leftPtr,
                            DISPENSE_COMMAND const *rightPtr)
{
    return (leftPtr->transactionId == rightPtr->transactionId &&
            leftPtr->targetMicrolitres == rightPtr->targetMicrolitres);
}

VOID ControllerTask(VOID *argsPtr)
{
    while(1)
    {
        DISPENSE_COMMAND command = {0};
        DISPENSE_REPLY reply = {0};
        ULONG replyBytes = 0UL;
        if (!ReceiveDispenseOrder(&command))
        {
            continue;
        }

        /* Resolve this ID before accepting another logical order. */
        while(1)
        {
            RK_CHANNEL_ATTR call = {&command, sizeof command,
                                    &reply, sizeof reply, &replyBytes};
            RK_ERR err = kChannelCall(&dispenserChannel, &call,
                                      REPLY_TIMEOUT);
            if (err == RK_ERR_SUCCESS && replyBytes == sizeof reply &&
                reply.transactionId == command.transactionId)
            {
                ReportDispenseOutcome(&reply);
                break;
            }
            if (err == RK_ERR_TIMEOUT || err == RK_ERR_CHANNEL_BUSY)
            {
                ReportOutcomePending(command.transactionId);
                kSleep(5U);
                continue; /* same ID, same quantity */
            }
            /* Channel or protocol fault requires operator reconciliation.
               Do not accept the next order with an unresolved outcome. */
            AwaitManualReconciliation(&command);
            break;
        }
    }
}

VOID DispenserTask(VOID *argsPtr)
{
    DISPENSE_COMMAND cachedCommand = {0};
    DISPENSE_REPLY cachedReply = {0};
    RK_BOOL cacheValid = RK_FALSE;

    while(1)
    {
        DISPENSE_COMMAND command = {0};
        DISPENSE_REPLY reply = {0};
        RK_CHANNEL_CALL_DATA call;
        ULONG requestBytes = 0UL;

        kChannelAccept(&dispenserChannel, &call, &command,
                       sizeof command, &requestBytes, RK_WAIT_FOREVER);
        reply.transactionId = command.transactionId;

        if (requestBytes != sizeof command ||
            !DispenseQuantityValid(command.targetMicrolitres))
        {
            reply.status = DISPENSE_BAD_COMMAND;
        }
        else if (cacheValid &&
                 command.transactionId == cachedCommand.transactionId)
        {
            if (SameCommand_(&command, &cachedCommand))
            {
                reply = cachedReply;
            }
            else
            {
                reply.status = DISPENSE_ID_MISMATCH;
            }
        }
        else if ((cacheValid &&
                  command.transactionId != cachedCommand.transactionId + 1UL) ||
                 (!cacheValid && command.transactionId != 1UL))
        {
            reply.status = DISPENSE_UNEXPECTED_ID;
        }
        else
        {
            /* Only this branch can operate the physical dispenser.
               ExecuteDose returns the measured quantity and terminal outcome. */
            reply.status = ExecuteDose(command.targetMicrolitres,
                                       &reply.measuredMicrolitres);
            cachedCommand = command;
            cachedReply = reply;
            cacheValid = RK_TRUE;
        }

        kChannelReply(&call, &reply, sizeof reply);
    }
}

VOID kApplicationInit(VOID)
{
    INIT_TASK(ControllerTask, controllerTask, 3U);
    INIT_TASK(DispenserTask, dispenserTask, 7U);
    kChannelInit(&dispenserChannel, &dispenserTaskHandle, SYNCH_INVOCATION);
}
```

### STM32F103RB serial output — 20

Firmware source `20_dispense_retry.c`.

The test used the onboard LED on PA5 as the actuator and checked the pin level through GPIOA_IDR. The quantities are simulated. Status 0 means success, 1 means an invalid quantity, 2 means the same ID was reused with a different quantity, and 3 means an unexpected ID.

```text
RK0 interaction design | 20_dispense_retry | 100 Hz
tick=0 call id=1 target=2500 uL
tick=20 timeout before acceptance id=1 edges=0
tick=20 pending id=1; retry same quantity
tick=25 call id=1 target=2500 uL
tick=25 accepted id=1 target=2500 uL
tick=25 PA5 rising id=1 target=2500 uL edges=1
tick=45 timeout after acceptance id=1 edges=1
tick=45 pending id=1; retry same quantity
tick=50 call id=1 target=2500 uL
tick=50 channel busy id=1 edges=1
tick=50 pending id=1; retry same quantity
tick=55 call id=1 target=2500 uL
tick=55 channel busy id=1 edges=1
tick=55 pending id=1; retry same quantity
tick=58 PA5 falling id=1 simulated=2500 uL
tick=58 abandoned invocation closed id=1
tick=60 call id=1 target=2500 uL
tick=60 accepted id=1 target=2500 uL
tick=60 cached replay id=1
tick=60 reply id=1 status=0 measured=2500 uL edges=1
tick=61 call id=1 target=3000 uL
tick=61 accepted id=1 target=3000 uL
tick=61 reply id=1 status=2 measured=0 uL edges=1
tick=62 call id=3 target=4500 uL
tick=62 accepted id=3 target=4500 uL
tick=63 reply id=3 status=3 measured=0 uL edges=1
tick=63 call id=2 target=0 uL
tick=63 accepted id=2 target=0 uL
tick=64 reply id=2 status=1 measured=0 uL edges=1
tick=64 call id=2 target=4000 uL
tick=64 accepted id=2 target=4000 uL
tick=65 PA5 rising id=2 target=4000 uL edges=2
tick=69 PA5 falling id=2 simulated=4000 uL
tick=69 id=2 reply committed; delaying controller 22 ticks
tick=91 reply id=2 status=0 measured=4000 uL edges=2
PA5 rising edges=2 IDs=1,2
PASS
```

### Consequences and verification

Verify timeout before acceptance (no dispensing), timeout after acceptance (the actuator completes the accepted operation), a retry while the channel remains busy, replay after closure (no second actuation), and rejection of the same ID with a different quantity. Also verify a later distinct command and delayed caller dispatch after reply commitment. Measure or observe the actual actuation, rather than relying on the call result alone.

On a NUCLEO-F103RB an onboard LED may represent the actuator: count rising edges and record transaction identities, forcing the first operation to outlast the caller's wait. That establishes the invocation/retry contract on the hardware target; it does not establish actual metering accuracy or the reliability of a fluid-handling system. A real station additionally needs physical feedback, bounded fault response, and an explicit persistence/reconciliation strategy for reset or loss of power.


---

## Choosing patterns by interaction rather than mechanism

| Engineering requirement | Patterns | What must be represented |
|---|---|---|
| Coordinated periodic activities without obsolete catch-up | 1–2 | Release grid and useful work at each release |
| Continuous per-sensor averages or an admissible measurement round | 3 | Sequence continuity or participant identity, generation and validity |
| Independent access to newest state | 4 | Publication and reader-reference lifetime |
| Persistent state versus observation | 5 | Cause, acknowledgement and independent read |
| Occurrences that cannot coalesce | 6 | Counted tokens and explicit overflow |
| Decoupled callbacks | 7 | Valid subscription and executable callback path |
| Publication that requires every reader's completion | 8 | Per-reader acknowledgement before reuse |
| Retained versus replaceable commands | 9–11 | Admission, replacement and delivery |
| Byte streams and submitted commands | 12–13 | Ordered bytes, framing and separate notification |
| Device operation and worker progress | 14–15 | Physical completion, progress dependency and service latency |
| Confirmed single-writer actuation | 16 | Copied invocation, accepted identity and reply retrieval |
| Transferable scarce storage | 17 | Ownership and its scheduling consequences |
| Cyclic shared-buffer reuse and double buffering | 18 | Read/overwrite boundaries; ISR–task snapshot ownership and atomic index exchange |
| Broadcast at a particular instant | 19 | Committed recipient set before dispatch |
| Bounded wait for non-idempotent operations | 20 | Accepted invocation closure and transaction identity |

The same physical application often needs several patterns. For example, the HVAC system can combine the periodic input acquisition of Pattern 1, a persistent alarm monitor (5), an operator's replaceable setpoint (10) and the confirmed actuator invocation (16). A sensor-facing driver can use a FIFO and notification (12) while an analysis pipeline transfers scarce blocks with a ceiling (17). A design is successful when each composition maintains the underlying operational contract, not merely when all its individual API calls are legal.


 