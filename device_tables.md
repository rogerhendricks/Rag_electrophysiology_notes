## Table: Pacemaker functions that may be interpreted as malfunction (pseudo-malfunctions)
|                                                              | Diagnostic clue                                   |
|--------------------------------------------------------------|---------------------------------------------------|
| **Pacing when not expected**                                 |                                                                                                              |
| Rate smoothing                                               | Graded rate slowing toward lower rate limit                                                                  |
| Rate drop response                                           | Abrupt pacing 90-110 bpm after sudden slowing                                                                |
| Dynamic atrial overdrive                                     | Atrial pacing after atrial ectopy                                                                            |
| Ventricular rate regularization                              | Pacing after shorter VV intervals in atrial fibrillation or after PVC                                        |
| Ventricular-based timing                                     | Faster ventricular rate during A P V S -A P V P cycle                                                        |
| Safety pacing                                                | Ventricular pacing with shortened AV delay                                                                   |
| Separate mode switch rate or post-mode switch overdrive rate | Pacing during or after atrial tachyarrhythmia or oversensing                                                 |
| Atrial pace for AV resynchronization                         | Pacing simultaneous with PVC or delayed after atrial ectopy                                                  |
| Atrial pacing preference                                     | Atrial pacing after atrial-sensed events                                                                     |
| Automated capture determinations                             | Closely coupled stimuli for P wave or QRS, sudden increase in paced rates                                    |
| **No pacing when expected**                                      |                                                                                                              |
| Hysteresis                                                   | Pause after sensed events Graded rate acceleration toward upper rate limit                                   |
| Rate smoothing                                               | Ventricular output absent after V P A S near upper                                                           |
| PMT intervention                                             | rate limit                                                                                                   |
| Separate mode switch rate                                    | Lower pacing rate during mode switch                                                                         |
| Intrinsic AV conduction search                               | Periodic extension of AV delay                                                                               |
| Non-competitive atrial pacing                                | Delay in atrial output following atrial sense in PVARP                                                       |
| Separate sleep rate                                          | Reduced lower rate limit at rest                                                                             |
| Atrial-based timing                                          | Prolongation of VV interval during A P V S -A P V P cycle                                                    |
| Automatic sensing check                                      | Periodic delay in pacing after prolonged pacing                                                              |
| MVP/RythmIQ/SafeR algorithms                                 | AAI pacing behavior and allowed AV block (with pause) before <br> switching to DDD mode                      |
| **Apparent undersensing**                                    |                                                                                                              |
| Mode switching PMT intervention                              | Failure to track atrial activity Failure to track single P wave <br> during prolonged A S V P at upper rate limit |
| Rate-adaptive AV delay                                       | Evidence of shorter AV delays at faster rates                                                                |
| Non-tracking modes (DDI, DVI, etc.)                          | Typical non-tracking behavior                                                                                |
| Blanked flutter search                                       | Failure to track P wave when atrial tracking at rate <2× TARP                                                |
| Noise mode                                                   | Evidence of EMI                                                                                              |
| PVARP extension post PVC                                     | Failure to sense P wave after PVC                                                                            |
| MVP/RythmIQ/SafeR algorithms                                 | Single ventricular events in AA interval do not reset atrial pacing                                          |


## Table: NASPE/BPEG generic code for bradycardia, adaptive-rate, and multisite pacing

| Chamber(s) paced | Chamber(s) sensed | Response to sensing | Rate modulation      | Multisite pacing   |
|------------------|-------------------|---------------------|---------------------|--------------------|
| O = None         | O = None          | O = None            | O = None            | O = None           |
| A = Atrium       | A = Atrium        | T = Triggered       | R = Rate modulation | A = Atrium         |
| V = Ventricle    | V = Ventricle     | I = Inhibited       |                     | V = Ventricle      |
| D = Dual (A+V)   | D = Dual (A+V)    | D = Dual (T + I)    |                     | D = Dual (A+V)     |


## Table: Indications, advantages, and disadvantages of commonly used pacing modes
| Pacing mode | Indication/advantages | Disadvantages |
|-------------|-----------------------|---------------|
| Asynchronous pacing (AOO, VOO, DOO) | Pacemaker-dependent patients exposed to noise (e.g., electrocautery during surgery); avoids oversensing and asystole | Pacing regardless of intrinsic events;<br>potential risk for proarrhythmia |
| Single-chamber inhibited pacing (AAI, VVI) | AAI: sick sinus syndrome with intact AV node; preserves AV synchrony.<br>VVI: atrial fibrillation with slow VR and single-lead ICDs.<br>AAI/VVI require a single lead and increase battery longevity | AAI lacks ventricular pacing in the event of intermittent AV block VVI is associated with AV dyssynchrony (may manifest as pacemaker syndrome). VVI has a higher incidence of atrial arrhythmias |
|Single‐chamber triggered without inhibited pacing (AAT, VVT) | Historically used in pacemaker-dependent patients to assure pacing with lower probability of arrhythmia induction | Shortens battery life due to chronic pacing |
|DDD, DDDRV (CRT)|Preserves AV synchrony (less pacemaker syndrome) <br>Low incidence of atrial arrhythmias and improved hemodynamics|Requires at least a two‐chamber lead system and has a shorter battery longevity|
| DDI | Functions as two different pacemakers (AAI and VVI) <br>Used as mode switch to avoid tracking atrial tachyarrhythmias | Same as DDD <br>Possible AV dyssynchrony and pacemaker syndrome (does not track atrial‐sensed events)|
