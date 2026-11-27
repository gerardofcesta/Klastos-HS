# PERIO Deterministic Liquid Scheduling Specification — Klastos HS

## 1. Scheduling State Machine & Slot Lifecycle

Each schedulable unit $u \in \mathcal{U}$ transitions deterministically across four states without silent data loss:

```mermaid
stateDiagram-v2
    [*] --> UnplacedTray : Syllabus / Skill Tree Decomposition
    UnplacedTray --> ScheduledLiquid : PERIO 30-Day Auto-Solver
    UnplacedTray --> PinnedFixed : Manual Drag / Side-Panel Assignment
    ScheduledLiquid --> PinnedFixed : User Lock
    ScheduledLiquid --> UnplacedTray : Horizon Reflow / 1-Click Unpin (5s Undo)
    PinnedFixed --> UnplacedTray : Explicit Unpin (clear_slot + 5s Undo)
    ScheduledLiquid --> CompletedSRS : Focus Block Finished -> Enqueue SRS Review
    PinnedFixed --> CompletedSRS : Focus Block Finished -> Enqueue SRS Review
    CompletedSRS --> ScheduledLiquid : Next Retention Interval Due (d_k days)
```

---

## 2. Deterministic Slot Allocation Priorities

Over a rolling horizon $H = \{d_0, d_1, \dots, d_{29}\}$, available daily capacity $C(d)$ is partitioned in strict priority order:

1. **Hard Immutable Commitments:** Fixed weekly lectures, work shifts, protected meal windows (`lunch_break`), and rest days (`sunday_rest`).
2. **Scheduled Resistance/Athletic Sessions (`GYM`):** Placed in user-designated training slots; triggers a **post-workout recovery window** ($\Delta t_{\text{recovery}}$) where high-cognitive-strain tasks ($w_{\text{cog}} \ge \tau$) are penalized in favor of lighter review or skill blocks.
3. **Due Spaced-Repetition Reviews (`SRS`):** Active recall items reaching their scheduled retention date $d_{\text{due}} \le d$, preventing memory decay backlogs.
4. **Skill-Maintenance Quotas:** Enforces `min_skill_blocks_per_week` across active 3-level language/technical skill trees so long-term competencies never stall during exam peaks.
5. **Deadline-Weighted Backlog Allocation:** Remaining free focus slots are filled using urgency-weighted topological ordering over course milestones while preserving prerequisite sequence order.
