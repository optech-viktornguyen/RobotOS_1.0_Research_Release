# RobotOS 1.0 — Research Release

RobotOS 1.0 is an independent research project by Optimal Technology Solutions Co., Ltd. that investigates software architectures and programming models for robot control on microcontrollers. It is built on the [Zephyr](https://www.zephyrproject.org/) real-time operating system (RTOS). It is not a distribution or derivative of ROS or ROS 2 and is not affiliated with Open Robotics.

The project develops an architecture and programming model for robot applications. It starts from a common situation: the people who know what a robot should do are often not specialists in real-time embedded software. RobotOS 1.0 places that specialist work in a shared platform. For the tasks the platform supports, application developers describe what the robot should do, and each new application builds on the same foundation instead of starting again.

The research investigates how changes to robot applications affect execution integrity, real-time responsiveness, and the scope of software modification and re-verification. It combines a layered execution architecture, a contract-based approach to physical actions, and a method for developing and verifying task-level applications. Two papers examine complementary questions:

- **[Paper A](documents/RobotOS_1.0_Paper_A_en.pdf), architecture:** How can an execution platform support changing robot applications?
- **[Paper B](documents/RobotOS_1.0_Paper_B_en.pdf), application method:** How can developers build applications within the capabilities and limits of that platform?

**Start here:** the [Reading Guide](documents/RobotOS_1.0_Reading_Guide_en.pdf) (2 pages) points to the section that answers a given question.

**Status:** active research, documents only. RobotOS 1.0 runs on an STM32F407 microcontroller; it uses Zephyr and is not a new RTOS. Results come from computer tests and from a hardware-in-the-loop (HIL) system, in which the control board is real and the robot is simulated. Source code and data from a complete physical robot are planned for [later releases](#release-roadmap).

## How to read this page

| Purpose | Read | You will know |
|---|---|---|
| **Quick overview** | The introduction above and [the three questions in brief](#the-three-questions-in-brief) | What RobotOS 1.0 is, what was found and what is still missing |
| **Why it matters** | [The problem](#research-problem-and-approach), [the value for a development team](#why-a-shared-platform-matters-to-a-development-team) and [who it is for](#who-is-robotos-for) | Why the platform exists and whether it concerns your work |
| **How it works** | [Architecture and programming model](#architecture-and-programming-model), [what changes with an application](#what-changes-when-an-application-changes), [execution integrity](#execution-integrity), [real-time behavior](#real-time-behavior) and [physical observation](#when-a-successful-operation-is-not-a-successful-task) | How the platform and its programming model behave, through worked examples |
| **Evaluate the evidence** | [Evidence](#key-experimental-evidence), [limitations](#scope-limitations-and-trade-offs) and [the papers](#research-documents) | What each result supports, and when another approach is better |
| **Future work and collaboration** | [Release roadmap](#release-roadmap), [RobotOS NEXT](#from-robotos-10-to-robotos-next) and [how to contribute](#invitation-to-review-and-contribute) | What comes next and where help is useful |

## The three questions in brief

| When an application changes… | What this research found | Main limit |
|---|---|---|
| **Execution integrity:** can the platform preserve the required order of recording, physical action and outcome determination, even when execution is interrupted? | The intent of every action is stored durably before the action. An action that may already have happened is not repeated after a restart. | A correct record is not proof of a correct physical result. Sensors can be satisfied by the wrong object. |
| **Real-time responsiveness:** does the robot still react in time? | The emergency stop and the driver alarm do not pass through application code. Other timing properties hold only under stated resource conditions. | There is no proven worst-case bound, and a long computation in the application can delay a network STOP command. |
| **Modification and re-verification:** what must be changed and tested again? | Three applications share one execution platform without changes to its files. A method indicates, before coding, which software layer a new requirement affects. | The shared application skeleton needed one new rule. The method for choosing what to re-verify is still a hypothesis. |

## Research problem and approach

Suppose a team has a working pick-and-place robot and adds a better way to choose the next part. The new function gives the right answer, yet the robot can become worse:

- While the function computes, it can delay the preparation of the next motion or the handling of a STOP command.
- It shares the processor, memory and communication buses with functions that were tested without it.
- If it relies on a sensor reading taken before the last action, it can draw a wrong conclusion about where a part is.

Some of these mistakes cannot be corrected by trying again. A database can repeat an interrupted write, but a robot cannot take back a part that it has already released.

Correct individual functions are therefore not enough. RobotOS 1.0 approaches the problem in three steps: assign each decision to one responsible component, state the resource conditions under which timing is preserved, and give application developers a contract that says what they may rely on and what they must provide.

## Why a shared platform matters to a development team

A robot project needs several kinds of expertise at once: the task, mechanics, electronics, control and real-time embedded software. Small teams do not always have a specialist in the last one. Decisions about threads, priorities, recovery and sensor evidence then end up scattered through the application code, and they often depend on the experience of a few people (Paper A, §1.1).

RobotOS 1.0 is designed to give these decisions a shared, documented place. The mechanisms below exist in RobotOS 1.0. Their benefits for a team are the motivation of the design and questions for further research, not measured results.

**Knowledge that can be used again.** Thread priorities, the order of durable writes and recovery after a restart are designed once for each supported configuration. Application developers use them through a documented interface, and a specialist can inspect or improve them in one place. The knowledge stays valid only within the configurations and loads for which it was checked.

**Work divided by skill.** One person can write the task decisions of an application (its *policy*), another can integrate devices, and a third can take care of system integration and timing. Each needs to understand their own part and the contract at its boundary, not every detail of the system. The team still needs someone who understands the platform as a whole, because some changes cross several layers.

**Earlier planning.** The [requirement classification](#knowing-the-scope-before-writing-code) shows before coding whether a request needs only task logic, a change in the platform or a new sensor. A project lead can use this to ask early who is needed, which equipment is missing and what must be tested again. The method names the layer to change. It does not estimate the amount of work.

**Learning from the task downward.** A student can start with a visible goal, such as filling a tray, and open the lower layers one at a time. Scheduling, durable storage, sensing and testing then appear as parts of one robot problem instead of separate subjects.

**Clearer boundaries for AI-assisted coding.** All code in this project was written with the support of AI coding tools. A policy is a small assignment with a fixed form, stated obligations and test cases derived from them, so its author, human or AI, works within the same limits. Paper B, §12.4, examines what this may change when a language model writes the policy. These points are hypotheses that have not been measured:

- *Risks it may reduce:* wrong decisions about threads or the order of durable writes, because the architecture narrows the decisions given to the policy author and checking tools detect some violations, though [not all of them](#from-a-task-to-a-robot-action); and steps declared successful without evidence, because the platform draws that conclusion.
- *Risks that remain:* a wrong memory write, a function that never returns, a misunderstood task and a wrong test.

**Progress that accumulates.** An improvement in a shared part reaches every application that uses it. For example, writing a second application revealed that the robot must stop and wait after certain failed jobs, and that rule now applies to all three applications. The same sharing also carries risk, because a fault in a shared part reaches every application too.

These benefits have a price. RobotOS 1.0 needs more code and more time per job than the two firmware versions written directly on Zephyr for comparison, and the three changes tried took longer to make on it ([performance and cost](#performance-and-cost)). By argument, the investment makes sense when a team expects several applications on the same foundation; a single fixed task may be better served by firmware written directly on Zephyr (Paper B, §12.3).

## What RobotOS 1.0 provides

| Contribution | How it works | What it means in practice |
|---|---|---|
| **Division of authority**<br>Paper A, §4–5 | The application chooses the work. The platform authorizes actions and determines the outcome of each step. | A developer writes task logic without choosing threads, priorities or the order of durable writes. |
| **Action-integrity contract**<br>Paper A, §6 | Record the intent in durable memory (the *journal*), act, collect evidence, then conclude. After an interruption, an uncertain action stays unknown until it is reconciled. | An interrupted step is neither repeated blindly nor silently counted as successful. |
| **Timing-condition analysis**<br>Paper A, §7 | Resources are treated as several separate budgets, not as one CPU percentage. | A team can see why a change that looks small may still miss a deadline. |
| **Task-level programming model**<br>Paper A, §5; Paper B, §3–4 and 9 | A shared skeleton handles the life cycle of the work. Each application fills in a table of task decisions. | The part specific to each of the three applications is 167 to 579 lines of policy code. |
| **Requirement classification**<br>Paper B, §6 | Eight conditions compare a requirement with what the platform can observe and do. | A requirement that policy code alone cannot meet can be recognized before it is programmed. |
| **Re-verification after a change**<br>Paper A, §7.4 and 8; Paper B, §11 | Properties kept by structure are separated from those that depend on load and configuration. | Old test results are reused only when their conditions still hold. The selection rule itself is not yet validated. |
| **Limits of physical observation**<br>Paper B, §5 | Each outcome carries the assumptions under which it says something about the physical world. | A designer can see when a better sensor or a different action sequence is needed instead of more code. |
| **Verification strategy by test environment**<br>Paper A, §8–10; Paper B, §10 | Each question is assigned to the environment that can answer it. The results in this release come from computer tests and the HIL system; physical robot data are planned for Beta. | Many logic faults can be sought before any mechanism moves. |

Individual mechanisms such as layering or writing a journal before acting are not new. The contribution lies in how they are analyzed, combined and tested for robots on one microcontroller.

## Who is RobotOS for?

A small team should be able to explore ambitious robotics ideas without first rebuilding the entire execution and verification infrastructure for every project. That is the motivation of this work, not a measured result.

### Students and educators

RobotOS 1.0 offers one worked example that connects a robot task with the embedded system underneath it. An educator can use it in courses on robotics, embedded systems, RTOS scheduling, software architecture or verification. Students can follow the same job from the task decision down to the journal, the motion data and the interrupts, and they can study failures that are documented along with the successes.

Four exercises can be built from the papers alone, without a robot. They are suggestions and have not been tried in a course:

| Exercise | What students practice | Material |
|---|---|---|
| Two applications each use 30 % of the CPU. Calculate which one meets a 60 ms limit, then change one parameter so that the other does too. | Scheduling and response time | Paper A, §7 |
| Power is lost at a chosen point of a pick-and-place job. Decide what the controller may conclude after the restart, and what it must not repeat. | Recovery and irreversible actions | Paper A, §6 |
| Take a new requirement for the robot and name the software layers that must change to meet it. | Requirements analysis and software architecture | Paper B, §6 |
| Describe two physical situations that give the same sensor readings, then propose an observation that separates them. | Sensing and the limits of verification | Paper B, §5 |

### Small engineering teams and startups

A small team has to decide what to build, whom to assign and what to test with few people and little spare time. RobotOS 1.0 addresses three of its recurring questions:

- **Who is responsible for this decision?** The architecture assigns each one to the application, the Framework, the Adapter or system integration.
- **How far does this request reach?** The classification names the missing capability before the team commits to an implementation.
- **What must be tested again?** The analysis separates properties kept by structure from those that depend on load and configuration.

The questions are useful even for a team that never adopts the code. With the Alpha release, a team whose task fits the supported scope can also examine the execution platform itself. No measured version of RobotOS 1.0 has passed acceptance, so this is a basis for evaluation and prototyping, not for production.

### Researchers

The papers state their claims together with assumptions, unfavorable results and open problems, so that others can test them. Several questions are ready for independent work:

- proven worst-case timing bounds in place of the observed values (Paper A, §7);
- the rule for choosing what to verify again after a change, which is still a hypothesis (Paper B, §11);
- the classification of requirements written by people outside the team (Paper B, §13.3);
- policy code generated by a language model, compared with code written directly on Zephyr (Paper B, §12.4);
- the difference between the HIL system and a physical robot, once the Beta data are available.

### Independent developers

A developer without a finished mechanism can study control logic and failure cases first, and decide later which hardware is worth building. The simulated part of the work needs a computer; timing questions need a real controller.

### What is available today

Today, the papers support study, teaching and review. Hands-on use begins with the source code planned for the Alpha release. Nobody outside the team has used the method yet, and this research has not measured savings in cost or time, learning outcomes or adoption.

## Architecture and programming model

![Layer diagram of RobotOS 1.0. From top to bottom: the Application layer with the policy and the application skeleton; the façade; the RobotOS 1.0 intermediate layer with the Framework and, below the device interface, the Adapter; the inherited Platform layer with Zephyr 3.6.0, drivers, timers, DMA and interrupts; and the robot devices outside the software. A separate system integration component sets values in each layer at build time.](assets/Architecture.png)

*The four layers and the system integration component, which sets values in each layer at build time (Paper A, Figure 4).*

| Component | Responsibility |
|---|---|
| **Application** | Chooses the next work, judges whether the task goal was met and decides how to continue. It consists of a shared *application skeleton* and a *policy* written for each application. |
| **Framework** | Accepts or rejects work, authorizes each action, determines the outcome of each step from evidence, and records it durably. |
| **Adapter** | Drives the devices, generates motion, and passes up sensor evidence with its sampling time. It does not decide whether a step succeeded. |
| **Platform** | Zephyr and the device drivers. |
| **System integration** | Outside the four layers. At build time, it selects the application, threads, priorities and device settings, and declares the sensor types and evidence rules of the station. |

### From a task to a robot action

The programming model describes work in a few terms:

- A **template** declares the steps of a type of work and the evidence each step needs. It is registered once at startup.
- A **plan** names the template and the targets of one request, for example "from cell 1 to cell 5".
- A **job** is one request that the Framework has accepted. In this release, it is one round of picking, transferring and placing a part.
- An **operation** is one step of a job: Pick, Transfer or Place.
- The **policy** is a table of ten functions and five declared values that hold the task decisions of one application.
- The **application skeleton** calls the policy, submits and tracks jobs, and handles recovery for every application.

In the *fill* application, the robot fills a given pattern of tray positions, called *cells*, with parts from another tray. The listing below is **pseudocode, not the syntax of the SDK**. It shows the core of what the application developer decides, shortened from Paper B, §9.2:

```text
choose next job:
    sort the place cells into   unknown | filled | out of attempts | unfilled
    sort the pick cells into    unknown | has a usable part | empty

    if no place cell is unfilled:
        some place cell is unknown         ->  wait
        every place cell is filled         ->  done, goal met
        some cells are out of attempts     ->  done, goal not met
    if no usable part is left              ->  wait
    otherwise                              ->  transfer from the first usable pick cell
                                               to the first unfilled place cell
```

*Done* means that the application has no further job to choose, not that the task succeeded. If a cell stays empty after its allowed number of attempts, the task ends and reports that cell as failed (Paper B, §7.3). A cell is *unknown* until a fresh sensor sample has been taken after the last job that touched it. This logic contains no trajectory, thread, priority or journal operation. The Framework decides whether the job is accepted, when each action may start and whether each step passed. System integration has already fixed the threads and the evidence rules at build time. On the HIL system, the complete application runs on the microcontroller without ROS 2.

The two sides are bound by a contract:

![Contract diagram with three parties. The application policy has obligations, such as using only the documented interface. The application skeleton and execution platform give the guarantee, such as a defined set of outcomes. The physical environment is assumed to behave as stated, for example that the cell sensor reports correctly and no foreign object enters the cell. The guarantee holds only when the obligations and assumptions hold.](assets/Execution_Contract.png)

*The guarantee is in force only when the application policy meets its obligations and the environment assumptions hold (Paper B, Figure 5).*

The boundary is checked by the compiler, source-checking tools and run-time checks, not by memory protection. In a test with 12 policies written to violate it, static checks caught 8, a run-time check caught 1, and 3 were not blocked (Paper A, §4.4).

## What changes when an application changes?

Three applications were written for the same station. They share the Framework, the Adapter, the Platform and the application skeleton, and differ in their policy (Paper B, §9).

| | Shuttle | Fill | Tray consolidation |
|---|---|---|---|
| **Next job** | Next part of the tray being emptied, in cell order | First usable part, to the first unfilled cell of the pattern | First part of tray A, to the first empty cell of tray B |
| **Task goal is met when** | The set number of batches is done; it can also run continuously | Every cell of the pattern is occupied | Tray A certainly has no part left |
| **Policy code** | 579 lines | 220 lines | 167 lines |
| **Tested on** | HIL: 3 runs, 166 fully successful jobs | HIL: 2 runs, 8 fully successful jobs | Computer only: 6 test cases passed |

A *fully successful* job passed every step, met the task goal according to the application, and has a durable result. The simulated vacuum parameters were favorable and the mechanical model was off, so these counts describe software behavior, not the pick success rate of a robot. Both HIL results come from a build older than the latest one measured (Paper A, §10.6).

All three policies judge an individual job in the same way, from the outcomes of its steps. They differ in which job comes next, when the task is complete and what to do after an early pick failure.

Adding the fill application changed no file of the execution platform. Having a second application did reveal a missing rule in the shared skeleton: if the robot has held a part, or may have held it, and the job did not pass, the machine must stop and wait for the operator. Every application depends on that skeleton, so the paper reports this as an unfavorable result.

### Knowing the scope before writing code

Requirements can sound equally simple and still need very different work (Paper B, §1.1 and 6):

| Requirement | What is missing | Scope |
|---|---|---|
| Fill a given pattern of cells | Only the task decision | **Policy** |
| Report a job as failed when a camera sees the wrong part orientation, then continue | Orientation evidence, access to it when the job is judged, and permission to continue after a failure | **Adapter, Framework and skeleton** (analyzed, not implemented) |
| Confirm that the object in the cell is the very part that was placed | Any observation that tells the part from another object | **A new source of evidence.** A station that keeps foreign objects out only replaces the requirement with an assumption. |

The papers apply this analysis to 23 selected requirements. Seven can be met by policy, parameters or behavior that is already supported. Fifteen cannot, and one sensor replacement is counted separately. These numbers describe what the existing mechanisms cover; they are not a success rate of the platform. The value of the analysis is that it names the missing capability and the affected layer. So far it is a retrospective evaluation: of the seven, two match only conditionally and one is only a prediction.

The number of changed lines does not show how much to test again. One short section of network code that locked interrupts for 31–62 µs, longer than the 25 µs motion pulse tick, made some jobs fail on a research image once network commands reached 30 per second (Paper A, §7.5). Paper B, §11, proposes a rule for choosing what to re-verify, but the available data cannot yet confirm it.

## Execution integrity

One job passes through the layers in this order:

```mermaid
sequenceDiagram
    participant P as Application
    participant F as Framework
    participant J as Journal (durable memory)
    participant D as Adapter
    participant R as Robot devices
    P->>F: job plan
    loop Each step: Pick, Transfer, Place
        F->>J: 1. record the intent
        J-->>F: 2. read back and compare
        F->>D: 3. authorize the action
        D->>R: device commands
        R-->>D: sensor samples
        D-->>F: 4. evidence with sampling time
        F->>F: 5. determine the outcome
        F->>J: 6. durably record the outcome before the next step
    end
    F-->>P: outcomes of the steps
    P->>F: judgment of the task
    F->>J: durably record the job result
    F-->>P: job closed
    Note over F,D: After a restart, an action that may have happened<br/>is recorded as unknown and is not repeated
```

Device access goes through the Zephyr drivers, except pulse generation, pressure reading and screen output, which the Adapter performs by direct access to the chip peripherals.

Three rules govern this sequence:

- **Intent comes first.** No action starts until its intent has been written to durable memory and read back.
- **Evidence must be recent enough.** A sensor sample counts only if it was taken after its reference time within the same step. An old reading cannot confirm a new action.
- **Uncertainty is kept.** If the controller restarts and cannot know whether an action has happened, it records the action as unknown and does not repeat it. New work is accepted only after the journal has been reconciled.

These guarantees are conditional. Paper A, §6.3, lists the assumptions, for example a valid application and a journal that keeps a page once it has been read back. The rules have been checked only in part on the board; the evidence rule has been checked directly only on a computer.

## Real-time behavior

A common question is how much CPU an application uses. Paper A, §7, shows why one percentage cannot answer whether the robot stays on time. In this calculated example, two applications both use 30 % of the CPU and run at a higher priority than motion preparation, which is allowed 60 ms:

| Application runs for | CPU use | Motion data ready after | Within 60 ms? |
|---|---|---|---|
| 3 ms every 10 ms | 30 % | 34.2 ms | Yes |
| 60 ms every 200 ms | 30 % | 82.2 ms | **No** |

The difference is the longest interval in which the application holds the CPU without a break. Priority order matters as well: if motion preparation ranks above the application, this direct delay disappears, but a command read by the application may then have to wait for the preparation to finish.

Changes also combine in ways that separate tests do not reveal. In another calculated example, a longer motion and a longer computation each meet the 60 ms limit, at 34.2 ms and 57.8 ms. Together they need 74.2 ms.

RobotOS 1.0 therefore treats processor time, uninterrupted computation, priority order, interrupt locking, memory, buses and queues as separate budgets. For each one, the paper states whether it is enforced, only observed or not yet limited. The examples above are model values based on average computation times, not proven time bounds.

## When a successful operation is not a successful task

A robot releases a part above a destination cell, and the cell sensor detects an object. Can the controller conclude that the intended part is in the cell?

In a constructed HIL test, the original part stayed stuck to the suction cup while a foreign object entered the cell. The cell sensor saw an object, the evidence satisfied the rule, and the firmware reported success in **48 of 48 jobs**. The software followed its rule each time, and each time the conclusion about the part was wrong.

![Inference diagram for placing a part. Sensor evidence that the software can check, together with two assumptions it cannot see, a correct cell sensor and no foreign object, implies that the part is in the cell. In the measured case, a foreign object enters after the release command and before the part: the evidence is satisfied but the assumption is false, so the firmware reports success although the part is not in the cell.](assets/Physical_Observability.png)

*What the software can check, what it must assume and what it may then conclude when placing a part. The highlighted row shows a related case, in which the foreign object enters after the release command and before the part (Paper B, Figure 6).*

When two different physical situations produce the same sensor readings, no rule that uses only those readings can tell them apart. Paper B proves this limit under stated assumptions. The remedy is then a new observation, a different action sequence or a station that excludes the disturbance. One candidate, a second suction test after lifting, separates a part that is stuck and seals the cup in computer tests, but it has not been measured on the HIL system.

## Verification strategy

Different verification environments offer different degrees of control, repeatability and observability. RobotOS 1.0 assigns each verification question to an environment suited to answering it.

![Table of four test environments. The computer confirms functional logic, the real microcontroller confirms firmware timing, the HIL test system confirms interaction with the plant model, and the real station, which is not in the data of this release, confirms quantities of the mechanism.](assets/Verification_Strategy.png)

*The fourth environment, the real station, is not part of the data in this release (Paper B, Figure 18).*

The figure lists the real microcontroller separately, because timing can also be measured without the simulated robot. In short:

- **Computer tests** cover many scenarios and repeat exactly. Some call a policy directly. Only those that run the product code in a closed loop with a simulated mechanism are called software-in-the-loop (SIL). None of them measures real time.
- **HIL tests** run the firmware on the real control board, with a real journal memory chip and real signal pins. Drivers, motors, arm, vacuum, parts and sensors are simulated by a second board. The mechanical model, which would show vibration and lost steps, was off in the runs behind the main results.
- **A complete physical robot** is the only place to confirm physical behavior. Its data are planned for the Beta release.

Simulation makes it possible to inject faults at controlled moments, repeat scenarios and observe the modeled state of the part independently of the firmware. That independent view is what makes the 48 false successes visible. The checking tools were tested too: in computer tests with 19 faults planted in the product code, the checker detected 18, and a second safeguard in the Framework stopped the other one. The team chose these faults itself, so the ratio is not a general detection rate (Paper A, §8.3).

For a laboratory with limited equipment, this suggests an order of work: look for logic faults on a computer, use a real controller for timing, and use a physical robot for the questions that only it can answer. Of nine real faults that the project's earlier tests had missed, five could have been caught on a computer with the right test case, and four needed the real chip (Paper B, §10.3).

## Key experimental evidence

**How to read the tables.** The *journal* is the durable record of intents and results. *Research images* are earlier experimental builds; the *first release candidate* and the *acceptance candidate* are two later ones. Each result holds only for the image named in its row. The *baselines* are two firmware versions written directly on Zephyr by an engineering team and a student team. Their requirements were derived from the behavior of RobotOS 1.0, so they are not independent solutions and do not represent all firmware written directly on Zephyr.

### Integrity and recovery

| Question | Observed result | Conditions | Source |
|---|---|---|---|
| Was the intent recorded before every action? | Yes, in 4,001 of 4,001 checked actions. | HIL, 36 runs, first release candidate | A, §10.1 |
| Does this order survive a change of application? | No violation in any combination that was run. | HIL, acceptance candidate with measurement code. Four applications, two of them written to create adverse conditions. Not every combination was run. | A, §10.6 |
| What happened when the journal could not be written for 18 s? | RobotOS 1.0 stopped and reported 0 jobs as passed. The engineering team's baseline reported 5 jobs as passed without a record in each run. | HIL, research images, 6 runs on each side. The student team's baseline was not run. The baseline requirements did not specify this case. | A, §10.3 |
| Was an interrupted job reported as passed after a real power cut? | No, none of the 11 interrupted jobs. | Control board with simulated robot, 12 manual power cuts, acceptance candidate with test code. Judged from logs and, when available, memory chip images. Only one trial met the original criterion of the automatic checker, which still rated it invalid because one part feed was missing. | A, §10.4 |
| Did accepted jobs survive simulated power cuts? | Yes, every accepted job still within the journal region could be read back. | Computer, 310 single cuts and 474 pairs. Assumes that a power loss corrupts only the page being written. | A, §8.3, 10.4 |
| Are the START and STOP command rules correct? | 8 of 12 configurations have no violation. In the other 4, a command can be handled wrongly: the sender breaks the command identifier rules, or an old-style STOP or a standby command names no run. | Exhaustive exploration of a separate model, 8,981,241 states | A, §8.3; Suppl. A, S2.16 |
| Can the software report success when the task failed? | Yes, in 48 of 48 jobs. | HIL, first release candidate. Constructed case: stuck part, with a foreign object entering 10–140 ms after the release command. Not measured on the acceptance candidate. | A, §10.5 |

### Timing

All values are observations on the HIL system, not bounds.

| Question | Observed result | Conditions | Source |
|---|---|---|---|
| How soon was the driver disabled after an alarm while the application occupied the CPU? | RobotOS 1.0: 0.75–3.17 ms and 1.14–3.11 ms. Engineering team's baseline: 1,018 ms. Student team's baseline: at most about 1.0 ms. | Research image, then a test image of the acceptance candidate; 32 trials on each. One trial per baseline. Computation set to 2 s, or 1.9 s on the acceptance candidate. Only in the engineering team's firmware does the stop decision share a thread with this load; without it, that firmware reacts within about 1 ms. | A, §8.4, 9.2 |
| Was a network STOP command answered within 200 ms while the application occupied the CPU? | Not always. With an uninterrupted computation of 190 ms, 2 of 10 trials exceeded 200 ms, and every trial did from 230 ms on. If the application thread hangs indefinitely, the command is not answered. | Test image of the acceptance candidate | A, §9.2, 11.4 |
| Does an unchanged job time mean that internal timing is preserved? | No. As the application load rose from 0 to about 42 % CPU, the median job time changed by at most 1.9 %. The longest control-loop interval stayed at 2.01 ms in RobotOS 1.0 but rose from 4.06 to 16.05 ms in the engineering team's baseline. | Research images, one run per firmware configuration, medians. In the baseline, the test load shares a thread with the control loop; a separate thread was not measured under this load. | A, §9.2 |

### Performance and cost

| Question | Observed result | Conditions | Source |
|---|---|---|---|
| Can the effect of a software change be predicted? | Partly. Two optimizations shortened a job by 109.5 ms (6.0 %), within the 82–110 ms predicted before the measurement. One of them alone exceeded its predicted range by 3.5 ms. | HIL, first release candidate, light query load. Both are ordinary techniques and are disabled for the physical robot, because they shorten pauses that the mechanism may need. | A, §9.3, 7.6 |
| What does the architecture cost? | Each job takes 307–356 ms longer, and the code is 5.1–5.8 times as large. | Research image, against the two baselines, which have a narrower feature scope. Not all of the time difference is caused by the architecture. | A, §9.5, 11.1 |
| Is every change easier on RobotOS 1.0? | No. Adding a new type of device fault touched 17 files, compared with 7 in the student team's baseline. In all three changes tried, the work took longer on RobotOS 1.0. | Computer, one implementation on each side, code older than the first release candidate | A, §10.8; B, §11.1 |

These numbers hold only for the stated conditions, and they are not failure probabilities. Together, they support the ordering rules within the tested scope, show where timing depends on configuration, and show that correct software execution alone does not establish a correct physical result.

## Scope, limitations and trade-offs

- **Hardware and task:** all board results come from one single-core STM32F407 microcontroller running Zephyr 3.6.0 and one task family, pick and place with a simulated Delta robot.
- **No physical robot data yet:** this release does not include measurements on a fully assembled robot.
- **Not an accepted product version:** neither of the two measured release candidates has passed acceptance or been released.
- **No proven timing bound:** the timing results are measurements, not a proven worst-case execution time.
- **Not a safety function:** the software reactions have not been assessed against a safety standard. A physical robot needs an independent circuit that cuts motor power.
- **Physical results are not guaranteed:** the contract covers the order of recording, action and conclusion. A correct physical result also depends on the sensors and the environment. If power is lost while the robot holds a part, the part drops.
- **Integrity costs availability:** the robot stops when the journal cannot be written.
- **Journal memory wears out:** at 8 hours a day and one job every 1.87 s, the current chip reaches its guaranteed write endurance after about 0.9 years (calculated). Longer use needs a different memory type, fewer writes per job or a larger chip.
- **No memory isolation:** an application that writes to a wrong memory address can still break the guarantees.
- **No external confirmation yet:** the same team wrote the platform, the applications and the checking tools, with the support of AI coding tools. The requirement classification was evaluated retrospectively, and nobody outside the team has tried the method or reproduced the results.

For a project with a single application and no plan to extend it, or with tasks that often need new kinds of motion or evidence, firmware written directly on Zephyr may be the better choice. Paper A, §11.6, and Paper B, §12.3, describe these cases.

## Research documents

| Document | Question it answers | Pages |
|---|---|---|
| [Reading Guide](documents/RobotOS_1.0_Reading_Guide_en.pdf) | Which section answers my question? | 2 |
| [Paper A](documents/RobotOS_1.0_Paper_A_en.pdf): *RobotOS 1.0: Architecture and Programming Model for Robot Software on Microcontrollers* | How is robot software organized so that a new application does not break the execution properties, and at what cost? | 138 |
| [Supplementary Material A](documents/RobotOS_1.0_Supplementary_A_en.pdf) | How were the results of Paper A measured, modeled and checked? | 38 |
| [Paper B](documents/RobotOS_1.0_Paper_B_en.pdf): *Task-Level Robot Programming: A Method for Developing and Verifying Applications Based on an Execution Contract* | How is a task requirement analyzed, implemented and verified on that architecture? | 111 |
| [Supplementary Material B](documents/RobotOS_1.0_Supplementary_B_en.pdf) | What is the detailed basis of the models and classifications in Paper B? | 17 |

## Release roadmap

| Release | Planned date | Scope |
|---|---|---|
| **Research Release** (this repository) | 2026-12-31 | Two papers, supplementary materials and a reading guide |
| **Alpha** | 2027-01-08 to 2027-01-09 | Source code, SDK and some components of the experimental environment, for independent checking. Rebuilding the entire HIL test system is outside the scope. The source code will be published in a separate repository, linked from this page. |
| **Beta** | 2027-01-29 to 2027-01-30 | Verification data from a complete physical robot, including the differences observed from the HIL system, whether or not they confirm the predictions |
| **Stable 1.0** | 2027-02-19 to 2027-02-20 | Release revised according to feedback, with updated verification results |

Dates are planned milestones. "Stable" describes the completeness of the release and is not an industrial safety certification.

A release is named Beta or Stable only when it meets its release conditions, which will be published with the Alpha. If the Beta conditions are not met by the planned date, the physical robot data collected so far will still be published on that date.

## From RobotOS 1.0 to RobotOS NEXT

RobotOS NEXT is the full future architecture of RobotOS. It extends the platform from one microcontroller to a robot system with a Linux computer, AI services and several devices.

Its direction of growth is deliberate. In a common ROS 2 configuration, the joint control loop runs on the Linux computer, and the microcontroller exchanges data with it through micro-ROS (the comparison concerns this configuration, not every robot that uses ROS 2). RobotOS grows from the other end. It starts on the microcontroller, where commands become motion, and extends upward to Linux and AI. In RobotOS NEXT, every motion command, whether it comes from an application, an AI service or ROS 2, must be admitted on the microcontroller before it can reach a motor. ROS 2 connects through a bridge, and the robot can operate without it.

RobotOS 1.0 is the first step, and it determines what can be carried forward and what must be proven again:

| Carried forward from RobotOS 1.0 | Basis today | What RobotOS NEXT must verify |
|---|---|---|
| The microcontroller holds the authority to execute motion | Control-loop timing and alarm reaction measured while the application occupied the CPU | Timing is preserved while Linux runs AI, ROS 2 and communication |
| Intent, action, evidence, conclusion, in this order | Intent before action measured on the HIL system; the evidence rule checked only on a computer | The order holds with several command sources and several devices |
| A job is not published as passed before its result is durable | The 18-second journal fault on the HIL system | Every user of results, including AI planning, sees only durable results |
| A stable interface for submitting jobs, and six contact points with the kernel | The chip-independent part of the Framework runs on Zephyr and on a computer with the application unchanged | An implementation for Linux preserves the real-time meaning |
| A conclusion means only what its evidence supports | The measured limits of the Place step | An AI result enters as evidence with an age, a source and limited authority |

Some parts will be redesigned because RobotOS 1.0 exposed their limits, such as the network STOP command that waits for the application thread. The results of RobotOS 1.0 are not evidence for RobotOS NEXT, which has no measurements yet; they show what has to be measured. Paper A, §12, gives the architecture and the full comparison.

## Invitation to review and contribute

We welcome technical criticism, independent reproduction and research collaboration. These questions would help most:

- **Contracts:** Is there a valid application or a sequence of events that breaks a stated guarantee?
- **Independent verification:** Do the results and their interpretation hold when someone else checks them?
- **Physical model:** Where will a physical robot differ from the simulated one?
- **Timing:** Can the observed values be replaced by proven bounds, or the resource model be refuted?
- **Application method:** Does the classification place requirements correctly when someone outside the team applies it to new ones?
- **Education:** Which parts are usable in a course or laboratory, and what is missing?
- **Portability:** What changes on another microcontroller or another type of robot?

**A well-founded counterexample is a valuable contribution to this project.**

Researchers, engineers, educators and students can [open an issue](https://github.com/optech-viktornguyen/RobotOS_1.0_Research_Release/issues) or write to the author at the address below. Please name the document, section and page you refer to.

## Author and contributors

**Author of both papers:** Nguyễn Tiến Thắng, Optimal Technology Solutions Co., Ltd., viktornguyen@optech.work, [ORCID 0009-0005-6865-9113](https://orcid.org/0009-0005-6865-9113)

| Contributor | Contribution | Paper |
|---|---|---|
| Phạm Xuân Tiên | Technical feedback on electronics | A |
| Phan Anh Khải | Technical feedback on mechanical design | A |
| Nguyễn Dương Minh Tâm Đạt | Feedback on mathematical aspects | A and B |
| Nguyễn Tiến Dũng | Feedback on simulation methods | A and B |
| Nguyễn Đình Quốc | Data testing and baseline firmware programming | A |
| Nguyễn Thanh Hoàng | Testing on RobotOS 1.0 | A |

## Citation and license

The "Cite this repository" button gives the citation of Paper A. The entry for Paper B is in the references of [CITATION.cff](CITATION.cff).

Both papers are archived on Zenodo together with their supplementary material:

- **Paper A and Supplementary Material A:** [doi:10.5281/zenodo.25787694](https://doi.org/10.5281/zenodo.25787694)
- **Paper B and Supplementary Material B:** [doi:10.5281/zenodo.25786907](https://doi.org/10.5281/zenodo.25786907)

The documents and figures are released under the [Creative Commons Attribution 4.0 International](LICENSE) (CC BY 4.0) license. The source code, the raw data and the checking scripts are not part of this release.

The links in the Reading Guide open the other PDF files when all five are kept in one folder under their original names and the PDF viewer supports links between files. To check the downloaded files, run `sha256sum -c SHA256SUMS` in the root folder.
