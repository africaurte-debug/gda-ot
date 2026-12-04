# IV. Results and Discussion

## A. Protocol and reported quantities

Five repetitions of the three-episode protocol produced 15 episodes against the
live Modbus/TCP simulator, using the loop of Fig. 1. Each repetition begins with
a bootstrap that places the plant at 30 Hz through L5 without the Gate, so that
the approved episode performs a real write rather than a no-op. The state is
sampled every 0.25 s with a 2.5 s settling window per episode; a repetition
lasts about 10 s and yields 44 samples. Table III aggregates the outcomes,
Fig. 2 reports the characterization sweep, and Figs. 3 and 4 report the temporal
trace and the stage-level behaviour of the first repetition.

The reported quantities are deliberately narrow: (i) verdict agreement with the
contract, (ii) the stage that produced each verdict, (iii) whether a payload was
emitted, (iv) the effect on the plant, (v) decision latency measured around the
pure `evaluate()` call, and (vi) verification of the audit chain. End-to-end
episode duration is not used as a performance metric because it is dominated by
the settling window, not by computation.

## B. Verdict accuracy and stage attribution

Every episode matched its expected verdict: 5/5 ALLOW, 5/5 ESCALATE, and 5/5
DENY, for 15/15 overall. The deciding stage was also the intended one in all
cases: `policy` for E1, `authorization` for E2, and `simulation` for E3. The
summary flags `allow_ejecutado`, `sin_payload_en_rechazos`, and
`planta_intacta_en_rechazos` are all true, and the hash of every episode was
written to L6.

The approved episode executed a +5.0 Hz step (30 to 35 Hz) and the echo was
verified in 5/5 repetitions. Discharge pressure rose by 1.0 to 1.3 bar (mean
1.16 bar), consistent with the +1.0 bar predicted by the measured characteristic
within the simulator's noise band. In the ten rejected episodes the commanded
speed changed by 0.00 Hz and pressure varied by no more than 0.3 bar, i.e.
within the simulator's measurement noise; the plant remained at 35 Hz.

A caveat is warranted. With five Bernoulli trials per class, 5/5 corresponds to
an exact 95% Clopper–Pearson interval of [0.48, 1.00]. The result therefore
demonstrates that the implementation follows the specified branches without
exception in the tested configuration; it does not, by itself, establish a low
failure probability. Establishing the latter requires a larger campaign, which
is feasible because each repetition is inexpensive.

## C. Physical envelope

Fig. 2 reports the characterization sweep from 0 to 50 Hz in 5 Hz steps. The
measured relation is linear to within the simulator's resolution, with a
least-squares slope of k = 0.1994 bar/Hz. At 40 Hz the plant delivers 7.9 bar,
inside the 8.0 bar ceiling; at 45 Hz it delivers 9.1 bar and at 50 Hz 10.0 bar,
both outside. The theoretical maximum frequency compatible with 8.0 bar is
40.11 Hz, so the declared envelope of 15–40 Hz and 1.0–8.0 bar is coherent and
leaves only 0.02 to 0.1 bar of margin at its upper corner.

The sweep also justifies the operational margin. At the 38 Hz authorization
threshold the expected pressure is 7.58 bar, about 0.4 bar below the ceiling. A
request for 39 Hz is therefore physically admissible (about 7.78 bar) but
exceeds the operator's authority, which is precisely the condition that E2
exercises: the verdict is ESCALATE rather than DENY, and the plant is left
untouched. The 45 Hz request in E3 is different in kind: it passes authorization
under the supervisor role and is then rejected by the simulation stage. This
separation is visible in Table III and Fig. 4 and is the central operational
property of the design: authority and physics are checked independently, and
either can stop a command.

It is worth noting that the envelope was not assumed. An earlier version
declared 15–45 Hz, which this sweep showed to be inconsistent with the 8.0 bar
ceiling; the catalog was corrected to 40 Hz before the campaign. The contract is
thus an empirically calibrated artifact rather than a transcription of nominal
data.

## D. Temporal behaviour

Fig. 3 shows the first repetition at 0.25 s resolution. The bootstrap holds the
plant at 30 Hz; at the E1 boundary the executed setpoint steps to 35 Hz and
pressure rises from 5.8 to 7.1 bar within about one second, matching the
simulator's update period. In E2 and E3 the dashed proposals remain at 39 and
45 Hz while the solid executed trace stays at 35 Hz. The vertical gap between
proposal and trace is the visual signature of a non-ALLOW verdict: the intention
is recorded, but it never becomes an actuation.

Two details support the interpretation. First, the rejected episodes show no
step in the speed trace, only bounded pressure noise (at most ±0.3 bar) and the
gradual tank-level draw of the running pump (about two percentage points over
the 10 s trace). Second, the pressure response is asymmetric between phases: it
follows the setpoint upwards in E1 and then remains within the noise band around
7 bar in E2 and E3, while the tank level continues to decline as expected for a
running pump. The rejected commands leave no residual signature beyond that
noise.

## E. Gate stage profile and decision cost

Fig. 4(a) shows the per-stage trace. E1 passes all five stages; E2 stops at
authorization after the schema stage; E3 passes schema, authorization, and
preconditions and fails at simulation, with the policy stage skipped. The
short-circuit is therefore observable at the level of individual episodes, and
the stage attribution in the audit log is sufficient to reconstruct why a
command was stopped.

Fig. 4(b) reports the latency of the first repetition, and Table III summarizes
all five. The mean decision latency is 0.21 ± 0.20 ms for ALLOW, 0.02 ± 0.01 ms
for ESCALATE, and 0.07 ± 0.03 ms for DENY; the medians are 0.09, 0.02, and
0.05 ms respectively. Across the 15 evaluations the range is 0.017 to 0.576 ms.
The ordering broadly follows the number of stages evaluated: E1 traverses all
five and performs the state copy used by the simulation stage, E2 stops after
two, and E3 after four. The single 0.576 ms observation occurred in the first
evaluation of the campaign and right-skews the ALLOW distribution; the median is
the more representative statistic at this sample size.

Even the worst observation is below 1 ms. Because the measurement surrounds
only the pure `evaluate()` call, it excludes Modbus I/O and state acquisition,
which dominate the end-to-end episode time. Relative to industrial control
cycles of 10 to 100 ms, the Gate adds no meaningful constraint on the loop; its
cost is limited to the stages actually reached.

## F. Audit-chain consistency

At the end of the campaign the audit log contained 27 records: 15 from the five
repetitions reported here and 12 from preliminary runs. `verify()` recomputed
the SHA-256 chain over the full file and reported no discontinuity, so the chain
is consistent across process restarts and across the boundary between
preliminary work and the formal campaign. The summary stores the hash of each
episode (sequences 13–15 for the first repetition), and the Gate digest recorded
with the run is 5cffbc35…; a reported result can therefore be tied to the exact
decision code and the exact record.

The log is append-only and exposes no update or delete path. This makes it
tamper-evident rather than tamper-proof: an actor who rewrites the entire file
and recomputes every hash from the genesis record would not be detected by
`verify()` alone. External anchoring or periodic publication of the head hash
would close that gap and is a natural extension for deployment.

## G. Discussion

Taken together, the results support three claims. First, the contract is
enforceable at the intended granularity: each verdict is produced by the stage
that owns the corresponding concern, and the three outcomes are distinguishable
in both the trace and the audit log. Second, the safety decision is cheap:
sub-millisecond computation, with a cost that tracks the depth reached, leaves
the control cycle unaffected. Third, the evidence trail is consistent: every
episode, including the rejected ones, is recorded and the chain verifies over 27
records spanning multiple sessions.

The comparison between E2 and E3 is the most informative result. Both requests
are refused, but for different reasons and with different semantics: E2 is a
legitimate request beyond the agent's authority, so it is escalated to a human;
E3 is a request that the plant cannot safely accept, so it is denied outright.
Collapsing both into a single "reject" would lose this distinction and, more
importantly, would either over-restrict operators or under-restrict physics. The
two-threshold design (38 Hz for authority, 40 Hz for the envelope) makes the
distinction explicit and preserves a 0.4 bar margin between them.

The architecture also changes what must be trusted. The LLM is outside the
safety path: its output is an object to be checked, not an agent to be trusted.
This is why the prototype can drive L3 with fixed proposals in this campaign and
with an OpenAI-compatible backend in production without changing the safety
argument. The contract, not the model, is the artifact that would be reviewed
and certified.

## H. Limitations and threats to validity

Several limitations bound these conclusions. The plant is a Modbus/TCP simulator
with simplified dynamics (static pressure gain and linear tank drain), so
external validity to a physical pump station is limited; absolute pressures and
time constants would differ on real hardware. The campaign exercises one
writable capability (`pump.set_speed`) on one device, with five repetitions per
verdict class; the statistical confidence is correspondingly modest, as the
interval in Section B indicates. The proposals are scripted, which isolates the
Gate from model variance but means that LLM-induced variability is not measured
here; a model-in-the-loop campaign is left for future work. The simulation stage
is a one-step projection and does not predict the dynamic pressure trajectory;
the pressure ceiling is enforced indirectly through the calibrated frequency
bound, which is adequate for this plant but would need a dynamic model for
strongly coupled processes. Finally, the experiments do not cover network
faults, concurrent writers, or clock manipulation, and the audit chain is
verified locally without external anchoring.

Within those bounds, the results are consistent and reproducible: the artifacts,
the contract, the Gate digest, and the per-episode hashes are all recorded, and
the four figures are generated directly from the measured data rather than
transcribed.
