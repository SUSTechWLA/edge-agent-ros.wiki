[Trek · Wiki 06](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper)　 · 　[Manuscript, LaTeX and data](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki06.zip)　 · 　[Research plan](https://github.com/SUSTechWLA/edge-agent-ros/wiki/Paper-TODO)

# Trek: Verifying Long-Horizon Robot Inspections under Instruction Changes and Execution Interruptions

## Abstract

A user can revise an inspection order before the robot discovers the affected rooms. The robot may later lose confirmation of a completed action. How can an observer verify that the robot still followed the revised order? Trek records the active requirements separately from unresolved operations and reconciles uncertain effects by operation identifier. We crossed instruction changes with a decision-process restart after charging on three development layouts. All twelve discrete simulations met the specified criteria. The six matched restart pairs preserved their action sequences. In one layout the revised order required 17 fewer moves through the last inspection but 83 more moves afterward, adding 26.4 m overall. A verifier that checked actions, return, and visit count accepted nine of fifteen deliberately corrupted records. Checking entities and reports rejected all fifteen. The study used one controlled Chinese instruction, structured observations, and a surviving executor. Performance in unseen buildings and on physical robots remains open.

**Index Terms** Robot autonomy, task planning, human–robot interaction, runtime verification, fault recovery.

## I. Introduction

A robot is asked to inspect every meeting room on a floor. Before it sees the first sign in the east wing, the user excludes eastern rooms and asks it to prioritize the west. Deleting eastern rooms from the current queue changes nothing. The first eastern room may enter the queue much later, after the robot has already recharged and its decision process has restarted. A log showing that every queued action succeeded cannot establish that the robot obeyed the revised instruction.

Language-conditioned skill selection [1], environmental feedback [2], and executable policies [3] allow robots to turn instructions into sequences of actions. In a modular robot system, the component that proposes a step, the component that executes it, and the observer that can verify its effect may hold different information. For example, a charger can complete a cycle while the decision process still records the operation as pending. Repeating an action may duplicate its effect. Assuming success may advance a mission without the evidence needed to justify the next step.

Trek is a modular framework for language-driven embodied tasks. A task can draw on registered capabilities for perception, navigation, mapping, or other operations. Each application must define what constitutes a valid effect and what evidence establishes completion. We use inspection as a test case because the set of required entities can be withheld from the policy yet enumerated independently by an evaluator. The case also permits changes in scope, competing priorities, energy constraints, and a direct comparison between actual visits and reported findings.

We investigate three questions.

1. **RQ1. Instruction changes.** Does an exclusion persist until an affected object is first observed, and does a change in priority alter an observable choice?
2. **RQ2. Uncertain outcomes.** After a decision-process interruption between an effect and its acknowledgment, does the system recover the outstanding operation, retain earlier progress, and complete new work without repeating an inspection?
3. **RQ3. Verification.** Can an evaluator reject deliveries that contain valid individual actions and the correct number of inspections but refer to the wrong entities or evidence?

We contribute an executable inspection protocol that associates newly observed entities with current requirements while retaining the identity of actions already accepted. We specify conditional guarantees for return feasibility and duplicate command issuance. We then test the protocol using paired executions and separately evaluate acceptance rules on controlled errors. The study evaluates a particular combination of mechanisms. It does not establish a new general-purpose robot policy or a comparative performance advantage over other systems.

## II. Related Work

### A. Robot-use agents and executable capabilities

SayCan scores candidate skills by language relevance and estimated feasibility [1]. Inner Monologue incorporates environmental and human feedback into subsequent decisions, including changes of goal [2]. Code as Policies composes perception and control interfaces in executable programs [3]. RAI connects agents and tools to robot middleware and separates interaction from task control [4]. These systems motivate examining what happens between a decision and the evidence that follows it.

The robot-use agent (RUA) perspective treats a robot as a tool a general agent can operate [5]. OpenRUA exposes native ROS 2 interfaces through a programming environment [6]. Robo-Harness K1 provides calibrated geometric tools, visual anchors, and grasp candidates [7]. The uni-robot-agent framework organizes tools and services around common interfaces and asynchronous jobs [8]. PyRUA-Coder combines a robot API with embodiment-specific descriptions [9]. Fast-RUA combines spatial tools with model post-training [10]. The interfaces distribute reasoning between the model and the robot differently. The same instruction can consequently imply different observations, execution units, and opportunities to interrupt an operation.

Kinex organizes typed devices, asynchronous execution, and reusable skills across simulation and hardware [11]. Robota-RSI revises harness instructions and tools with fixed model weights and consolidates recurring procedures [12]. JustRUA studies the effects of interface and context choices under controlled conditions [13]. These studies argue for matching available observations, tools, and execution budgets before comparing task performance. Our inspection experiment fixes those factors within Trek and varies instructions and interruption. We do not compare scores across benchmarks.

### B. Verification during execution

RegenHarness is the closest architectural precedent [14]. It separates model proposals from execution and verified progress, binds evidence to identity and version, supports recovery under explicit provider contracts, and reports a physical quadruped inspection workflow. We therefore treat evidence-based commitment and recovery by operation identity as prior mechanisms. We examine a narrower joint condition. A revision refers to objects yet to be discovered, an intervening action succeeds before acknowledgment, and a later report must account for what actually happened under the revised scope.

### C. Evaluation of long-horizon behavior

ALFRED and GOAT-Bench evaluate multistep task execution and successive navigation goals [15], [16]. VLFM and OpenFrontier examine how to select observation targets during exploration [17], [18]. Our policy must account for all eligible instances. A successful first encounter provides little evidence about the number of unseen instances.

CIRRA studies reconciliation of instructions with ongoing execution [19]. MAGMA-Bench includes dynamic tasks and execution failures [20]. REFLECT uses experience to explain and correct failures [21]. Energy-constrained online coverage [22] and long-term deployments such as STRANDS [23] place distinct demands on route feasibility and operational availability. We use a compressed energy model to induce a repeatable recovery boundary. A count of simulated actions cannot measure unattended operating time.

RIFL couples request identity with persistent completion records in a transactional setting [24]. A physical effect generally occurs outside the controller's local transaction. ROSMonitoring reconstructs the lifecycle of ROS 2 actions [25], while PARTNR evaluates temporal and entity constraints over trajectories [26]. Our evaluator checks the relation between the effective instruction, the set of inspected entities, and the evidence cited in the report.

### D. What a comparison must hold fixed

Consider two agents receiving the same order to skip a wing. One has issued a long program to a robot controller while the other releases one motion at a time. The first agent may reason about the change immediately yet have no opportunity to affect the committed program. The second can revise each new step but must pay for more acknowledgments. An informative comparison therefore specifies the unit of execution, which component can cancel it, and whether the environment advances while the agent reasons. OpenRUA pauses simulation during deliberation [6]. In our station the first movement remains pending while a series of requests completes. Both choices leave the effects of continuous motion unresolved.

Observation privileges matter just as much. PyRUA-Coder reports a cumulative ablation of segmentation, depth, and calibration [9]. Here the world supplies the identifier needed to associate two observations with the same room. Replacing this identifier with an estimate could merge rooms, split one room into two, or transfer an old observation to a different doorway. A comparison of task protocols must hold that source of identity fixed. A separate end-to-end comparison can then expose the cost of estimation. The same distinction applies to access to executor history during recovery.

## III. Problem Formulation and Conditional Guarantees

### A. Requirements under partial observation

A user specifies a goal and constraints, then may revise the remaining work as the robot acts. At each decision, the robot must distinguish three questions. What does the current instruction require? Which operations have already produced observable effects? Which outcomes still require confirmation? These questions apply across tasks. The entities, admissible actions, and evidence of success depend on the application.

We instantiate this problem as inspection of all meeting rooms on an unfamiliar floor. Let $U$ denote the set of doorway observation points in the simulated world. Each point $u$ has a stable identifier, category $c(u)$, zone $z(u)$, and position. Distinct rooms may share a name. At decision epoch $t$, the robot has discovered $D_t\subseteq U$ and confirmed inspections of $C_t\subseteq D_t$. The latest committed revision $r$ specifies excluded zones $X_r$ and an optional priority zone $p_r$. The eligibility predicate $g_r$ and the known outstanding set $Q_t$ are

$$
g_r(u)=\mathbf{1}[c(u)=\mathrm{meeting}]\mathbf{1}[z(u)\notin X_r],
\qquad
Q_t=\{u\in D_t\setminus C_t\mid g_r(u)=1\}.
\tag{1}
$$

An exclusion applies to future discoveries. Suppose the user excludes the east wing before any eastern room becomes visible. Deleting eastern entries from the current queue leaves it unchanged. A subsequent discovery can then reintroduce an excluded room. Evaluating (1) at each decision prevents this error. Priority affects selection among known reachable candidates without changing membership in $Q_t$.

Completed inspections remain in the record. In our experiments all edits precede the first inspection, so the required set is $G=\{u\in U\mid g_{r_f}(u)=1\}$ for final revision $r_f$. The evaluator knows $U$ and withholds it from the policy. If an edit follows an inspection, a general evaluator must also account for the revision in force when the executor accepted that inspection.

### B. Energy feasibility on the observed map

Let $S_t=(N_t,E_t)$ be the four-connected graph of observed free positions. A cell belongs to $N_t$ only when all nine cells of the robot's footprint are known to be free. Let $d_t(y,b)$ denote the shortest path length from cell $y$ to the charging dock $b$ in $S_t$, with infinite distance for disconnected cells. From position $x_t$ with energy $e_t$ and reserve $\rho$, a move to $y$ requires

$$
(x_t,y)\in E_t,\qquad 1+d_t(y,b)+\rho\leq e_t.
\tag{2}
$$

**Proposition 1.** Every move satisfying (2) preserves a known return path with at least $\rho$ energy remaining, provided that observed free edges persist, each move costs one unit, and stationary observations consume no energy.

**Proof.** After the move, $e_{t+1}=e_t-1\geq d_t(y,b)+\rho$. The previously known path remains available, so $d_{t+1}(y,b)\leq d_t(y,b)$. Following that path consumes at most $d_t(y,b)$ units, leaving the required reserve. This argument applies after each admissible move. $\square$

A blocked corridor or unmodeled energy cost can invalidate the bound. The proposition establishes return feasibility under the stated assumptions. It gives no guarantee of successful docking or eventual task completion.

### C. Recovery with an unresolved operation

The decision service records at most one pending command per task. The proof below concerns requests addressed to the same service binding. A request identifier distinguishes calls to the service. An operation identifier connects a command to its effect at the executor. The pending command retains the revision under which the service issued it, even if a subsequent edit changes the remaining work.

**Proposition 2.** With a single writer and an intact journal, replaying a committed decision request cannot yield a second executable command. A new decision request cannot issue a successor while the recorded operation remains unresolved.

**Proof.** The journal enforces uniqueness of the task and request identifier pair. An identical replay retrieves the stored decision, and the service removes the command from the replay response. A conflicting payload is rejected. For a new request, the service checks the pending command before issuing another. Only a matching acknowledgment that passes the effect checks clears this state. The checkpoint persists across restarts, so the same checks apply after recovery. $\square$

Progress additionally requires evidence from the executor. If it loses its record, an operation that took effect before a communication failure may be indistinguishable from one that never arrived. Repeating the operation risks duplication, whereas skipping it risks omission. The service blocks further dispatch in this case. The proposition concerns command issuance and does not establish exactly-once physical execution.

### D. Mission acceptance

Let $V$ be the ordered sequence of inspected entity identifiers. Let $R$ be the submitted report and $\widehat R$ the report reconstructed from world events. Define $H$ to require evidence of discovery, valid command acceptance, revision compliance and priority at inspection events, energy feasibility, the prescribed recovery behavior, return to the start, and completion within budget. The mission outcome is

$$
Y=\mathbf{1}[H]\,
\mathbf{1}[\operatorname{set}(V)=G]\,
\mathbf{1}[|V|=|G|]\,
\mathbf{1}[R=\widehat R].
\tag{3}
$$

Set equality rules out omissions and substitutions. Given set equality, the length check rules out duplicates. Report equality binds each result to its entity, operation, event, and sequence position, including the list requiring follow-up.

A locally empty $Q_t$ cannot certify coverage. Two floors may produce identical observation histories while differing by a target outside the observable region. The policy therefore restricts its report to reachable, observed space. The external evaluator can assess the stronger coverage requirement in (3) because it has access to the simulated layout. In these trials, $H$ additionally requires discovery of all six labeled points, including excluded and distractor entities. A room must be observed in a frame preceding its inspection decision. At least one inspection must occur before the first recharge and another after it. These conditions test the specified interventions. They need not hold for an arbitrary inspection mission.

## IV. System Design and Execution

### A. Separating decisions, effects, and verification

Trek organizes robot capabilities as tools and services. The inspection implementation uses an optional decision service and a read-only exploration service. The decision service owns the instruction revision, accumulated map, discovered entities, pending command, and confirmed results. The station executor controls simulated motion, inspection, and charging. A separate evaluator reconstructs effects from the world history and checks the decision journal against the recorded interactions.

The deployment binds the decision service to a specific provider version and its declared dependencies. Each request identifies the task, trace, request, and binding. The service rejects incompatible bindings. While draining, it accepts only status reads and acknowledgments under the original binding. The experiment uses a dedicated local client and a simulated executor. The default general-purpose agent and physical robot controller are outside this execution path.

### B. Instruction handling and online selection

A deterministic parser accepts a constrained Chinese instruction specifying the floor, target category, exhaustive scope, doorway-only observations, follow-up conditions, charging and resumption, return, and reporting. It rejects missing constraints and unsupported actions. The experiment requires no language model inference.

Each edit carries an expected revision. A valid change increments the revision. Status queries leave it unchanged, stale edits fail, and identical retries return the original decision with the latest summary. An accepted move completes under its original revision. If an exclusion conflicts with an inspection already in progress, the service rejects the edit. The user may resubmit it after the inspection is confirmed. This protocol governs ordinary task changes and provides no emergency braking function.

At each step the service checks the map identity, frame, pose, and energy against the stored state. It merges visible labels by entity identifier and rejects conflicting observations. It ranks reachable members of $Q_t$ by priority-zone membership, shortest path length, and identifier, in that order. The robot moves one cell toward the selected point or inspects it when already there.

When no eligible point is reachable, the exploration service proposes a frontier step from the accumulated observations. The decision service checks adjacency and clearance. If the frontier is exhausted, it searches for an unvisited reachable viewpoint beside a footprint that contains unknown cells and no known obstacle. An unresolved traversable boundary under the footprint model or an unresolved known target blocks completion. Otherwise, the robot returns to its start and submits the report.

### C. Charging and execution recovery

The service checks each proposed move against (2). If energy is insufficient, it checks whether a full battery of capacity $B$ could support a round trip from the dock through the proposed cell along known paths, requiring $2d_t(y,b)+\rho\leq B$. When the round trip is feasible and the battery is below capacity, the robot returns to charge. Otherwise, execution stops. A charging receipt must identify the pending operation, confirm dock contact, and show at least three consecutive samples with current of at least 1 A. The simulated charge level must rise without decreasing and reach 100%.

Before returning a command, the service commits the request, decision, event linkage, and checkpoint in one SQLite transaction. It performs read-only frontier queries outside the transaction and rechecks the dependency binding and query inputs before using the answer. The executor returns a receipt containing the command, next frame, pose, energy, stopped state, and a unique event identifier. Inspection also requires the correct doorway and entity. Occupied, closed, and indeterminate rooms enter the follow-up list.

After a decision-process restart, the station reads the pending identifier and queries the surviving executor for that operation's result. It submits the recovered receipt through the ordinary acknowledgment path. The evaluator checks the original acceptance, the query, the acknowledgment, and subsequent inspection of new entities. The simulation and evaluator share geometry and observation models, so this check establishes consistency relative to the simulated world.

### D. Computational limits

A breadth-first search costs $O(|N_t|+|E_t|)$, and target selection scans known entities. Event deduplication and checkpoint serialization also depend on accumulated history. Recovery validates the event chain. The prototype limits each mission to 4,096 grid cells, 256 doorway identifiers, and 2,048 actions.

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

Priority also requires a task-specific comparison. At an inspection event, the evaluator reconstructs the connected component of the current pose from free footprints observed up to that event. It intersects this component with the discovered, eligible, unchecked rooms. A western candidate in this intersection rules out inspecting a nonwestern room at that event. An undiscovered room or a room connected only through cells observed later cannot invalidate the choice retrospectively. This check constrains which room the robot inspects. It leaves the route to that room and the efficiency of exploration open to separate evaluation.

## V. Experimental Design

### A. Task and environment

We tested instruction revision (RQ1) and recovery after an unacknowledged action (RQ2) using one controlled Chinese instruction, translated below.

> Inspect every meeting room on this floor. Observe only from the doorway. Flag the room for review if someone is present or if you cannot see clearly. When energy runs low, return to the dock, recharge, and resume. Finally, return to the starting point and report the results.

An inspection required a confirmed stop at the designated doorway and a classification for that room. An occupied room, a closed door, or an indeterminate observation required a review flag. A correct report could therefore contain unresolved room conditions.

We derived three layouts, E2, Hall, and W2, from local occupancy masks in one site reconstruction. Each layout contained 40 × 31 cells. A 0.4 m cell was traversable only if all 16 constituent 0.1 m cells were traversable. We placed five meeting-room observation points and one distractor of another category per layout. Some rooms shared names. The controller knew its exact pose, the grid dimensions, dock location, and energy parameters. It received occupancy observations and structured room signs within a six-cell radius, subject to occlusion. The evaluator retained the full map and room inventory. It derived the required set from the scripted condition and world labels. It did not interpret free-form language. Discovery denotes the first observation containing a stable identifier.

Each move advanced one cell along a grid axis, required a known free 3 × 3 footprint, and consumed one energy unit. Initial energy was 50 units, capacity was 180, and the robot had to retain 10 units beyond the estimated cost of returning to the dock. Stationary observations consumed no energy. The decision service, HTTP frontier service, and SQLite journal ran on the host. A discrete simulator generated motion, stop confirmations, room observations, charging contact, and current samples. Each order had a budget of 2,048 actions and 120 s of host time.

### B. Paired interventions

We crossed two binary factors, instruction revision and process interruption, once per layout. Developers saw all three layouts. The initial layouts offered no inspection event with both a reachable western candidate and a reachable alternative elsewhere. We moved one Hall observation point to create this choice before collecting the 12 reported runs.

In revised orders, the simulator accepted the first move and held its effect pending while the station submitted five requests in sequence. It queried progress, excluded eastern meeting rooms, attempted to restore them using a stale revision, resubmitted the exclusion under its original request identifier, and prioritized western rooms. Only the exclusion and priority change advanced the revision. The accepted move retained revision 0. The external evaluator required revision 2 on subsequent admissions. We did not inject obsolete commands at the executor. The exclusion applied to inspections, leaving public corridors available for transit.

In interrupted runs, the station terminated the decision process after the first recharge had taken effect and before submitting its receipt. This happened at action 41 in W2 and 42 in E2 and Hall, well after the edits. The executor retained the result in memory. The station reopened the same journal through a new process, read the pending operation identifier, repeated the decision request, and queried the executor for the original result.

The evaluator reconstructed world events, checked admission and dialogue order against the journal, and compared the report with the required inspections. It shared the simulator's geometry and observation model. Shared modeling errors could therefore escape detection.

### C. Units of comparison and observable outcomes

We distinguish three comparisons. For the effect of instruction changes we fix the layout and interruption condition, then compare the selected entities and distance. The intervention jointly changes which rooms qualify and which room takes priority. For recovery we fix the layout and order, then change whether the decision process restarts. For the verification controls we hold each input record fixed across the rules. Only the first two comparisons involve executions of the policy. Each of the twelve executions contributes to both, so summing the number of comparisons would double count runs.

A trajectory comparison projects each action onto its target cell, type, revision, entity, residual energy, and observation outcome. We require equal sequence lengths and pairwise equality at every projected position. Run-specific event identifiers need to be unique and correctly referenced within a run. They need not match across runs. A matching trajectory therefore establishes behavioral agreement on the recorded fields. It does not imply identical process histories.

Two time scales are used. An observation at frame $k$ is available before the action producing receipt $k+1$. The simulated state can remain fixed while software handles several messages. We measure each dialogue round trip on the host from sending the request to receiving the answer. For recovery we measure the host interval $W$ from the first charging effect to confirmation of its receipt. Within a pair we compute $\Delta W=W_{\mathrm{restart}}-W_{\mathrm{steady}}$. We report the six differences and their median. We did not subtract a separate estimate of boot, storage, or communication overhead.

We take the order as the unit of completion. A room with an unresolved condition can still count as inspected when the robot stopped at the correct doorway, recorded the condition, and requested follow-up. This separates the completeness of the visit record from the certainty of the observation. A system claiming that all rooms were empty would fail the report check on the same trajectories.

## VI. Results

**Table I. Order outcomes.** Each condition covers three layouts. The last column counts new inspections after the first recharge.

| Revised | Restarted | Orders passed | Inspected / required | Flagged | New after recharge |
|---|---|---:|---:|---:|---:|
| No | No | 3/3 | 15/15 | 10 | 10 |
| No | Yes | 3/3 | 15/15 | 10 | 10 |
| Yes | No | 3/3 | 12/12 | 9 | 7 |
| Yes | Yes | 3/3 | 12/12 | 9 | 7 |

The 12 orders produced 3,754 actions comprising 3,676 moves, 54 inspections, and 24 simulated recharges. Each run discovered all six entities. No order repeated an inspection, and all 38 required review flags appeared in the reports.

### A. Effects of revised instructions (RQ1)

The eastern room first appeared at observation frame 124 in E2, 102 in Hall, and 113 in W2 under both revised conditions. Each discovery occurred after the exclusion and the first recharge. All six revised orders omitted the newly discovered eastern room from the inspection sequence and listed it as excluded. No new action was admitted under an obsolete revision.

**Table II. Inspection order and travel by layout.** Room identifiers are local. Each sequence occurred with and without a restart.

| Layout | Original sequence | Revised sequence | Moves, original → revised | Distance change |
|---|---|---|---:|---:|
| E2 | 52 → 14 → 28 → 73 → 96 | 52 → 14 → 28 → 73 | 264 → 264 | 0 m |
| Hall | 33 → 85 → 45 → 62 → 27 | 85 → 33 → 27 → 62 | 280 → 346 | +26.4 m |
| W2 | 65 → 92 → 49 → 07 → 15 | 65 → 92 → 49 → 15 | 342 → 342 | 0 m |

Only Hall had a revised inspection at which both western and nonwestern eligible rooms were known and reachable, once per revised run. The audit checked priority at inspections, without grading every intermediate routing decision. The first inspection switched from central room 33 to western room 85. Despite inspecting one fewer room, the robot traveled 66 additional cells, an increase of 23.6%. The two edits occurred together, so this comparison cannot isolate the cost of prioritization.

![Hall event sequence and energy](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/trek06-fig-hall.png)

*Fig. 1. Revised Hall mission with a decision-process restart. Observations start at frame 0. Receipt k records the action taking the world from frame k−1 to k. The eastern exclusion persisted across restart and applied when room 45 first appeared. Energy is shown after each action. The horizontal axis measures actions, so recharge duration and downtime cannot be read from it.*

### B. Recovery and timing (RQ2)

All six interrupted runs recovered the pending operation with one executor query each. Repeating the decision request issued no further command. Within each pair, the target cell, action type, revision, entity, residual energy, and observation outcome matched at every step. We excluded run-specific identifiers and host timestamps from this comparison.

**Table III. Selected action receipts from the revised Hall run with interruption.** Receipt numbering starts at 1. Observation frames start at 0.

| Receipt | Event | Consequence |
|---:|---|---|
| 1 | First move completed | Two accepted edits govern subsequent actions |
| 7 | Western room 85 closed | Flagged for review |
| 15 | Central room 33 clear | Two inspections recorded |
| 42 | First recharge completed before interruption | Both inspections retained on recovery |
| 70 | Western room 27 indeterminate | First new inspection after recovery |
| 94 | Northern room 62 occupied | Fourth required inspection completed |
| 215 | Second recharge completed | Exploration and return continued |
| 352 | Robot returned to start | Report included three review flags and one exclusion |

In this run, 257 of 346 moves occurred after the last required inspection. These moves included exploration, travel to the dock, and return to the start.

We measured the interval from the first charging effect to acknowledgment. Relative to uninterrupted runs (Fig. 2), the six paired increases ranged from 202.261 to 253.678 ms, with a median of 235.651 ms. This interval includes process recreation, journal reopening, request replay, lookup, and acknowledgment. Maximum host round trips for exclusion and prioritization were 15.974 and 28.170 ms, respectively, over six requests each. The simulator held the first move pending. These measurements do not establish response or braking latency during physical motion. Fixed run order and host load may affect timing. All four conditions reached the same success ceiling on three development layouts, precluding claims of comparative superiority or generalization to unseen buildings.

![Paired confirmation intervals](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/images/trek06-fig-pairs.png)

*Fig. 2. Host time from the first simulated charging effect to acknowledgment. Each row matches a continuous run with a restarted run on the same layout and order. The difference includes process recreation, replay, lookup, and acknowledgment.*

## VII. Verification Controls

### A. Detecting incorrect deliveries despite valid actions (RQ3)

We retained the three revised, interrupted runs as positive controls and constructed five erroneous variants per run after the experiment. For action changes, we renumbered operations and replayed the sequence in the simulator to regenerate observations and receipts. These variants retained the original report. Rule C rejected the altered visits before comparing reports. For report changes, we kept the original trajectory. The event substitution copied an identifier, creating a duplicate.

Rule A checked world consistency, clearance, energy, receipts, and return to origin. Rule B also matched the inspection count to the evaluator's target count. Rule C reconstructed the effective entity set and checked discovery order, revisions, priority, progress across charging, and the association between each observation, operation, event, and report entry.

**Table IV. Records accepted by each rule.** Each input class contains three records. Only the unmodified records should pass.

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

The duplicated event identifier is detectable even by a uniqueness check. A permutation of two distinct event identifiers would preserve uniqueness. Such a permutation motivates a stronger diagnostic in which the evaluator must check the assignment of each event to a specific observation. We did not include that corruption in Table IV. Likewise, a positive control with a legitimate revisit would require a different definition of an inspection obligation.

## VIII. Discussion

### A. What the paired traces establish

In Hall the simulator reported the eastern identifier for the first time at observation 102. The user had excluded eastern rooms at observation 0, and the decision service had recovered from an interruption at receipt 42. The subsequent exclusion is consistent with a persistent condition on future discoveries. An implementation that deletes only currently visible targets would have had no eastern entry to delete. A planner that reconstructs all active instructions from history could also pass this test. Distinguishing those approaches requires a matched comparison.

Figure 1 shows another ordering that matters for verification. The last inspection was complete at receipt 94. The eastern identifier appeared eight frames later. Ending the record at the final successful inspection would remove the very observation that tests whether the exclusion still applies. A truncated trajectory could therefore agree with the complete trajectory on every inspected room yet leave the handling of future discoveries untested.

### B. Where the additional travel occurs

Returning earlier from a shorter list of inspections would be desirable, but the decision service never receives that list. To separate the progress that an evaluator can verify from the work that remains for the robot, we performed a post hoc analysis of the recorded actions. Denote by $\ell$ the last required inspection receipt in a successful run. Let $M_{\leq\ell}$ count moves through that receipt and $M_{>\ell}$ count all subsequent moves. Their sum is the total number of moves. Neither term counts stationary inspections or charges. We determine $\ell$ retrospectively from the required set and the visit sequence. It is unavailable as a stopping signal to the policy.

**Table V. Movement before and after the last required inspection.** Each row describes both members of one restart pair. The common column counts moves up to the last inspection of the four rooms required by both instructions. The final column counts actions from the first charging receipt to the next inspection, excluding that charge and including the inspection.

| Layout | Order | Last receipt | Moves through last | Moves after last | Moves through common rooms | Next inspection gap |
|---|---|---:|---:|---:|---:|---:|
| E2 | Original | 135 | 129 | 135 | 61 | 14 |
| E2 | Revised | 66 | 61 | 203 | 61 | 14 |
| Hall | Original | 112 | 106 | 174 | 106 | 29 |
| Hall | Revised | 94 | 89 | 257 | 89 | 28 |
| W2 | Original | 164 | 158 | 184 | 158 | 24 |
| W2 | Revised | 141 | 136 | 206 | 136 | 24 |

Hall reached the last required inspection with 17 fewer moves under the revised order, yet made 83 more moves after it. The net increase was 66 moves. The earlier milestone and longer trip are compatible because the external evaluator knows when the last eligible room has been observed, whereas the controller still needs to explore and return. An operator interested in the first availability of all required observations and an operator interested in the time until the robot is available for a new task may consequently rank the same two records differently. The counts quantify movement, not elapsed time.

The milestone itself changes when an instruction removes a room. In E2 the last inspection under the original order was the eastern room. Removing that room moved the boundary forward by 68 moves without changing the total. To check sensitivity to this change of membership, we identified the intersection of required entities across the two orders in each layout. We then counted moves until the last member of this common set was inspected in each trace. Both E2 orders reached the same four rooms in 61 moves. In Hall the count fell from 106 to 89 and in W2 from 158 to 136. The original routes still included any additional work done before that milestone. This comparison aligns the identities of the four rooms, without holding their order or the intervening route fixed.

In W2, room 15 first appeared in observation 22 under both instructions. It was inspected at receipt 164 under the original order and receipt 141 under the revised order. Simply removing one inspection receipt cannot explain a difference of 23 actions. The motion prefix shortened by 22 moves, with a compensating increase in subsequent travel. A comparison based only on total distance would miss that redistribution.

The last column provides a second check on progress after the interruption. A recovered acknowledgment can clear an outstanding operation while leaving the mission unable to continue. In the revised orders the next inspection followed the first charge by 14, 28, and 24 actions in E2, Hall, and W2, respectively. In Hall the first inspection after charging concerned different rooms in the two orders. Comparing this gap across instructions therefore does not control for the next target. The comparison across restart conditions within an order does control for that target and all recorded actions. No wall-clock estimate of physical recovery follows from these action counts.

### C. Failure boundaries

Preserving progress and avoiding duplicate effects are separate objectives. A system that always stops after interruption can avoid repetition while failing to deliver. One earlier four-stop loopback test illustrates the distinction [27]. When a lost receipt coincided with invalidation of the fourth stop, the system halted after two stops, with no duplicate dispatch and one intervention. This historical example used scripted positions and a preset itinerary. It contributes no trials to Tables I–IV.

Our interruption occurred after a simulated charge, with the decision journal and executor record intact. The experiment does not establish recovery when both participants lose state, when an action is still physically unfolding, or when the user changes a requirement during reconciliation. In those cases progress may require new observations or assistance.

### D. Limits of the evidence

All layouts came from one development site. We used one scripted instruction and fixed edit timing. Because the same code and layouts recur across conditions, individual rooms, actions, and runs cannot serve as independent samples of performance on unseen buildings. The four conditions vary events rather than competing algorithms. We report descriptive counts and paired differences, without a population success estimate.

The experiment supplies exact pose, stable entity identifiers, simulated stop flags, and deterministic outcomes. It leaves perception errors, natural dialogue, real battery behavior, safety during motion, and independent physical inspection untested. The predicates for valid effects would also change for a delivery or manipulation task. Once an object has been grasped, changing its destination and changing the object impose different obligations. An evaluation of such tasks must establish physical custody and release in addition to the target identity.

## IX. Conclusion

We studied whether a robot inspection still satisfies its instructions when the user changes the scope before a relevant object is visible and the decision process later loses confirmation of a completed operation. In the tested layouts the revised inspections respected the exclusion, and restarting preserved each paired action sequence. The Hall case exposed a travel cost associated with the combined edits. Controlled errors showed that correct visit counts can coexist with incorrect objects or evidence. These results motivate testing verification against matched replanning systems and independently observed physical outcomes.

## Data Availability

The [companion archive](https://raw.githubusercontent.com/wiki/SUSTechWLA/edge-agent-ros/downloads/Trek-Paper-Wiki06.zip) contains de-identified action, discovery, dialogue, trial, and verification-control tables and a Python program for reproducing descriptive statistics. It omits full occupancy maps, local observation frames, private deployment state, and the raw decision journals. The public programs check the released fields underlying Tables I–V and regenerate the plots from released fields. They cannot reconstruct collision checks or re-execute the decision service.

## Acknowledgment

OpenAI Codex assisted with drafting and translation throughout Sections I–IX, literature identification in Section II, experimental harness code for Sections IV–VII, and scripts for the statistical checks and plots in Sections VI–VIII. The plots use the archived trial data. Author approval, disclosure review, and funding acknowledgments remain pending.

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
