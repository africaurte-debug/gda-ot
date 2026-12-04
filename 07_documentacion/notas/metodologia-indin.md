# III. Methodology

*Figure and table numbers are placeholders; adjust them to the final manuscript.*

## A. Design rationale and threat model

The architecture starts from a deliberately asymmetric trust model. The intent
layer (L3) is probabilistic and may be driven by a large language model (LLM);
it is therefore treated as untrusted with respect to plant safety. The safety
kernel (L4) is deterministic and has no access to the LLM, to the network, or to
any I/O. The design principle is summarized as *the LLM proposes, the Gate
disposes*: no command produced by L3 reaches the process unless L4 has approved
it, and L4 never delegates that decision back to a learned component.

This separation yields a safety argument that does not depend on the correctness
of the model. A hallucinated parameter, an unknown action, a stale setpoint, or
a prompt-injection attempt all reduce to the same object, an Action
Specification, which is validated against a declarative contract before any
write occurs. L5 contains no decision logic, and L6 records every proposal and
verdict, including rejected ones, so that the behaviour of the loop can be
reconstructed independently of the agents that produced it.

## B. Layered reference architecture (L0–L6)

The prototype is organized into seven layers, summarized in Table I. Layers L0
to L2 form the plant-facing side, L3 and L4 form the decision path, and L5 and
L6 close the loop on the actuation and evidence sides respectively.

**TABLE I — Layer responsibilities**

| Layer | Responsibility | Artifact | Trust |
|---|---|---|---|
| L0 | Process / plant | Modbus TCP simulator (port 5020) | Untrusted environment |
| L1 | Protocol binding | Declarative address/scale mappings | Deterministic |
| L2 | State acquisition | `state_reader` | Deterministic |
| L3 | Intent generation | `agent_llm` (mock or OpenAI-compatible) | Untrusted |
| L4 | Safety arbitration | `gate` (pure function) | Trusted |
| L5 | Actuation | `actuator` | Deterministic |
| L6 | Audit | Append-only hash-chained log | Trusted / tamper-evident |

**L0 — Process.** The plant is a pump station, represented in the prototype by
a Modbus TCP server that exposes a tank level, a discharge pressure, a pump
speed setpoint, and a pump status coil. The simulator reproduces the qualitative
coupling of the station: pressure follows pump speed, and the tank level
decreases while the pump runs.

**L1 — Protocol binding.** Every process variable is described declaratively by
its Modbus type, function code, address, scale, and engineering unit. Addresses
in the catalog are 1-based, whereas the Modbus library is 0-based; the
conversion is performed in a single place so that no other layer manipulates
wire addresses. Scaling is applied only at the protocol boundary (L1/L5), never
inside the Gate.

**L2 — State acquisition.** `state_reader` resolves the `state_bindings` of the
catalog and returns a typed state vector in engineering units,
`{tank_level_pct, pressure_bar, pump_speed_hz, pump_on}`. L2 only observes: it
performs no validation that could mask an abnormal plant condition. A read
error is raised explicitly rather than replaced by a default value.

**L3 — Intent.** The agent receives the current state, the list of authorized
agents, and the authorization rules, and emits an Action Specification. Two
backends are supported: a deterministic mock used in tests and an
OpenAI-compatible client for a real model. L3 has no write path to the plant and
no authority over the catalog; its output is only a proposal.

**L4 — Gate.** The deterministic safety kernel described in Section D. It is a
pure function of the proposal, the current state, the capability catalog, and a
policy context. It returns one of three verdicts, the stage that produced the
verdict, a per-stage trace, and a sanitized payload that exists only when the
verdict is ALLOW.

**L5 — Actuation.** `actuator` translates an approved Action Specification into
scaled register writes, captures the previous state, writes only the parameters
whose current value differs from the request, reads each register back, and
compares the echo with the intended raw value. A mismatch triggers a rollback
derived from the `$previous` references declared in the catalog.

**L6 — Audit.** Every episode is appended to a JSONL file opened with `O_APPEND`
and flushed with `fsync`. Each record stores the proposal, the verdict, the
per-stage reasons, the execution result, and the hash of the previous record, so
that the file forms a SHA-256 hash chain. There is no update or delete API; the
`verify()` procedure recomputes the chain and detects retroactive edits.

The resulting loop is L2 → L3 → L4 → L5 → L2, with L6 recording both the verdict
and the execution result (Fig. 1). The feedback edge is essential: after an
approved write, L2 re-reads the plant, so the next proposal is conditioned on the
measured effect rather than on the expected one.

## C. Action contract

The contract is a declarative capability catalog (`capabilities.json`,
`schema_version 2.0`) that constitutes the single source of truth for the loop.
Three consumers read the same file: L2 resolves `state_bindings`; L4 resolves
`capabilities`; L5 resolves `protocol_binding`, `param_bindings`, and
`rollback`. This avoids the classic failure mode in which the safety policy and
the field mapping drift into two independent descriptions of the same device.

An Action Specification has five fields: `action`, `params`, `agent_id`,
`intent_id`, and an optional `rationale`. The rationale is free text and is
recorded for traceability only; it is never parsed and never influences the
verdict. For the pump, the catalog entry is condensed as follows.

```json
"pump.set_speed": {
  "gate_scope": "write", "writable": true, "reversible": true,
  "protocol_binding": {"type": "holding_register", "function_code": 6,
                       "address": 40120, "scale": 0.1, "unit": "Hz"},
  "params_schema": {"setpoint_hz": {"type": "number", "unit": "Hz",
                                     "min": 0, "max": 50}},
  "authorized_agents": ["agent-operator-1", "agent-supervisor"],
  "authorization_rules": [{"param": "setpoint_hz", "op": ">", "limit": 38,
                            "required_role": "supervisor"}],
  "preconditions": ["tank_level_pct > 10.0", "pump_on == true"],
  "effect_mapping": {"pump_speed_hz": "setpoint_hz"},
  "safe_ranges": {"pump_speed_hz": [15, 40], "pressure_bar": [1.0, 8.0]},
  "policy": {"max_delta": {"setpoint_hz": 10},
             "state_key_map": {"setpoint_hz": "pump_speed_hz"},
             "cooldown_s": 5},
  "rollback": {"action": "pump.set_speed",
               "params": {"setpoint_hz": "$previous.pump_speed_hz"}}
}
```

The contract plays four distinct roles. First, it defines the *interface*:
`params_schema` fixes names, types, units, and admissible ranges, so an unknown
parameter or an out-of-schema type is rejected before any domain check. Second,
it defines *authority*: `authorized_agents` lists the identities allowed to
invoke the capability, and `authorization_rules` encode threshold-based
escalation, e.g. any setpoint above 38 Hz requires the `supervisor` role. Third,
it defines *physical legitimacy*: `preconditions` are symbolic expressions over
the current state, `effect_mapping` declares how a parameter projects onto a
state variable, and `safe_ranges` declares the admissible envelope. Fourth, it
defines *recovery*: `rollback` names the action and the `$previous` references
that restore the last known state.

Two details make the contract robust in practice. All values exchanged with L4
are in engineering units, and the `scale` factor is applied exclusively by L1
and L5; L4 therefore never reasons about raw register integers. In addition, a
capability with several parameters must declare an explicit binding for each
one. If a binding is missing, L5 fails with an explicit error instead of
guessing, which prevents a silent write to the wrong register.

The output of L4 is not the original proposal. On ALLOW, the Gate emits a
sanitized Action Specification containing only `action`, `params`, `agent_id`,
and `intent_id`. The rationale, any extra field, and any metadata added by the
agent are dropped. On DENY or ESCALATE the sanitized payload is `null`.

## D. Deterministic Gate

Let $a$ be an Action Specification, $s$ the current state, $C$ the capability
catalog, and $r$ the caller's role. The Gate computes

$$G(a, s, C, r) = (d, \sigma^*, \tau, a')$$

where $d \in \{\text{ALLOW}, \text{DENY}, \text{ESCALATE}\}$, $\sigma^*$ is the
first stage that failed, $\tau$ is the ordered trace of stage results, and
$a' = \pi(a)$ if $d = \text{ALLOW}$ and $a' = \bot$ otherwise. The function is
pure: it performs no I/O, holds no mutable state, and uses only the timestamps
supplied in the policy context, so identical inputs produce identical verdicts
and the decision can be unit-tested in isolation.

The evaluation proceeds through five stages, summarized in Table II. The first
failure short-circuits the pipeline and determines the verdict; later stages are
not evaluated. Each stage returns a structured result with a pass flag, a
failure verdict, a human-readable reason, and optional details.

**TABLE II — Gate stages and failure semantics**

| Stage | Question | Failure verdict |
|---|---|---|
| 1. Schema | Is the action known, is the agent identified, are the parameters complete, typed, and within declared bounds? | DENY |
| 2. Authorization | Is the agent listed, and does its role satisfy every threshold rule triggered by the request? | DENY (unknown agent) / ESCALATE (role) |
| 3. Preconditions | Does the current state satisfy every symbolic precondition? | DENY |
| 4. Simulation | Does the projected state remain inside every declared safe range? | DENY |
| 5. Policy | Is the requested change within the maximum delta, cooldown, and rate limit? | ESCALATE (delta) / DENY (cooldown, rate) |

*Stage 1, schema.* The action must exist in the catalog, the proposal must carry
an `agent_id` for traceability, every parameter required by `params_schema` must
be present with the declared type, and the values must lie within the declared
minimum and maximum. Parameters not declared in the schema are rejected rather
than ignored, which blocks parameter smuggling.

*Stage 2, authorization.* The agent identity must appear in
`authorized_agents`. Threshold rules are then evaluated: if a rule triggers and
the caller's role does not match `required_role`, the verdict is ESCALATE, not
DENY, because the request may be legitimate but exceeds the agent's authority.
An unknown agent, by contrast, is a categorical DENY.

*Stage 3, preconditions.* Each precondition is parsed by a deliberately small
evaluator of the form `field op literal`, with `op` in
`{==, !=, >, >=, <, <=}` and booleans or numbers on the right-hand side. A
precondition that cannot be parsed is a failure, not a skip. This closes a
silent failure mode observed in an earlier version of the catalog, where a
precondition written with a colon did not match the grammar and was effectively
ignored.

*Stage 4, simulation.* The Gate copies the current state, applies
`effect_mapping` to project the commanded parameters onto state variables, and
checks the resulting state against `safe_ranges`. For the pump, the enforced
projection maps `setpoint_hz` onto `pump_speed_hz`, and the admissible envelope
is $15 \le f \le 40$ Hz together with $1.0 \le p \le 8.0$ bar. The frequency
bound is the operational encoding of the pressure ceiling: the measured
characteristic of the station is $p \approx 0.1994\,f$, so the upper bound of
40 Hz corresponds to 7.98 bar. Coupling the two envelopes in this way lets the
Gate reject an unsafe pressure trajectory using a single commanded variable.
The qualitative `declared_effects` entries document the expected coupling for
review; the enforced projection is the one declared in `effect_mapping`.

*Stage 5, policy.* The requested delta is compared with `max_delta`, using
`state_key_map` to relate a parameter to its current state variable. A delta
above the limit yields ESCALATE, since a large but otherwise safe step may be
acceptable with human approval. Cooldown and rate-limit violations yield DENY
because they indicate abusive or runaway behaviour rather than a marginal
request.

The ordering of the stages follows the cost and the nature of the evidence.
Schema and identity checks are cheap and reject malformed input before any
domain reasoning. Authority is checked before plant state so that an agent
cannot probe the process through precondition messages. The physical simulation
runs after preconditions because it presumes a plant that is able to accept the
command, and before policy because an out-of-envelope request must be denied
regardless of its size. This ordering also has a methodological consequence: to
observe a physical denial, the request must first pass authorization, so the
experiment uses a supervisor identity for the out-of-envelope episode.

The three verdicts have distinct operational meanings. ALLOW authorizes L5 to
execute the sanitized payload. DENY blocks the request and emits no payload.
ESCALATE also emits no payload, but forwards the proposal to a human supervisor
with the stage and reason that triggered it. ESCALATE is therefore a
*deferral*, not a soft approval: the plant remains in its previous state until a
human decides. In all three cases the verdict and its trace are written to L6.

As an illustration of the instantiated contract, a request for 35 Hz by
`agent-operator-1` passes all five stages and is executed; a request for 39 Hz by
the same agent fails at authorization, because it exceeds the 38 Hz operational
threshold, and is escalated; a request for 45 Hz by `agent-supervisor` passes
authorization but fails at simulation, because 45 Hz lies outside the 40 Hz
physical envelope, and is denied. The example exercises the three verdicts with
the same capability and the same plant.

The Gate is also fail-closed with respect to its own implementation. Each stage
is invoked inside an exception handler; an unexpected error is converted into a
DENY attributed to the failing stage rather than propagated to the caller. A
defect in the policy code can therefore block a command, but it cannot authorize
one.

## E. Execution, feedback, and evidence

L5 receives only an approved payload. It resolves the binding of each parameter,
converts the engineering value to a raw register integer, and compares the
request with the current value before writing. Parameters already at the
requested value are not rewritten, which makes repeated identical commands
idempotent and returns a NO_OP result. After writing, L5 reads each register
back and compares the echo with the intended raw value; any mismatch triggers a
rollback to the state captured before the write and the episode is recorded as
ROLLED_BACK.

L6 closes the loop on the evidence side. Each record contains the `intent_id`,
the proposal, the verdict, the per-stage reasons, the execution status, the
previous state, the resulting state, and `prev_hash`/`hash` fields computed with
SHA-256 over the canonical record. Because the file is append-only and has no
update or delete path, altering an earlier record breaks the chain at that
point. `verify()` recomputes the chain from the first record and reports the
first inconsistency, which makes the audit independently checkable after the
experiment.

The complete loop is therefore: L2 reads the plant, L3 proposes, L4 arbitrates,
L5 executes only on ALLOW and verifies the echo, L2 re-reads the effect, and L6
records the whole episode. Rejected episodes leave the plant unchanged and still
produce an audit record, so the absence of an action is itself evidenced.

## F. Implementation and reproducibility

The prototype is implemented in Python 3 with `pymodbus` 3.9.2 against a Modbus
TCP simulator. The Gate is a standalone module with no third-party dependency
and is covered by a unit-test suite that exercises all three verdicts, the
multi-parameter execution path, idempotence, rollback, and tamper detection on
the audit chain. The experimental protocol runs three episodes against the live
plant: an authorized setpoint inside the operational envelope, a request that
crosses the 38 Hz role threshold, and a request outside the 40 Hz physical
envelope issued by a supervisor. Before the first episode, a bootstrap step
places the plant at 30 Hz through L5 without the Gate, so that the approved
episode produces a real write rather than a no-op; the bootstrap is recorded as
commissioning and excluded from the episode count.

For reproducibility, the catalog, the Gate source, the physical sweep, the
experiment summary, and the audit log are versioned together. The summary
records the Python and `pymodbus` versions, the SHA-256 digest of the Gate
module, and the hash of every episode, so a reported run can be tied to the
exact code and contract that produced it. All figures are generated directly from the experiment summary
and the physical sweep rather than from hand-transcribed values.
