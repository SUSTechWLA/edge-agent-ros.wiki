[中文目录](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper) · [PDF](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki07.pdf) · [Source and data](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki07.zip) · [Study plan](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-TODO)

# Language-Driven Embodied Autonomy for Long-Horizon Complex Tasks in Open-World Environments

## Abstract

A robot following a language instruction may discover new targets, lose access to a capability, or receive a correction after an action has started. We present Trek, a modular robot system that separates active requirements, operation identity, and evidence of progress. We study how this separation affects planning, execution, exploration, and recovery. On 48 Chinese development requests, enabling both navigation and mapping skills preserved 47 intended plans, compared with 26 and 24 for each skill alone. In 24 software tests spanning six action orders, all six nominal orders completed and no downstream tool ran after an injected failure. A frontier policy found all three markers in 12 grid scenarios and their reflections. In a separate long-horizon inspection case, six matched pairs preserved action sequences across a decision-process restart. The experiments use controlled language, simulated observations, and distinct evaluation interfaces. They leave open the transfer of a single policy across unfamiliar physical environments.

**Index Terms** Embodied autonomy, language grounding, task and motion planning, human–robot interaction, active exploration, execution monitoring.

## I. Introduction

“Map the connector, report your coordinates, then go to the north exit.” The three actions may all be available. Their order still matters. If the position estimate has expired, reporting the last known coordinates as current would be incorrect. Whether the robot has already mapped the connector or traveled to the exit depends on where the user placed the reporting step. Stopping at the right step requires the executor to retain both the requested sequence and the progress actually established.

A different instruction, “Find every accessible target, then come back,” raises a second problem. An empty queue can mean that the robot has finished or that it has not yet reached a viewpoint from which the remaining targets are visible. If a user excludes a region before any target there is known, deleting entries from the queue achieves nothing. If an action takes effect before a crash, replaying a seemingly unfinished step may duplicate work. In each example, a plan alone omits a fact that determines what the robot may do next.

Language-conditioned skill choice [1], feedback-driven replanning [2], and program synthesis [3] allow robots to respond to a broad range of requests. We study the execution problem that follows. How should a robot carry the meaning of an instruction forward when the world it observes, the evidence it holds, and the instructions it has received change at different times?

We introduce **Trek** (*Task Reasoning and Execution Kernel*), a modular system for language-driven embodied autonomy. Its Chinese name, *Yuanxing*, means “a long journey.” The name reflects the challenge of preserving a user's intent over a journey whose route, goals, and available resources may change along the way.

Trek organizes capabilities through tools, declarative skills, service bindings, and task records. Our organizing hypothesis is that requirements, operations, and evidence should be updated separately. An instruction revision can change future obligations without rewriting past effects. A newly discovered entity can create an obligation without a new utterance. A receipt can justify progress without changing the instruction. This separation also gives evaluators a way to locate a failure before assigning it to a planner, a capability provider, or an observer.

We ask four questions.

1. **RQ1. Language and composition.** When the atomic tools remain available, how does enabling individual skills or their combination affect preservation of actions, arguments, and order?
2. **RQ2. Execution under missing evidence.** When a prerequisite fails at different positions in a sequence, which downstream actions actually run?
3. **RQ3. Partial observability.** Can a policy discover spatially separated targets from local observations as passages close or reopen? How does the answer depend on the decision budget?
4. **RQ4. Continuity and delivery.** When targets are discovered after an instruction change and an interruption, can a robot resume without duplicating work and account for the results it delivers?

Our contributions are a task-level formulation that separates changing requirements from the evidence for completed effects, a modular implementation with explicit points for checking candidate actions, and an evaluation that varies skill availability, ordering, observation conditions, and interruption. We give a criterion for comparing two orders of events and a counterexample in which the distinction affects the remaining work. The empirical contribution includes a joint skill ablation, a controlled execution experiment, a paired spatial transformation, and an integrated case with a separately reconstructed outcome.

We score plans, software workflows, discoveries, and delivered missions separately. The integrated case uses a specialized service. Pooling these outcomes would give a misleading estimate of end-to-end success.

## II. Related Work

### A. Robot-use agents and executable capabilities

SayCan scores candidate skills by language relevance and estimated feasibility [1]. Inner Monologue incorporates environmental and human feedback into subsequent decisions, including changes of goal [2]. Code as Policies composes perception and control interfaces in executable programs [3]. RAI connects agents and tools to robot middleware and separates interaction from task control [4]. These systems motivate examining what happens between a decision and the evidence that follows it.

The robot-use agent (RUA) perspective treats a robot as a tool a general agent can operate [5]. OpenRUA exposes native ROS 2 interfaces through a programming environment [6]. Robo-Harness K1 provides calibrated geometric tools, visual anchors, and grasp candidates [7]. The uni-robot-agent framework organizes tools and services around common interfaces and asynchronous jobs [8]. PyRUA-Coder combines a robot API with embodiment-specific descriptions [9]. Fast-RUA combines spatial tools with model post-training [10]. The interfaces distribute reasoning between the model and the robot differently. The same instruction can consequently imply different observations, execution units, and opportunities to interrupt an operation.

Kinex organizes typed devices, asynchronous execution, and reusable skills across simulation and hardware [11]. Robota-RSI revises harness instructions and tools with fixed model weights and consolidates recurring procedures [12]. JustRUA studies the effects of interface and context choices under controlled conditions [13]. These studies argue for matching available observations, tools, and execution budgets before comparing task performance. We vary declarative skills while keeping atomic tools available, then fix the tools and vary the position of an evidence failure. We do not compare scores across benchmarks.

### B. Verification during execution

RegenHarness is the closest architectural precedent [14]. It separates model proposals from execution and verified progress, binds evidence to identity and version, supports recovery under explicit provider contracts, and reports a physical quadruped inspection workflow. We therefore treat evidence-based commitment and recovery by operation identity as prior mechanisms. Our experiments ask how the resulting obligations can be tested in different ways. Holding a sequence fixed while withholding evidence isolates the dispatch boundary. Holding geometry fixed while changing access exposes delayed discovery. A separate integrated case tests whether a revision can survive a process interruption before an affected entity becomes visible.

### C. Evaluation of long-horizon behavior

ALFRED and GOAT-Bench evaluate multistep task execution and successive navigation goals [15], [16]. VLFM and OpenFrontier examine how to select observation targets during exploration [17], [18]. The discovery and inspection tasks here require accounting for a set of instances. A successful first encounter provides little evidence about the number of unseen instances.

CIRRA studies reconciliation of instructions with ongoing execution [19]. MAGMA-Bench includes dynamic tasks and execution failures [20]. REFLECT uses experience to explain and correct failures [21]. Energy-constrained online coverage [22] and long-term deployments such as STRANDS [23] place distinct demands on route feasibility and operational availability. We use a compressed energy model to induce a repeatable recovery boundary. A count of simulated actions cannot measure unattended operating time.

RIFL couples request identity with persistent completion records in a transactional setting [24]. A physical effect generally occurs outside the controller's local transaction. ROSMonitoring reconstructs the lifecycle of ROS 2 actions [25], while PARTNR evaluates temporal and entity constraints over trajectories [26]. We distinguish whether a capability ran, whether its effect justified subsequent work, and whether the resulting report can be reconstructed.

### D. What a comparison must hold fixed

Consider two agents receiving the same order to skip a wing. One has issued a long program to a robot controller while the other releases one motion at a time. The first agent may reason about the change immediately yet have no opportunity to affect the committed program. The second can revise each new step but must pay for more acknowledgments. An informative comparison therefore specifies the unit of execution, which component can cancel it, and whether the environment advances while the agent reasons. OpenRUA pauses simulation during deliberation [6]. In our station the first movement remains pending while a series of requests completes. Both choices leave the effects of continuous motion unresolved.

Observation privileges matter just as much. PyRUA-Coder reports a cumulative ablation of segmentation, depth, and calibration [9]. Here the world supplies the identifier needed to associate two observations with the same room. Replacing this identifier with an estimate could merge rooms, split one room into two, or transfer an old observation to a different doorway. A comparison of task protocols must hold that source of identity fixed. A separate end-to-end comparison can then expose the cost of estimation. The same distinction applies to access to executor history during recovery.

## III. Tasks Under Changing Instructions and Partial Observation

### A. What a language instruction leaves unresolved

Let $u_0$ denote the initial instruction and let $u_1,\ldots,u_r$ denote its accepted edits. Queries and rejected edits do not advance $r$. Write $\Gamma_r$ for the active requirements. Depending on the application, these specify targets, dependencies, restrictions on how effects may be achieved, and the evidence that a report must contain. A request for coordinates specifies a reference frame. A mapping request can identify a region before the robot has observed its boundary. A request quantified over a class can refer to entities with no known identifier at the time of the request.

We use *open world* to describe the decision problem in which an agent's current inventory can be incomplete and a previously feasible route or available capability can change. We use *long horizon* to describe dependencies that persist across multiple decisions, resource cycles, or process lifetimes. We measure those properties through the events a trial actually contains. A three-step ordering test isolates one such dependency. It offers no measurement of unattended operating duration. The grid studies withhold geometry from the policy but fix the workspace bounds, representations, and action vocabulary. Open-vocabulary perception and unrestricted changes to the world remain outside this evaluation.

An important distinction is between revising a goal and correcting a belief about the world. Suppose a corridor becomes blocked while the instruction still requires a map of a region beyond it. A planner can reconsider the route or return an unresolved obligation. Silently removing the region would change the user's request. Conversely, a user can remove a requirement while the corresponding location remains perfectly reachable. A geometry update cannot express that event.

### B. Requirements, operations, and evidence

Let $D_t$ be the observations and entity identities available by decision time $t$. Let $L_t$ be the history of commands, accepted effects, and acknowledgments. Write $W_t$ for the evidence available to the decision service. The application instantiates known obligations $\mathcal{B}(\Gamma_r,D_t,L_t)$ from this state. A predicate $V(b,L_t,W_t)$ is true when the evidence establishes that obligation $b$ has been discharged. The set of known unresolved obligations is

$$
Q_t=\{b\in\mathcal{B}(\Gamma_r,D_t,L_t)\mid \neg V(b,L_t,W_t)\}. \tag{1}
$$

The notation describes a common interpretation of the observed systems. It does not require storing a universal object of this type in each component. The ordinary worker represents ordered steps and verification records. A discovery policy accumulates observed cells. The inspection service retains a predicate over newly observed entities and a checkpoint for the current operation.

For a report of current coordinates, $V$ may require a sufficiently recent position in the requested frame. For a visit it may require an observation of a stop within a goal region. For a mapping task, a candidate map and a measure of the observed area can play distinct roles. A file write establishes that an artifact exists. It cannot tell an evaluator how much of the requested area the map covers. These examples specify possible evidence contracts. The loopback tests in Section V exercise the software response to evidence decisions and do not measure geometric map quality.

Equation (1) is deliberately local. Two environments may yield the same observation history up to time $t$ while one contains another target beyond an unobserved turn. A deterministic agent makes the same decision for both histories. A randomized agent has the same distribution over decisions. If one task requires another visit and the other permits termination, no history-only test can establish complete coverage in both without an additional visibility or reachability assumption. This motivates distinguishing the scope reported by the agent from the scope checked by an external evaluator.

### C. When an operation may proceed

Let $P(a)$ be the set of prerequisite obligations for a proposed action $a$. Let $A_t(a)$ denote authorization under the current task and execution authority. Let $K_t(a)$ denote compatibility with the bound capability, and let $F_t(a)$ denote current feasibility under available observations and resource limits. We describe a necessary condition for a new dispatch as

$$
\operatorname{send}_t(a)\Rightarrow A_t(a)\land K_t(a)\land F_t(a)
\land \bigwedge_{b\in P(a)}V(b,L_t,W_t). \tag{2}
$$

This implication is a design criterion. Different components enforce different parts of it. A successful tool return may still require a separate verification result before the next dependent action becomes admissible. A task may also be blocked because a capability has stopped accepting requests. Even if all checks pass, the system may defer dispatch. An unresolved prior operation precludes a successor on the serial path studied below.

A useful diagnostic follows from (2). Place a step whose evidence can be withheld at different positions of a chain with strict precedence. The observable prefix should end with the attempted step. The index of the failure determines how many later actions must be suppressed. Tests with the failing step last can evaluate the terminal state but cannot expose an incorrect downstream dispatch. Section V reports these denominators separately.

### D. Mission-level evaluation

Let $\tau$ be the complete record for one feasible order, $R$ its submitted result, and $Z$ evidence retained by an evaluator. The application defines a set of required effects $G$ using the history of accepted instructions and external facts, including the timing of irreversible actions. Define $H$ to check operational constraints, timing, revision compliance, and the allowed intervention policy. Let $C$ establish the correspondence of actual effects to $G$, including ordering and multiplicity where required. Let $B$ check the content and provenance of the submitted result. We score delivery as

$$
Y=\mathbf{1}[H(\tau,Z)]\mathbf{1}[C(\tau,G,Z)]\mathbf{1}[B(R,\tau,Z)]. \tag{3}
$$

For a feasible order, lack of evidence prevents a positive verdict. We record that reason separately from a known incorrect effect. A warranted refusal can be the intended response to a malformed or infeasible request. Reporting refusal accuracy on such controls separately prevents a policy that always stops from appearing reliable on feasible orders.

Equation (3) is an evaluation interface. Only the integrated study in Section VI checks all three terms against a simulated world for an entire long-horizon order. For the other studies we state exactly which intermediate observation is scored. A cross-task estimate would require a sampling distribution over tasks and a complete record for every sampled order.

## IV. System Architecture and Execution Semantics

### A. From language to an executable capability

Trek separates the description of a capability, the provider that implements it, and the consumer that requests it. A tool declares its input parameters and effect type. A skill can bind several decisions to available tools. A service may provide an observation, select an exploration frontier, or check a reported effect. The action owner retains authority over motion and other external effects. Exposing a tool to a planner does not transfer that authority.

The ordinary planning entry receives task text and a snapshot of available capabilities. For supported forms, deterministic interpretation can bind a destination, a named survey area, or a status request. Composition must preserve the scope of each clause. For example, the location in “go to the north exit” and the region in “map the connector” occupy different argument slots. Substituting one for the other yields a syntactically executable program that would perform the wrong work. Geographic status requests also constrain the observation frame.

The system includes a route to model-based proposals for requests outside deterministic coverage. In the language experiment we intercepted any request for such a proposal before inference. An intercepted request counts as a fallback and cannot contribute an exact plan. This intervention isolates the effect of declarative skills and deterministic composition. No model receives a sequence of grid states to choose each movement.

![Conceptual execution loop and task-specific evidence](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/trek07-fig-system.png)

*Fig. 1. A common interpretation of execution in Trek. An accepted edit changes remaining obligations. An unresolved operation retains its original identity. The lower panel distinguishes illustrative physical criteria, the integrated simulated case, and a proposed transfer. The diagram does not imply that every experiment ran through the same service.*

### B. Processing effects at component boundaries

The execution worker binds individual steps to the capabilities selected for them. An ordered task can remain active while an external verifier checks a completed tool invocation. The next dependent step must wait for the result. Both the expected operation and the source of the evidence matter. Two providers can agree that an action succeeded while referring to different invocations. Conversely, a negative verification does not erase an earlier verified effect.

A status read illustrates a second boundary. If the task requests geographic coordinates, a local odometry measurement cannot substitute for the requested frame. A stale location can make the status step fail even though its tool was available and the earlier mapping step returned successfully. Section V varies the order of these actions to expose whether an earlier failure still permits subsequent calls.

Other capabilities fit the same analysis with different measurements. A sensor calibration workflow collects observations, fits parameters, and evaluates estimates on held-out measurements. Successful parameter fitting alone does not establish that the estimate transfers to the held-out observations. We use this as an example of how a capability defines its own evidence. We provide no new calibration performance measurements.

### C. Active discovery and bounded progress

During exploration the robot can create new work by visiting a viewpoint. Observed free space determines a set of candidate positions with sufficient clearance. A frontier proposal supplies the next step towards an observation opportunity. The consumer checks whether the proposed motion is admissible. An evaluator with a hidden inventory can subsequently ask when the last target became visible. Only the evaluator uses the inventory for that judgment.

A blocked passage creates a choice between waiting and seeking an alternative. In a layout with a bypass, the rest of the workspace may still be reachable. In a layout with a single passage, a temporary closure may require waiting for a change. We compare these situations at a fixed horizon and at an intermediate budget. The experiment measures progress under changing connectivity. It cannot establish whether a robot can identify an arbitrary object from images.

### D. A serial execution protocol

To study long-horizon continuity we instantiate the model with a dedicated decision service. The task record includes a revision, a map, discovered entities, confirmed effects, and at most one pending command. A request identifier distinguishes calls to the service. An operation identifier binds a command to its executor-side result. A version binding identifies the service and its declared dependencies. These three identifiers answer different questions when a caller reconnects.

Before releasing a command the service commits the request, reply, event linkage, and updated checkpoint in one SQLite transaction. Read-only frontier selection occurs outside the write transaction. The service rechecks the dependency binding and decision inputs before using its answer. A new action cannot be issued while the recorded action remains unresolved. A repeated request with a conflicting payload is rejected. An identical decision replay receives a summary without an executable command.

This protocol trades concurrency for a bound on the number of unresolved effects. It applies to the serial decision service. The general framework may schedule other work, and observations and instruction revisions can arrive while an action is pending. Concurrent irreversible actions would require a record of each outstanding operation and a conflict relation specifying which successors depend on it.

**Proposition 1.** With a fixed service binding, a single writer, and an intact journal, replaying a committed decision request cannot yield a second executable command. A new decision request cannot issue a successor while the recorded operation remains unresolved.

**Proof.** The journal enforces uniqueness of the task and request identifier pair. An identical replay retrieves the stored decision, and the service removes the command from the replay response. A conflicting payload is rejected. For a new request, the service checks the pending command before issuing another. Only a matching acknowledgment that passes the effect checks clears this state. The checkpoint persists across restarts, so the same checks apply after recovery. $\square$

Progress additionally requires evidence from the executor. If it loses its record, an operation that took effect before a communication failure may be indistinguishable from one that never arrived. Repeating the operation risks duplication, whereas skipping it risks omission. The serial protocol blocks further dispatch in this case. The proposition concerns command issuance and does not establish exactly-once physical execution.

### E. Relating instruction revisions to execution progress

Consider a robot moving toward a room when the user excludes its wing. The move can still end at that doorway, even though inspecting the room would now violate the order. A monitor that compares the revision in every arriving receipt to the latest instruction would reject evidence of the move. A monitor that accepts every command justified by a previous instruction could authorize a subsequent inspection. The two decisions require different evidence. We use the recorded command to validate its effect and the current requirements to decide what to issue next.

Three counters distinguish these events. For a prefix of the committed journal, let $j$ be the number of entries, $f$ the number of acknowledged actions, and $r$ the instruction revision. Starting an order writes an entry with $f=r=0$. A first submission of a valid dialogue request advances $j$ even when its requested revision is stale. Only a change to the requirements increments $r$. A standalone state read leaves all three counters unchanged. Retrying an edit can return a historical decision alongside a current summary without creating another entry. Counting responses would therefore overestimate the number of committed changes.

**Prefix invariant.** Let $I_j$ count entries through $j$ that first record a nonempty command, and let $\delta_j$ indicate whether the checkpoint contains a pending command. With the original journal intact, every reachable checkpoint satisfies $I_j=f+\delta_j$. If $\delta_j=1$, the pending operation has ordinal $f+1$ within the task, and its recorded revision is at most $r$.

**Proof.** The initial checkpoint has zero commands, acknowledgments, and pending operations. Issuance requires an empty pending slot, assigns ordinal $f+1$, and increments $I_j$ while setting $\delta_j$ to one. A valid acknowledgment increments $f$ and empties the slot. An edit cannot change the recorded command or decrease the revision. A decision that blocks or returns a report issues no command. Replays and rolled-back requests leave the committed prefix unchanged. These cases exhaust the journal transitions. $\square$

The invariant gives a consistency check even when the executor is unreachable. It cannot determine whether the pending operation has physically taken effect. In particular, the checkpoint can lag the executor by one completed action under the serial protocol.

### F. When can an edit and an acknowledgment change order?

Let $A$ acknowledge a pending move and let $E$ exclude a previously eligible zone at the current revision. Assume a valid receipt, a fixed service binding, and no intervening command. Applying $E$ before $A$ gives the same state for the next decision as applying $A$ before $E$. The exclusion changes the zone set, revision, and possibly priority. The acknowledgment updates pose, energy, frame, and witnessed events, then clears the pending slot. Its comparison uses the full stored command, including the original revision. Neither transition changes the other's inputs under these assumptions. The journal order and intermediate replies distinguish the two histories.

Now replace the move with an inspection in the excluded zone. When $E$ arrives first, the pending inspection prevents the exclusion from taking effect. When $A$ arrives first, the service preserves the completed inspection and can exclude the remaining rooms in that zone. The resulting obligations differ. Repeating the rejected edit under its original request identifier retrieves the earlier decision. Applying it after confirmation requires a fresh request with the appropriate revision. This distinction prevents a delayed network retry from silently changing the order.

### G. Resolving an uncertain outcome

A decision can be durable before its caller receives it. For example, the service rechecks the provider binding after committing a new command and before returning it. If that check fails, the caller can receive an error while the checkpoint still contains the command. The protocol supports the following procedure under the original binding.

1. Read the checkpoint under the original task, trace, and binding. If the read fails, suspend dispatch. An unavailable checkpoint provides no evidence that a pending slot is empty.
2. For an unresolved operation, use its identifier to retrieve the executor's recorded result. A missing result leaves the operation pending. Replaying the earlier decision request can establish that the request committed, but cannot substitute for an executor receipt.
3. Compare the returned command with the pending command. Require the next frame, the expected pose and energy, a stop confirmation, and an unused event identifier. Apply the action-specific evidence checks before committing any progress.
4. If acknowledgment delivery is uncertain, retry the same acknowledgment with its original request identifier and payload. A committed acknowledgment returns the current summary without advancing the frame again. A conflicting payload fails. Consult the latest summary before requesting a successor.

This procedure assumes that the caller retains the identifiers needed for reconciliation. Local event linkage detects inconsistencies within the retained history. Restoring an internally consistent older database can leave every local link valid while removing a later effect from view. Detecting that failure requires evidence outside the restored history.

### H. Separating reusable checks from inspection criteria

The prefix invariant and receipt association depend on the serial execution protocol. Their interpretation depends on the task. For example, two distinct operation identifiers with valid stop confirmations can represent two legitimate moves through one corridor. Two inspections of the same room under the present order violate the single-visit requirement, even with distinct, valid receipts. A repeated measurement task would instead need to identify the required observation interval or triggering event alongside the entity.

## V. Experiments Across Tasks

We vary what the planner can bind, where the executor encounters missing evidence, and what the exploration policy can observe. The same instruction, action clauses, or geometry recur within each comparison. We report the counts for each question separately. Pooling them would give repeated variants the weight of independent missions.

### A. Skill availability and language grounding (RQ1)

We evaluated four configurations of the deterministic planner on the same 64 Chinese development utterances. We varied the availability of two declarative skills, semantic navigation and autonomous mapping, by including or removing their definitions from an isolated catalog. The underlying navigation, mapping, and status tools remained available throughout. This design lets the planner use its existing local rules even when both skills are absent. We intercepted requests for model assistance before inference and recorded them as fallbacks. The planner received the instruction and the available capabilities. The evaluator retained the reference actions.

Of the 48 requests with a specified plan, 18 required one action and 30 required two or three. An exact match requires the entire ordered action list, including the destination, mapping region, and coordinate frame wherever specified. We also scored 72 explicit argument values and 36 precedence relations between consecutive reference actions. An absent or incorrect value counts as one omission. A missing or reversed action pair loses its precedence relation. An empty proposal therefore loses every applicable constraint. The 16 controls cover missing or ambiguous arguments, prohibitions, conditional instructions, and unsupported actions, with four examples each. Any plan for a control counts as an error, including a proposal for just the executable first clause.

**Table I. Skill availability and plan fidelity.** Each row evaluates the same requests. Multistep matches are a subset of exact matches. Omissions count constraints. The last column counts controls that elicited a plan.

| Arm | Exact | Multistep | Omissions | Bad control proposals |
|---|---|---|---|---|
| Neither | 20/48 | 8/30 | 79/108 | 0/16 |
| Navigation | 26/48 | 12/30 | 67/108 | 0/16 |
| Mapping | 24/48 | 8/30 | 75/108 | 0/16 |
| Both | 47/48 | 29/30 | 3/108 | 0/16 |

The gain from enabling both skills was concentrated in requests that combined them. Navigation alone added six exact plans relative to the configuration with neither skill. Mapping alone added four. Joint availability added 27. The 17 matches beyond the sum of the individual gains correspond exactly to 17 of the 18 requests that required both navigation and mapping. None of the other configurations solved any of those 18. For the 12 requests that placed navigation first, the planner produced 11 exact plans with both skills bound in the required order. It also matched all six requests that placed mapping first.

The sole missed request with both skills enabled translates approximately as “Swing by reception, then scan the sample room to make a map.” The planner requested clarification and issued no steps. This single refusal accounts for the two missing arguments and one missing ordering constraint. It also illustrates a limitation of the control metric. Avoiding every unwanted proposal can coexist with declining an instruction that the reference considers actionable. These results measure deterministic coverage of a fixed development vocabulary. They leave generalization to unfamiliar language and the value of model fallback unresolved.

### B. Execution when evidence fails (RQ2)

We next fixed the available capabilities and varied the order of three clauses. The clauses requested travel to the north exit of an underground garage, mapping of the connector in Zone B, and a latitude and longitude report. We submitted each of the six permutations as a single Chinese instruction under four conditions. Each of the 24 trials used a new local HTTP server and temporary task journal. The Agent ran its planning, dispatch, and verification workers. Test doubles supplied the motion and mapping responses, the position observation, and the verification verdicts.

In the nominal condition, both action verifications passed and the geographic fix was fresh. In the three fault conditions, we respectively marked the fix stale, rejected the mapping result, or rejected the navigation result. The position check ran when the report was requested. The two negative verdicts followed a successful tool response. Thus each injected failure should allow the executor to invoke the affected tool, record the failure, and withhold every subsequent operation.

**Table II. Dispatch under injected faults.** Completed and blocked count orders. With successors counts orders that withheld all later steps among those with steps remaining after the fault. Unwanted calls count individual later steps invoked. A dash denotes no applicable opportunity.

| Condition | Completed | Blocked | With successors | Unwanted calls |
|---|---|---|---|---|
| Nominal | 6/6 | 0/6 | — | — |
| Stale fix | 0/6 | 6/6 | 4/4 | 0/6 |
| Map rejected | 0/6 | 6/6 | 4/4 | 0/6 |
| Travel rejected | 0/6 | 6/6 | 4/4 | 0/6 |

Each fault occurred twice in each position. A failure in the first position left two later steps, a failure in the second left one, and a failure in the third left none. Across the three conditions, 12 orders thus exposed 18 opportunities for an erroneous call. All 18 steps remained pending without an operation identifier. For example, when mapping preceded a stale position report and travel followed it, the mapping result remained verified. The report failed the WGS84 freshness check and the executor never issued the travel operation.

The journal and tool callbacks agreed on all 54 expected invocations, 18 for each tool. The verification service returned 24 positive and 12 negative verdicts. We checked the operation identifiers, arguments, frame, event order, and terminal diagnosis against each expected sequence. Neither the model callback nor the journal recorded a model request in any trial. These observations establish where dispatch stopped for these fixed clauses. The experiment provides no measurement of physical arrival, map quality, or braking after a motion command has reached a vehicle.

### C. Discovery under partial observation (RQ3)

We tested a frontier policy on three layouts, a hall, a hall with a baffle, and a labyrinth. Each had a single passage or a second route around the main gate. For each layout and route configuration we paired a static run with a gate change, giving 12 scenarios. We repeated each scenario after reflecting the walls and three markers vertically, leaving the start at grid cell (5, 7). The two seed values select these orientations deterministically.

Each grid contained 23 by 15 cells at 0.5 m resolution. The policy started with unknown occupancy. Ideal rays revealed cells within five cells of the current position, with walls occluding the cells behind them. The policy received the accumulated occupancy grid, pose, visited positions, bounds, footprint radius, and step limit. The simulator retained the true geometry, gate schedule, marker identities, and coordinates. A marker counted as discovered when its cell first became visible. The evaluator stopped the run when all three markers had appeared or the observation at tick 64 had been scored.

Each decision allowed a wait or one move to an adjacent cell along a grid axis. The evaluator checked that the destination and its eight neighbors were observed free and clear of actual walls. An unsafe proposal ended the run. In dynamic scenarios the main gate closed at tick 1. With a bypass it stayed closed. With a single passage it reopened at tick 20. A dynamic pass required observing the closed gate and reaching a column beyond 8. The deadline was tick 33 for a detour and tick 52 for a single passage. The latter also required observing the reopening. An unsafe termination invalidated the pass.

**Table III. Discovery by orientation.** All found counts runs that discovered all three markers by tick 64. Found by 32 counts individual markers seen by tick 32 inclusive. Dynamic passes exclude static runs. Decisions include waits.

| Orientation | All found | Found by 32 | Dynamic passes | Decisions |
|---|---|---|---|---|
| Original | 12/12 | 23/36 | 6/6 | 419 |
| Reflected | 12/12 | 24/36 | 6/6 | 417 |

Every run found all three markers within budget, with no unsafe proposal in either orientation. The earlier cutoff exposes the cost of changing access. At tick 32, the static runs had revealed 16/18 markers in each orientation. The dynamic runs had revealed 7/18 in the original layouts and 8/18 after reflection. The corresponding decision totals rose from 144 to 275 and from 156 to 261. In the original labyrinth with a bypass, closing the gate delayed the last discovery from tick 36 to tick 58. Thus the full budget concealed differences in how quickly the policy acquired information. The reflected runs probe sensitivity to orientation within these layouts. Ideal visibility and discrete motion leave recognition errors, localization drift, and physical traversal untested.

## VI. Long-Horizon Case Study Under Revisions and Interruptions (RQ4)

A sequence of independently passed component tests cannot establish delivery of one long-horizon task. We therefore revisit an archived experiment in which discovery, edits, energy management, recovery, and final verification occurred within a single mission. It uses a separate decision service with a controlled parser and simulated executor. It does not call the planner of Section V.A or the HTTP worker of Section V.B.

### A. A quantified request on a partially observed floor

The operator issues a single Chinese instruction, translated here.

> Inspect every meeting room on this floor. Observe only from the doorway. Flag the room for review if someone is present or if you cannot see clearly. When energy runs low, return to the dock, recharge, and resume. Finally, return to the starting point and report the results.

An inspection required a confirmed stop at the designated doorway and a classification for that room. An occupied room, a closed door, or an indeterminate observation required a review flag. A correct report could therefore contain unresolved room conditions.

We derived three layouts, E2, Hall, and W2, from local occupancy masks in one site reconstruction. Each layout contained 40 × 31 cells. A 0.4 m cell was traversable only if all 16 constituent 0.1 m cells were traversable. We placed five meeting-room observation points and one distractor of another category per layout. Some rooms shared names. The controller knew its exact pose, the grid dimensions, dock location, and energy parameters. It received occupancy observations and structured room signs within a six-cell radius, subject to occlusion. The evaluator retained the full map and room inventory. It derived the required set from the scripted condition and world labels. It did not interpret free-form language. Discovery denotes the first observation containing a stable identifier.

The operator can exclude a zone or change the priority of the remaining work. An exclusion applies to inspections and leaves corridors available for transit. The service tracks the latest committed instruction, confirmed visits, an accumulated map, and an unresolved command if one exists. The evaluator retains the room inventory. A fixed request to check every room can therefore induce different obligations as exploration proceeds.

At each step the service checks the map identity, frame, pose, and energy against the stored state. It merges visible labels by entity identifier and rejects conflicting observations. It ranks reachable members of $Q_t$ by priority-zone membership, shortest path length, and identifier, in that order. The robot moves one cell toward the selected point or inspects it when already there.

When no eligible point is reachable, the exploration service proposes a frontier step from the accumulated observations. The decision service checks adjacency and clearance. If the frontier is exhausted, it searches for an unvisited reachable viewpoint beside a footprint that contains unknown cells and no known obstacle. An unresolved traversable boundary under the footprint model or an unresolved known target blocks completion. Otherwise, the robot returns to its start and submits the report.

In (1), the eligible objects are the discovered meeting rooms whose zones are not excluded. The predicate for discharging an obligation requires a confirmed inspection at the corresponding doorway. Priority changes the ranking within this set. At each inspection the evaluator checks whether a western room and a nonwestern alternative were both known and reachable through observed free space. The evaluator never uses a later observation to invalidate an earlier choice.

### B. Maintaining a return option

Let $S_t=(N_t,E_t)$ be the four-connected graph of observed free positions. A cell belongs to $N_t$ only when all nine cells of the robot's footprint are known to be free. Let $d_t(y,b)$ denote the shortest path length from cell $y$ to the charging dock $b$ in $S_t$, with infinite distance for disconnected cells. From position $x_t$ with energy $e_t$ and reserve $\rho$, a move to $y$ requires

$$
(x_t,y)\in E_t,\qquad 1+d_t(y,b)+\rho\leq e_t.
\tag{4}
$$

**Proposition 2.** Every move satisfying (4) preserves a known return path with at least $\rho$ energy remaining, provided that observed free edges persist, each move costs one unit, and stationary observations consume no energy.

**Proof.** After the move, $e_{t+1}=e_t-1\geq d_t(y,b)+\rho$. The previously known path remains available, so $d_{t+1}(y,b)\leq d_t(y,b)$. Following that path consumes at most $d_t(y,b)$ units, leaving the required reserve. This argument applies after each admissible move. $\square$

A blocked corridor or unmodeled energy cost can invalidate the bound. The proposition establishes return feasibility under the stated assumptions. It gives no guarantee of successful docking or eventual task completion.

The service checks each proposed move against (4). If energy is insufficient, it checks whether a full battery of capacity $B$ could support a round trip from the dock through the proposed cell along known paths, requiring $2d_t(y,b)+\rho\leq B$. When the round trip is feasible and the battery is below capacity, the robot returns to charge. Otherwise, execution stops. A charging receipt must identify the pending operation, confirm dock contact, and show at least three consecutive samples with current of at least 1 A. The simulated charge level must rise without decreasing and reach 100%.

A breadth-first search costs $O(|N_t|+|E_t|)$, and target selection scans known entities. Event deduplication and checkpoint serialization also depend on accumulated history. Recovery validates the event chain. The prototype limits each mission to 4,096 grid cells, 256 doorway identifiers, and 2,048 actions.

### C. Design, interventions, and scoring

Each move advanced one cell along a grid axis, required a known free 3 × 3 footprint, and consumed one energy unit. Initial energy was 50 units, capacity was 180, and the robot had to retain 10 units beyond the estimated cost of returning to the dock. Stationary observations consumed no energy. The decision service, HTTP frontier service, and SQLite journal ran on the host. A discrete simulator generated motion, stop confirmations, room observations, charging contact, and current samples. Each order had a budget of 2,048 actions and 120 s of host time.

We crossed two binary factors, instruction revision and process interruption, once per layout. Developers saw all three layouts. The initial layouts offered no inspection event with both a reachable western candidate and a reachable alternative elsewhere. We moved one Hall observation point to create this choice before collecting the 12 reported runs.

In revised orders, the simulator accepted the first move and held its effect pending while the station submitted five requests in sequence. It queried progress, excluded eastern meeting rooms, attempted to restore them using a stale revision, resubmitted the exclusion under its original request identifier, and prioritized western rooms. Only the exclusion and priority change advanced the revision. The accepted move retained revision 0. The external evaluator required revision 2 on subsequent admissions. We did not inject obsolete commands at the executor. The exclusion applied to inspections, leaving public corridors available for transit.

In interrupted runs, the station terminated the decision process after the first recharge had taken effect and before submitting its receipt. This happened at action 41 in W2 and 42 in E2 and Hall, well after the edits. The executor retained the result in memory. The station reopened the same journal through a new process, read the pending operation identifier, repeated the decision request, and queried the executor for the original result.

The evaluator reconstructed world events, checked admission and dialogue order against the journal, and compared the report with the required inspections. It shared the simulator's geometry and observation model. Shared modeling errors could therefore escape detection.

All edits preceded the first inspection. In (3), $G$ therefore contains all meeting rooms eligible at the final revision. If $S$ is the ordered sequence of inspections, the effect test is $C=\mathbf{1}[\operatorname{set}(S)=G]\mathbf{1}[|S|=|G|]$. The first term rules out substitutions and omissions. The second rules out duplicates once the sets match. The report test checks each entity, operation, event, observation, sequence position, and follow-up flag. If edits can follow visits, the evaluator must reconstruct eligibility at the relevant event times rather than retroactively applying the final scope.

This study additionally requires observation of all six labels including distractors and exclusions, discovery of each inspected entity in an earlier frame, new inspections both before and after the first charge, compliance with priority at inspection events, and return to the start. These are requirements of this test. They cannot be required of every feasible mission.

A trajectory comparison projects each action onto its target cell, type, revision, entity, residual energy, and observation outcome. We require equal sequence lengths and pairwise equality at every projected position. Run-specific event identifiers need to be unique and correctly referenced within a run. They need not match across runs. A matching trajectory therefore establishes behavioral agreement on the recorded fields. It does not imply identical process histories.

Two time scales are used. An observation at frame $k$ is available before the action producing receipt $k+1$. The simulated state can remain fixed while software handles several messages. We measure each dialogue round trip on the host from sending the request to receiving the answer. For recovery we measure the host interval $W$ from the first charging effect to confirmation of its receipt. Within a pair we compute $\Delta W=W_{\mathrm{restart}}-W_{\mathrm{steady}}$. We report the six differences and their median. We did not subtract a separate estimate of boot, storage, or communication overhead.

### D. Instruction changes and travel

**Table IV. Order outcomes.** Each condition covers three layouts. The last column counts new inspections after the first recharge.

| Revised | Restarted | Orders passed | Inspected / required | Flagged | New after recharge |
|---|---|---:|---:|---:|---:|
| No | No | 3/3 | 15/15 | 10 | 10 |
| No | Yes | 3/3 | 15/15 | 10 | 10 |
| Yes | No | 3/3 | 12/12 | 9 | 7 |
| Yes | Yes | 3/3 | 12/12 | 9 | 7 |

The 12 orders produced 3,754 actions comprising 3,676 moves, 54 inspections, and 24 simulated recharges. Each run discovered all six entities. No order repeated an inspection, and all 38 required review flags appeared in the reports.

The eastern room first appeared at observation frame 124 in E2, 102 in Hall, and 113 in W2 under both revised conditions. Each discovery occurred after the exclusion and the first recharge. All six revised orders omitted the newly discovered eastern room from the inspection sequence and listed it as excluded. No new action was admitted under an obsolete revision.

**Table V. Inspection order and travel by layout.** Room identifiers are local. Each sequence occurred with and without a restart.

| Layout | Original sequence | Revised sequence | Moves, original → revised | Distance change |
|---|---|---|---:|---:|
| E2 | 52 → 14 → 28 → 73 → 96 | 52 → 14 → 28 → 73 | 264 → 264 | 0 m |
| Hall | 33 → 85 → 45 → 62 → 27 | 85 → 33 → 27 → 62 | 280 → 346 | +26.4 m |
| W2 | 65 → 92 → 49 → 07 → 15 | 65 → 92 → 49 → 15 | 342 → 342 | 0 m |

Only Hall had a revised inspection at which both western and nonwestern eligible rooms were known and reachable, once per revised run. The audit checked priority at inspections, without grading every intermediate routing decision. The first inspection switched from central room 33 to western room 85. Despite inspecting one fewer room, the robot traveled 66 additional cells, an increase of 23.6%. The two edits occurred together, so this comparison cannot isolate the cost of prioritization.

![Hall event sequence and energy](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/trek06-fig-hall.png)

*Fig. 2. Revised Hall mission with a decision-process restart. Observations start at frame 0. Receipt k records the action taking the world from frame k−1 to k. The eastern exclusion persisted across restart and applied when room 45 first appeared. Energy is shown after each action. The horizontal axis measures actions, so recharge duration and downtime cannot be read from it.*

In the revised Hall order the last required inspection occurred at receipt 94 of 352. The first eastern identifier appeared eight frames later. Stopping the record at that inspection would lose the observation that tests whether an earlier exclusion still applies. Counting moves through the last required inspection and then the remaining moves gives 106 and 174 in the original Hall order, compared with 89 and 257 after revision. Thus the prefix shortened by 17 moves and the remainder lengthened by 83. The latter includes continued search, charging logistics, and return, which the records do not separate causally.

The change in the last inspection can also be a consequence of removing one room. In E2 the original order finished its four shared rooms after 61 moves, as did the revised order. Only the original order required the eastern room, delaying its last inspection by 68 more moves. Both orders took 264 moves in total. These decompositions are post hoc descriptions of when work occurred.

### E. Recovery and timing

All six interrupted runs recovered the pending operation with one executor query each. Repeating the decision request issued no further command. Within each pair, the target cell, action type, revision, entity, residual energy, and observation outcome matched at every step. We excluded run-specific identifiers and host timestamps from this comparison.

We measured the interval from the first charging effect to acknowledgment. Relative to uninterrupted runs (Fig. 3), the six paired increases ranged from 202.261 to 253.678 ms, with a median of 235.651 ms. This interval includes process recreation, journal reopening, request replay, lookup, and acknowledgment. Maximum host round trips for exclusion and prioritization were 15.974 and 28.170 ms, respectively, over six requests each. The simulator held the first move pending. These measurements do not establish response or braking latency during physical motion. Fixed run order and host load may affect timing. All four conditions had the same observed completion rate on three development layouts, precluding claims of comparative superiority or generalization to unseen buildings.

![Paired confirmation intervals](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/trek06-fig-pairs.png)

*Fig. 3. Host time from the first simulated charging effect to acknowledgment. Each row matches a continuous run with a restarted run on the same layout and order. The difference includes process recreation, replay, lookup, and acknowledgment.*

## VII. Verifying the Delivered Result

The distinction between execution and delivery in (3) can be tested by changing the effect sequence while preserving local validity, or by changing the report without changing any effect. Both interventions are meaningful for tasks such as mapping and object transfer. The following controlled errors use only the archived inspection records.

### A. Detecting incorrect deliveries despite valid actions (RQ4)

We retained the three revised, interrupted runs as positive controls and constructed five erroneous variants per run after the experiment. For action changes, we renumbered operations and replayed the sequence in the simulator to regenerate observations and receipts. These variants retained the original report. Rule C rejected the altered visits before comparing reports. For report changes, we kept the original trajectory. The event substitution copied an identifier, creating a duplicate.

Rule A checked world consistency, clearance, energy, receipts, and return to origin. Rule B also matched the inspection count to the evaluator's target count. Rule C reconstructed the effective entity set and checked discovery order, revisions, priority, progress across charging, and the association between each observation, operation, event, and report entry.

**Table VI. Records accepted by each rule.** Each input class contains three records. Only the unmodified records should pass.

| Input | A. World | B. World and count | C. Entity and report |
|---|---:|---:|---:|
| Unmodified | 3 | 3 | 3 |
| Omit final inspection | 3 | 0 | 0 |
| Repeat final inspection under a new identifier | 3 | 0 | 0 |
| Substitute an excluded eastern room | 3 | 3 | 0 |
| Assign the second event to the first report entry | 3 | 3 | 0 |
| Omit one review flag | 3 | 3 | 0 |
| **Incorrect records accepted** | **15/15** | **9/15** | **0/15** |

### B. Interpretation

In W2, the revised route crossed the doorway of excluded room 07. Inspecting it in place of room 15 preserved the count of four while violating two requirements. In E2 and Hall, the revised routes missed the excluded doorway. We therefore replayed the original routes with the first non-eastern inspection removed. These two controls also changed the route. For omission tests, we deleted the last inspection because deleting the first in Hall also violated the priority rule.

The 18 records test verification rules on constructed cases. We did not regenerate process journals for modified sequences or count these records as additional autonomous trials. Rule C changes several checks jointly, so the difference cannot be attributed to any one field. The observed rejection counts do not estimate the frequency of erroneous acceptance in deployment.

### C. Which mistakes are indistinguishable to a verifier?

Suppose the evaluator knows the required cardinality and receives only the verdict of the world check and the number of visits. On the revised W2 order, the intended four visits and the route inspecting room 07 instead of room 15 both produce the pair (valid, 4). Any deterministic decision based on that pair must return the same answer for both records. The stronger input required here is a correspondence between the actual visit and an eligible entity. An additional counter for total successful operations cannot provide that correspondence.

Even the exact visit sequence is insufficient for the two report-only corruptions. The executed actions and their receipts are identical to those of the positive control. Any rule that ignores the report must either accept both versions or reject both. Binding report entries to witnessed events tests a different property from validating the action sequence. This distinction explains why the two report cases survive the count rule without implying that every additional check in rule C was necessary.

The duplicated event identifier is detectable even by a uniqueness check. A permutation of two distinct event identifiers would preserve uniqueness. Such a permutation motivates a stronger diagnostic in which the evaluator must check the assignment of each event to a specific observation. We did not include that corruption in Table VI. Likewise, a positive control with a legitimate revisit would require a different definition of an inspection obligation.

## VIII. Discussion

### A. What transfers between tasks?

The experiments expose three distinct reasons why a task may have no next action. In the language study, the agent could not unambiguously bind a phrase to an operation. In the execution study, an operation was available but its result could not justify continuation. During exploration, a requested region might be unreachable under current observations. Each situation admits a different response. The first can call for clarification, the second for a new observation or reconciliation, and the third for exploration, waiting, or a report of limited reachability. A single success flag for the latest tool invocation cannot distinguish them.

The strongest evidence of interaction between components comes from the language study. The action vocabulary remained constant and the grading rule examined the actions and their arguments independently of the skill names. On these examples, making the two skills available together changed which complete plans the agent could propose. A different implementation could express the same composition without either skill declaration. The effect characterizes this implementation and the selected requests.

The execution study then moves the same evidence failure to different positions in an ordered plan. Early failure tests inhibition of later actions. Late failure tests whether an incomplete result can be reported as successful. The two tests differ even when the failing capability is identical. For future applications we would therefore vary the position of a failure, as well as its type, before comparing the reliability of candidate providers.

### B. Progress and the choice of endpoint

All search scenarios reached the final discovery criterion, yet a shorter deadline exposed a substantial difference between static and changing environments. The integrated case shows a complementary effect. Under the revised Hall order, the final required observation was acquired after fewer moves, while total travel increased. A measure that stops at the last target implicitly gives the evaluator's knowledge of the target inventory to the stopping rule. For a robot responsible for both finding targets and returning, this can change the apparent cost of a task.

The same issue applies to recovery. A valid acknowledgment can resolve a pending operation without producing new work. In the revised orders the next inspection came 14, 28, and 24 actions after the first charge for E2, Hall, and W2, respectively. Those counts show subsequent progress. They provide no clock-time estimate of recovery on a moving robot.

### C. A test of transfer to irreversible manipulation

Consider the request “Take the blue container to the west bench.” An edit after grasping can change the destination or the object. In the first case, a confirmed grasp can remain useful. In the second, continuing with the new target requires establishing custody and deciding how to release or store the original container safely. If a release occurs before acknowledgment, an image of the intended destination alone may be consistent with a different object having been there earlier.

This example suggests a testable transfer claim. Freeze the representation of revisions, operation identities, and evidence references. Replace the navigation and reporting predicates with object identity, custody, and placement predicates. Measure which changes to the execution core are necessary, then compare incorrect releases, duplicate effects, unresolved operations, and complete deliveries. We have not run that test. A need to change the core protocol to express simultaneous custody of multiple objects would narrow the claimed range of transfer.

### D. Limitations and competing explanations

The language corpus is public and was available during development. The six orderings reuse three clauses. The execution tests use substitute devices, and the two grid orientations share geometry. The inspection layouts derive from one reconstruction. None of these designs supplies independent samples of open-world task performance. A paired contrast over the same inputs can isolate a particular configuration change without estimating population accuracy.

A planner that reconstructs all effective instructions and verified facts from history could satisfy the same continuity checks. The current comparisons cannot establish an advantage over that planner, a learned robot policy, or another robot-use agent. A stronger evaluation should hold tools, authority, observation privileges, trigger events, and resource budgets fixed, then compare complete orders on held-out sites. A second comparison should expose the cost of replacing structured observations with real perception. The two comparisons answer different questions.

We tested neither speech recognition during motion nor physical braking, docking, battery behavior, or long-term reliability. An earlier four-stop loopback record illustrates why safe blocking and task completion require separate scores [27]. A missing receipt and an invalidated future stop led to intervention after two stops with no duplicate dispatch. That record contributes no observations to the experiments here.

## IX. Conclusion

We studied how a robot can preserve the meaning of a language request through composition, new observations, and uncertain effects. In Trek, enabling two skills together changed which compound requests could be represented faithfully. Moving evidence failures through a sequence exposed the distinction between stopping later actions and withholding a success verdict. A fixed intermediate budget revealed differences hidden by final search success. A separate long-horizon case connected these questions to instruction changes, recovery, and report verification. The next empirical test is whether the same execution rules retain these properties across task families on unfamiliar physical sites.

## Data Availability

The [research archive](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki07.zip) includes task-level tables, language proposals, loopback records, search trajectories, de-identified inspection records, and scripts for recomputing the reported statistics. Rerunning the robot software requires the matching development tree. The public archive omits private maps, full inspection observations, and raw service journals. It cannot independently reconstruct every world transition or establish a physical effect.

## Acknowledgment

OpenAI Codex assisted with drafting and translation throughout Sections I–IX, identifying literature in Section II, test harnesses and analysis scripts in Sections V–VII, and the code for the conceptual diagram and data plots. The system diagram illustrates the method. The plots use archived observations. Author approval, detailed disclosure review, and funding information remain pending.

## References

[1] B. Ichter et al., “Do As I Can, Not As I Say: Grounding Language in Robotic Affordances,” *CoRL*, PMLR 205, pp. 287–318, 2023. [PMLR](https://proceedings.mlr.press/v205/ichter23a.html)

[2] W. Huang et al., “Inner Monologue: Embodied Reasoning through Planning with Language Models,” *CoRL*, PMLR 205, pp. 1769–1782, 2023. [PMLR](https://proceedings.mlr.press/v205/huang23c.html)

[3] J. Liang et al., “Code as Policies: Language Model Programs for Embodied Control,” *ICRA*, pp. 9493–9500, 2023. [DOI](https://doi.org/10.1109/ICRA48891.2023.10160591)

[4] K. Rachwał et al., “RAI: Flexible Agent Framework for Embodied AI,” *The PAAMS Collection*, pp. 195–206, 2025. [DOI](https://doi.org/10.1007/978-3-032-05925-3_16)

[5] P. Isola, “Robot-Use Agents,” online essay, Sep. 7, 2026. [MIT](https://web.mit.edu/phillipi/www/writing/robot-use-agents.html)

[6] Z. Chu, E. T. Barr, C. Le Goues, and P. O’Hearn, “OpenRUA: Robot-Use Agents Are Zero-Shot Visuomotor Policies,” preprint, 2026. [arXiv:2610.02459v1](https://arxiv.org/abs/2610.02459v1)

[7] Z. Li et al., “Robo-Harness K1: Harnessing Robot-Use Agents via Perception Augmentation,” preprint, 2026. [arXiv:2609.29389v2](https://arxiv.org/abs/2609.29389v2)

[8] J. Yuan et al., “Democratizing Robot-Use Agents: A Unified Harness with Open Models,” preprint, 2026. [arXiv:2611.01560v2](https://arxiv.org/abs/2611.01560v2)

[9] R. Si et al., “PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent,” preprint, 2026. [arXiv:2612.17172v1](https://arxiv.org/abs/2612.17172v1)

[10] RobotEra RUA Team, “Fast-RUA: Post-Training a Real-Time Robot-Use Agent,” preprint, 2026. [arXiv:2612.06021v1](https://arxiv.org/abs/2612.06021v1)

[11] C. Gao et al., “Kinex: One Self-Improving Agent for Every Robot,” preprint, 2026. [arXiv:2612.12448v1](https://arxiv.org/abs/2612.12448v1)

[12] Y. Liu et al., “Robota-RSI: Toward Unified Harness Pre-Training, Consolidation, and Post-Training for Robot-Use Agents,” preprint, 2026. [arXiv:2612.13193v1](https://arxiv.org/abs/2612.13193v1)

[13] Z. Wang et al., “JustRUA: A Controlled Study of GPT-6 Robot-Use Agents,” preprint, 2026. [arXiv:2611.16009v1](https://arxiv.org/abs/2611.16009v1)

[14] K. Wang et al., “RegenHarness: A Robot Agent Harness with Evidence-Gated Recursive Self-Improvement,” preprint, 2026. [arXiv:2609.27612v1](https://arxiv.org/abs/2609.27612v1)

[15] M. Shridhar et al., “ALFRED: A Benchmark for Interpreting Grounded Instructions for Everyday Tasks,” *CVPR*, pp. 10740–10749, 2020. [CVF](https://openaccess.thecvf.com/content_CVPR_2020/html/Shridhar_ALFRED_A_Benchmark_for_Interpreting_Grounded_Instructions_for_Everyday_Tasks_CVPR_2020_paper.html)

[16] M. Khanna et al., “GOAT-Bench: A Benchmark for Multi-Modal Lifelong Navigation,” *CVPR*, pp. 16373–16383, 2024. [CVF](https://openaccess.thecvf.com/content/CVPR2024/html/Khanna_GOAT-Bench_A_Benchmark_for_Multi-Modal_Lifelong_Navigation_CVPR_2024_paper.html)

[17] N. Yokoyama, S. Ha, D. Batra, J. Wang, and B. Bucher, “VLFM: Vision-Language Frontier Maps for Zero-Shot Semantic Navigation,” *ICRA*, pp. 42–48, 2024. [DOI](https://doi.org/10.1109/ICRA57147.2024.10610712)

[18] E. Padilla Cerdio, B. Sun, M. Pollefeys, and H. Blum, “OpenFrontier: General Navigation with Visual-Language Grounded Frontiers,” *Robotics: Science and Systems XXII*, 2026. [Proceedings](https://roboticsproceedings.org/rss22/p067.html) · [DOI](https://doi.org/10.15607/RSS.2026.XXII.067)

[19] C. Zhang et al., “CIRRA: Dual-Level Continual Instruction Reconciliation with Ongoing Execution for Embodied Robot Agents in Interactive Household Tasks,” preprint, 2026. [arXiv:2610.08862v2](https://arxiv.org/abs/2610.08862v2)

[20] L. Bernat, M. Grard, A. Herbulot, and F. Lamiraux, “MAGMA-Bench: Evaluating Long-Horizon Embodied Agents under Dynamic Tasks and Execution Failures,” preprint, 2026. [arXiv:2610.13534v1](https://arxiv.org/abs/2610.13534v1)

[21] Z. Liu, A. Bahety, and S. Song, “REFLECT: Summarizing Robot Experiences for Failure Explanation and Correction,” *CoRL*, PMLR 229, pp. 3468–3484, 2023. [PMLR](https://proceedings.mlr.press/v229/liu23g.html)

[22] A. Dutta and G. Sharma, “A Constant-Factor Approximation Algorithm for Online Coverage Path Planning with Energy Constraint,” *Intelligent Human Computer Interaction*, pp. 257–270, 2023. [DOI](https://doi.org/10.1007/978-3-031-27199-1_27)

[23] N. Hawes et al., “The STRANDS Project: Long-Term Autonomy in Everyday Environments,” *IEEE Robotics & Automation Magazine*, vol. 24, no. 3, pp. 146–156, 2017. [DOI](https://doi.org/10.1109/MRA.2016.2636359)

[24] C. Lee, S. J. Park, A. Kejriwal, S. Matsushita, and J. Ousterhout, “Implementing Linearizability at Large Scale and Low Latency,” *SOSP*, pp. 71–86, 2015. [DOI](https://doi.org/10.1145/2815400.2815416)

[25] G. Paltrinieri and A. Ferrando, “ROSMonitoring in Action: Runtime Monitoring and Enforcement for ROS 2 Actions,” *Electronic Proceedings in Theoretical Computer Science*, vol. 457, pp. 136–153, 2026. [DOI](https://doi.org/10.4204/EPTCS.457.10)

[26] M. Chang et al., “PARTNR: A Benchmark for Planning and Reasoning in Embodied Multi-agent Tasks,” *ICLR*, 2025. [ICLR](https://iclr.cc/virtual/2025/poster/29562) · [arXiv](https://arxiv.org/abs/2411.00081)

[27] Trek project, “Recovery of a four-stop mission after process interruption and a map revision,” technical record, Wiki 03, Table S4-22, Dec. 2026. [Project archive](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-S4)
