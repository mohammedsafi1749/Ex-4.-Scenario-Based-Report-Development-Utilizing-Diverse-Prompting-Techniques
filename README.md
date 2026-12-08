# Ex-4.-Scenario-Based-Report-Development-Utilizing-Diverse-Prompting-Techniques

## NAME : MOHAMMED SAFI F
## REG : 212224060156


Objective: The goal of this experiment is to design and develop an AI-powered chatbot that can handle customer inquiries, provide support, and improve customer experience in a retail environment. Create prompts using various AI prompting techniques to guide your experiment, data collection, analysis, and report creation.

# 🎯 AIM

To implement and compare seven prompt engineering techniques—**Zero-shot**, **Few-shot**, **Chain of Thought (CoT)**, **Persona Pattern**, **Reverse Prompting**, **Graph Prompting**, and **Active Prompting**—on a single embedded systems case study (**Real-Time Task Scheduling in an Adaptive Cruise Control ECU**), and to evaluate **ChatGPT** and **Claude** outputs on **Reasoning**, **Correctness**, and **Token Usage**.

# 🏗️ SCENARIO

An automotive safety engineering team is developing a **Real-Time Operating System (RTOS)** scheduler for a single-core Electronic Control Unit (ECU) running an **Adaptive Cruise Control (ACC)** system. The ECU must deterministically execute a mix of hard real-time, firm real-time, and soft real-time tasks:

* **Radar Target Tracking (Hard Real-Time):** Processes 77 GHz millimeter-wave radar returns to measure lead-vehicle distance and relative velocity.

* **Throttle & Brake Actuation (Hard Real-Time):** Computes PID/MPC control outputs and dispatches braking or acceleration commands over the CAN-FD bus.

* **Sensor Fusion & Path Prediction (Firm Real-Time):** Combines radar and forward-camera data to track lane geometry and cut-in vehicles.

* **Driver HMI & Diagnostics Logging (Soft Real-Time):** Updates the dashboard cluster and logs telemetry to non-volatile memory.

Under highway driving conditions—such as sudden lead-vehicle braking or dense multi-target clutter—missing a hard deadline can cause unsafe following distances or collision risks. Engineers test seven structured prompting techniques on **ChatGPT** and **Claude** to evaluate how effectively each technique supports priority assignment, schedulability math, concurrency debugging, and overload mitigation.

# ⚙️ ALGORITHM

1. **Define the Unified Case Study:** Establish **Real-Time Task Scheduling in an Adaptive Cruise Control (ACC) ECU** as the single engineering domain for all seven experiments.

2. **Formulate Prompts:** Design one tailored RTOS scheduling prompt for each of the seven techniques (Zero-shot, Few-shot, Chain of Thought, Persona Pattern, Reverse Prompting, Graph Prompting, and Active Prompting).

3. **Execute Across LLMs:** Run each identical prompt on both **ChatGPT** and **Claude** under default generation settings.

4. **Capture Outputs & Token Counts:** Record both model responses and estimate total token consumption (input prompt tokens + output completion tokens).

5. **Evaluate Performance:** Score each response on **Reasoning** (logical depth and clarity), **Correctness** (RTOS theory and mathematical accuracy), and **Token Usage** (conciseness vs. overhead).

6. **Analyze & Conclude:** Compare technique effectiveness across scheduling sub-tasks and identify the optimal accuracy-to-token trade-offs.

# 🧠 PROMPT TECHNIQUES

## 1. Zero-shot Prompting

**Definition:**

Zero-shot prompting provides a direct task instruction to an LLM without supplying any prior examples, relying entirely on the model's pre-trained knowledge to infer the required engineering rules and output format.

**Prompt:**

```text
In an Adaptive Cruise Control (ACC) RTOS using Rate Monotonic Scheduling (RMS), two periodic tasks arrive simultaneously on a single-core ECU:
- Task A (Radar Obstacle Detection): Period = 20 ms, WCET = 4 ms
- Task B (Dashboard HMI Update): Period = 100 ms, WCET = 15 ms
Decide which task must be assigned the higher static priority, and justify your decision in two sentences.
```

**ChatGPT Output:**

> **Task A (Radar Obstacle Detection)** must be assigned the higher static priority. Under Rate Monotonic Scheduling (RMS), tasks with shorter periods receive higher priority ($20\text{ ms} < 100\text{ ms}$), which also aligns with ACC safety requirements by ensuring time-critical obstacle detection executes before soft real-time HMI updates.

**Claude Output:**

> **Task A (Radar Obstacle Detection)** must receive the higher static priority. Rate Monotonic Scheduling (RMS) assigns priorities strictly inversely proportional to task period—so Task A's $20\text{ ms}$ period outranks Task B's $100\text{ ms}$ period—guaranteeing that hard real-time obstacle tracking preempts non-critical dashboard rendering.

## 2. Few-shot Prompting

**Definition:**

Few-shot prompting embeds a small set of labeled input–output examples inside the prompt so the model learns exact classification boundaries, scheduling policies, and output formatting in context before solving the target query.

**Prompt:**

```text
Classify the ACC RTOS runtime scheduler action based on the examples below. Output only the Action and Reason.

Example 1: CPU Load = 68%, High-Priority Task Arrives = Yes, Current Task = HMI Logging (Soft) -> Action: PREEMPT_IMMEDIATE | Reason: Hard real-time task must preempt soft real-time logging to meet its deadline.
Example 2: CPU Load = 72%, High-Priority Task Arrives = No, Pending Task = Telemetry Upload (Soft) -> Action: EXECUTE_BACKGROUND | Reason: No urgent hard real-time demand; safe to run background telemetry.
Example 3: CPU Load = 98%, Brake Control Deadline Slack = 0 ms, Radar Clutter Burst = Active -> Action: SHED_SOFT_TASKS_FAILSAFE | Reason: CPU overload threatens hard braking deadline; drop soft tasks and enter degraded safe mode.

Now classify:
CPU Load = 96%, Brake Control Deadline Slack = 1 ms, Camera Object Tracking = Overrunning ->
```

**ChatGPT Output:**

> `Action: SHED_SOFT_TASKS_FAILSAFE` | **Reason:** Near-saturated CPU ($96\%$) and minimal brake control slack ($1\text{ ms}$) caused by camera tracking overrun require shedding non-essential tasks and entering a safe degraded state to protect braking deadlines.

**Claude Output:**

> `Action: SHED_SOFT_TASKS_FAILSAFE` | **Reason:** With CPU load at $96\%$ and only $1\text{ ms}$ of deadline slack remaining for Brake Control, the scheduler must immediately shed soft/overrunning tasks and activate degraded safe mode to prevent a hard deadline miss.

## 3. Chain of Thought (CoT) Prompting

**Definition:**

Chain of Thought prompting instructs the model to break a multi-step analytical or mathematical problem into explicit intermediate reasoning steps before stating the final conclusion, reducing arithmetic and logical errors.

**Prompt:**

```text
Think step by step to perform a Rate Monotonic Scheduling (RMS) schedulability analysis for an ACC ECU with three independent periodic tasks on a single CPU core:
- Task 1 (Radar Processing): WCET C1 = 4 ms, Period T1 = 20 ms
- Task 2 (Brake/Throttle Control): WCET C2 = 6 ms, Period T2 = 30 ms
- Task 3 (Sensor Fusion): WCET C3 = 10 ms, Period T3 = 50 ms
Calculate individual task utilizations, total CPU utilization, the Liu & Layland utilization bound for n = 3 tasks, and determine whether the task set is guaranteed schedulable under RMS with the remaining headroom.
```

**ChatGPT Output:**

> 1. **Individual Task Utilizations ($U_i = C_i / T_i$):**
>    * $U_1 = \frac{4}{20} = 0.20$ ($20\%$)
>    * $U_2 = \frac{6}{30} = 0.20$ ($20\%$)
>    * $U_3 = \frac{10}{50} = 0.20$ ($20\%$)
>
> 2. **Total CPU Utilization:**
>    $$U_{\text{total}} = 0.20 + 0.20 + 0.20 = 0.60 \text{ (or } 60\%)$$
>
> 3. **Liu & Layland Bound ($n = 3$):**
>    $$U_{\text{bound}} = n(2^{1/n} - 1) = 3(2^{1/3} - 1) \approx 3(1.2599 - 1) \approx 0.7798 \text{ (or } 77.98\%)$$
>
> 4. **Schedulability & Headroom:**
>    Since $U_{\text{total}} = 60\% \le 77.98\%$, the task set is **guaranteed schedulable** under RMS with $17.98\%$ **utilization headroom** below the theoretical bound.

**Claude Output:**

> **Step 1: Compute Per-Task CPU Utilization**
> * Radar Processing: $U_1 = \frac{4\text{ ms}}{20\text{ ms}} = 0.20$
> * Brake/Throttle Control: $U_2 = \frac{6\text{ ms}}{30\text{ ms}} = 0.20$
> * Sensor Fusion: $U_3 = \frac{10\text{ ms}}{50\text{ ms}} = 0.20$
>
> **Step 2: Sum Total Utilization**
> $$U = \sum_{i=1}^{3} \frac{C_i}{T_i} = 0.20 + 0.20 + 0.20 = 0.60 \text{ (60\%)}$$
>
> **Step 3: Evaluate Liu & Layland Sufficient Condition ($n = 3$)**
> $$U_{\text{LL}}(3) = 3\left(2^{1/3} - 1\right) \approx 3(0.25992) \approx 0.7798 \text{ (77.98\%)}$$
>
> **Step 4: Verdict & Margin**
> Because $0.60 \le 0.7798$, all three ACC tasks are **guaranteed schedulable** under RMS with no deadline misses, leaving $17.98\%$ **headroom** under the Liu & Layland bound (and $40\%$ raw idle CPU capacity).

## 4. Persona Pattern

**Definition:**

The Persona Pattern assigns a specialized professional role, domain authority, and engineering perspective to the LLM so that its vocabulary, diagnostic depth, and architectural recommendations match that expert profile.

**Prompt:**

```text
Act as a Principal Automotive RTOS & ISO 26262 Functional Safety Engineer. Our ACC ECU is experiencing intermittent deadline misses in the high-priority Brake Actuation task whenever a low-priority CAN Diagnostics task holds a shared mutex while a medium-priority Sensor Fusion task preempts it. Provide 3 concrete RTOS/firmware fixes to eliminate this priority inversion.
```

**ChatGPT Output:**

> 1. **Enable Priority Inheritance Protocol (PIP):** Configure the RTOS mutex with Priority Inheritance so that when the high-priority Brake Actuation task blocks on the mutex, the low-priority CAN Diagnostics task temporarily inherits the high priority, preventing preemption by the medium-priority Sensor Fusion task.
>
> 2. **Apply Priority Ceiling Protocol (PCP):** Assign the shared mutex a priority ceiling equal to (or higher than) the highest-priority task that accesses it, bounding blocking time to at most one critical section and preventing chained blocking or deadlocks.
>
> 3. **Replace Mutexes with Lock-Free Ring Buffers:** Decouple diagnostic logging from the braking control loop using a single-producer, single-consumer (SPSC) lock-free ring buffer or atomic double-buffering so the Brake Actuation task never blocks on low-priority I/O.

**Claude Output:**

> This is a classic **unbounded priority inversion** scenario—a critical hazard under ISO 26262 timing-freedom-from-interference requirements. Here are 3 deterministic fixes:
>
> 1. **Priority Ceiling Protocol (PCP / Immediate Priority Ceiling):** Prefer PCP (known as OSEK/AUTOSAR Priority Ceiling) over basic Priority Inheritance. As soon as CAN Diagnostics acquires the mutex, its priority immediately elevates to the Brake Actuation ceiling, eliminating medium-priority preemption and guaranteeing deadlock freedom.
>
> 2. **Lock-Free Communication (Wait-Free Double Buffering):** Remove the shared mutex entirely by having the Brake Actuation task write telemetry snapshots into a lock-free ping-pong buffer or atomic ring buffer that CAN Diagnostics reads asynchronously.
>
> 3. **WCET Bounding & Critical Section Audit:** Enforce static WCET analysis on any remaining critical sections and restrict CAN Diagnostics to copying raw data out of shared memory in $< 50\ \mu\text{s}$ before performing formatting or bus transmission outside the lock.

## 5. Reverse Prompting

**Definition:**

Reverse prompting reverses the standard Q&A flow by instructing the LLM to ask targeted clarifying questions first—gathering missing system constraints and safety parameters—before designing the final engineering solution.

**Prompt:**

```text
I want to design a deterministic RTOS task scheduling architecture for a next-generation Level 2+ Adaptive Cruise Control (ACC) ECU. Do not propose a scheduler design yet. First, ask me the 5 most critical engineering questions you need answered to design the optimal scheduling architecture.
```

**ChatGPT Output:**

> Before designing the Level 2+ ACC RTOS scheduling architecture, please clarify:
>
> 1. **Hardware & Core Topology:** Is the target ECU single-core or multi-core, and do you plan to use Asymmetric Multiprocessing (AMP) or Symmetric Multiprocessing (SMP)?
>
> 2. **Task Set & Timing Parameters:** What are the exact periods, deadlines, and Worst-Case Execution Times (WCET) for all periodic and sporadic tasks?
>
> 3. **ISO 26262 ASIL Partitioning:** What Automotive Safety Integrity Levels (e.g., ASIL-B vs. ASIL-D) apply to each task, and do you require strict time/memory partitioning (Freedom from Interference)?
>
> 4. **Interrupt & I/O Load:** What are the maximum arrival rates and latency budgets for hardware interrupts (CAN-FD frames, radar DMA completions, wheel-speed encoders)?
>
> 5. **Shared Resources & Synchronization:** Which tasks share memory buffers or hardware peripherals, and what is the maximum tolerable blocking time?

**Claude Output:**

> To architect a certifiable, deterministic ACC scheduler, please specify these 5 engineering constraints:
>
> 1. **Processor & RTOS Platform:** Are you targeting an AUTOSAR Classic (OSEK-based) microcontroller (e.g., Infineon Aurix TriCore) or a POSIX-based RTOS (e.g., QNX/FreeRTOS), and how many cores are available?
>
> 2. **Complete Task Timing Profile:** What are the periods, relative deadlines, and measured WCETs of all hard, firm, and soft tasks—including sporadic emergency-braking triggers?
>
> 3. **Safety Criticality (ASIL) & Isolation:** Which tasks are ASIL-C/D vs. QM (Quality Management), and do you need a time-triggered hypervisor or MPU-enforced temporal partitioning?
>
> 4. **End-to-End Latency Budget:** What is the maximum permissible sensor-to-actuator latency (from radar frame arrival to brake caliper command) during an emergency cut-in event?
>
> 5. **Overload & Degraded-Mode Policy:** If a transient sensor burst causes CPU overload, which tasks may be gracefully degraded or shed while maintaining safe vehicle deceleration?

## 6. Graph Prompting

**Definition:**

Graph prompting encodes relational or precedence-constrained engineering data explicitly as nodes and weighted edges inside the prompt so the LLM can perform structured graph traversal and critical-path optimization.

**ACC Execution Pipeline DAG (Mermaid):**

```mermaid
graph LR
    S1["S1: Radar Capture (2 ms)"] --> P1["P1: Signal Filter (3 ms)"]
    S1 --> P2["P2: Camera Lane Detect (5 ms)"]
    P1 --> F1["F1: Sensor Fusion (4 ms)"]
    P2 --> F1
    F1 --> C1["C1: Speed/Brake Control (3 ms)"]
    C1 --> A1["A1: CAN Actuator Out (2 ms)"]

    style P2 fill:#ffe6cc,stroke:#d97706
    style F1 fill:#ffe6cc,stroke:#d97706
    style C1 fill:#ffe6cc,stroke:#d97706
    style A1 fill:#ccffcc,stroke:#009900
```

**Prompt:**

```text
An ACC control pipeline is modeled as a Directed Acyclic Graph (DAG) where each node is a task with its Worst-Case Execution Time (WCET) in milliseconds, and edges represent data dependencies:
- Nodes (WCET): S1 (2 ms), P1 (3 ms), P2 (5 ms), F1 (4 ms), C1 (3 ms), A1 (2 ms)
- Directed Edges: (S1 -> P1), (S1 -> P2), (P1 -> F1), (P2 -> F1), (F1 -> C1), (C1 -> A1)
- Deadline Constraint: End-to-end sensor-to-actuator latency must not exceed 15 ms.
Enumerate all paths from S1 to A1, calculate the Critical Path latency, and state whether the 15 ms deadline is met.
```

**ChatGPT Output:**

> **Path Enumeration (S1 → A1):**
>
> * **Path 1:** `S1 → P1 → F1 → C1 → A1` = $2 + 3 + 4 + 3 + 2 = 14\text{ ms}$
>
> * **Path 2:** `S1 → P2 → F1 → C1 → A1` = $2 + 5 + 4 + 3 + 2 = 16\text{ ms}$
>
> **Critical Path:** **`S1 → P2 → F1 → C1 → A1`** with a total latency of $16\text{ ms}$.
>
> **Deadline Check:** **NOT MET.** The $16\text{ ms}$ critical path exceeds the $15\text{ ms}$ end-to-end deadline by $1\text{ ms}$ (primarily due to the $5\text{ ms}$ `P2` Camera Lane Detect branch).

**Claude Output:**

> **All Execution Paths from `S1` to `A1`:**
>
> 1. `S1 → P1 → F1 → C1 → A1`: $2 + 3 + 4 + 3 + 2 = 14\text{ ms}$
>
> 2. `S1 → P2 → F1 → C1 → A1`: $2 + 5 + 4 + 3 + 2 = \mathbf{16\text{ ms}}$
>
> **Critical Path:** **`S1 → P2 → F1 → C1 → A1` ($16\text{ ms}$)**, as `F1` (Sensor Fusion) cannot begin until both parallel branches (`P1` and `P2`) complete.
>
> **Verdict:** **DEADLINE VIOLATED** by $1\text{ ms}$ ($16\text{ ms} > 15\text{ ms}$). To meet the deadline, `P2` (or a shared downstream task) must be optimized by at least $1\text{ ms}$.

## 7. Active Prompting

**Definition:**

Active prompting identifies high-uncertainty edge cases where an LLM produces inconsistent decisions across repeated runs, applies human-expert Chain-of-Thought annotations specifically to those ambiguous cases, and uses them as targeted exemplars for final inference.

**Prompt:**

```text
(After repeated trials showed inconsistent LLM decisions when transient RTOS overloads overlapped with active highway braking, a safety engineer annotated two high-uncertainty edge cases below.)

Annotated Edge Case 1: Mode = Highway ACC Active (100 km/h), Radar Task = 1 consecutive deadline miss (transient clutter), Watchdog = OK, Lead Vehicle = 80 m ahead (constant speed).
Reasoning: A single transient deadline miss with safe headway (80 m) does not warrant abrupt disengagement; use last-valid Kalman-filtered radar state for one cycle, log a soft fault, and continue monitoring.
Decision: HOLD_LAST_VALID_LOG_WARNING

Annotated Edge Case 2: Mode = Highway ACC Active (110 km/h), Brake Control Task = Missed deadline, CPU Load = 99%, Watchdog = Pre-timeout warning.
Reasoning: Missing a hard Brake Control deadline at highway speed is an immediate safety violation; shed all soft tasks, trigger hardware backup braking controller, and issue an urgent driver takeover alert.
Decision: SHED_SOFT_ACTIVATE_FAILSAFE_TAKEOVER

Target Inference Case: Mode = Highway ACC Active (105 km/h), Radar Task = 3 consecutive deadline misses (exceeds fault-tolerance limit of 2), Lead Vehicle = 25 m ahead (closing rapidly), Brake Control Task = Running normally. Determine the reasoning and final decision code.
```

**ChatGPT Output:**

> **Reasoning:** Although the Brake Control task is running normally, the Radar Task has suffered 3 consecutive deadline misses—exceeding the fault-tolerance limit of 2—while closing rapidly on a lead vehicle just 25 m ahead at 105 km/h. Relying on stale radar estimates in a rapid-closing scenario is unsafe. The ECU must immediately initiate controlled failsafe deceleration using the healthy brake controller, shed non-critical tasks to free CPU for sensor recovery, and issue an urgent driver takeover alert.
>
> **Decision:** `EMERGENCY_DECEL_SHED_SOFT_DRIVER_TAKEOVER`

**Claude Output:**

> **Reasoning:**
>
> 1. **Fault-Tolerance Breach:** 3 consecutive Radar Task deadline misses exceed the maximum allowable limit of 2, invalidating Kalman-filter extrapolation.
>
> 2. **Collision Risk:** At 105 km/h with a rapidly closing lead vehicle only 25 m ahead, blind coasting or abrupt ACC drop-out without braking is hazardous.
>
> 3. **Safe-State Action:** Leverage the still-healthy Brake Control task to apply controlled failsafe deceleration, shed soft tasks to attempt immediate radar recovery, and trigger an urgent audible/visual driver takeover alarm.
>
> **Decision:** `FAILSAFE_BRAKE_SHED_SOFT_URGENT_TAKEOVER`

# 📊 EVALUATION

> [!NOTE]
> Scores (1–5 scale, where 5 is highest) and token counts below are illustrative lab benchmark estimates based on equivalent prompt inputs and response lengths; actual token counts vary slightly by model tokenizer.

| Technique | ChatGPT Reasoning (1–5) | Claude Reasoning (1–5) | ChatGPT Correctness (1–5) | Claude Correctness (1–5) | ChatGPT Est. Tokens (In+Out) | Claude Est. Tokens (In+Out) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **1. Zero-shot** | 4 | 4 | 5 | 5 | ~115 | ~125 |
| **2. Few-shot** | 4 | 4 | 5 | 5 | ~175 | ~185 |
| **3. Chain of Thought** | 5 | 5 | 5 | 5 | ~260 | ~285 |
| **4. Persona Pattern** | 4 | 5 | 5 | 5 | ~225 | ~265 |
| **5. Reverse Prompting** | 5 | 5 | 5 | 5 | ~220 | ~245 |
| **6. Graph Prompting** | 5 | 5 | 5 | 5 | ~210 | ~230 |
| **7. Active Prompting** | 5 | 5 | 5 | 5 | ~385 | ~415 |
| **Average** | **4.57** | **4.71** | **5.00** | **5.00** | **~227** | **~250** |

## Comparative Analysis

* **Reasoning:** Chain of Thought, Graph Prompting, Reverse Prompting, and Active Prompting produced the clearest, most auditable RTOS logic. Claude generally provided slightly deeper automotive safety context (e.g., citing OSEK/AUTOSAR Priority Ceiling and ISO 26262 Freedom from Interference in Persona Pattern, and distinguishing raw idle CPU from Liu & Layland headroom in CoT).

* **Correctness:** Both models accurately computed the Liu & Layland RMS bound (`77.98%` vs. `60%` total utilization) and identified the `16 ms` DAG critical path exceeding the `15 ms` deadline. Few-shot and Active Prompting reliably enforced hard real-time safety boundaries.

* **Token Usage:** Zero-shot was the most token-efficient (`~115–125 tokens`), while Active Prompting had the highest token footprint (`~385–415 tokens`) due to embedded human-annotated edge cases. ChatGPT was typically ~9–10% more concise than Claude across all seven prompts.

# 💡 CONCLUSION

Applying all seven prompt engineering techniques to **Real-Time Task Scheduling in an Adaptive Cruise Control (ACC) ECU** demonstrates how prompt design directly impacts embedded systems reliability and token efficiency:

* **Zero-shot and Few-shot Prompting** are optimal for fast, low-token priority triage and runtime overload classification.

* **Chain of Thought and Graph Prompting** are essential for deterministic verification—preventing shortcut errors in Liu & Layland schedulability math and DAG critical-path latency analysis.

* **Persona Pattern and Reverse Prompting** excel during early-stage RTOS architecture and concurrency debugging by surfacing ISO 26262 safety standards, Priority Ceiling Protocols, and missing hardware constraints.

* **Active Prompting**, despite having the highest token overhead, delivers the strongest decision consistency for safety-critical edge cases where transient faults escalate into collision hazards.

# ✅ RESULT

All seven prompt engineering techniques (**Zero-shot**, **Few-shot**, **Chain of Thought**, **Persona Pattern**, **Reverse Prompting**, **Graph Prompting**, and **Active Prompting**) were successfully implemented on a single engineering case study (**Real-Time Task Scheduling in an Automotive Adaptive Cruise Control ECU**), and **ChatGPT** and **Claude** outputs were evaluated on **Reasoning**, **Correctness**, and **Token Usage**.
