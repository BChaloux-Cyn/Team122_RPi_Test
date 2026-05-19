# Team 122 Off-Season Development Plan

## Context

This plan was developed from a combined analysis of:
- **Rebuilt-2026** — Team 122's 2026 competition robot code (C++, WPILib 2026.2.1)
- **allwpilib** — WPILib source at v2027.0.0-alpha-6
- **SystemcoreTesting** — WPILib's 2027 SystemCore alpha coordination repo
- **systemcore-sdk** — Limelight SystemCore Beta 11 cross-compilation toolchain (aarch64)

The 2027 season introduces the **SystemCore** (Raspberry Pi CM5-based, built by Limelight) as a replacement for the RoboRio. The primary engineering challenge is that the FPGA-backed hardware timing of the RoboRio is replaced by general-purpose Linux threads — making software design decisions that were previously forgiving into correctness requirements.

---

## Foundational Themes

These are not phases. They are disciplines that apply to every task in this plan.

### Theme 1: Design Before Code

Every objective starts with a design artifact, not a source file. The artifact depends on the task:
- A **dependency graph** before threading decisions
- A **state machine diagram** before implementing a subsystem
- A **class interface** before splitting a God object
- A **thread ownership map** before adding any synchronization primitive
- A **data flow diagram** before wiring NetworkTables topics

By the time a team member opens a `.cpp` file, every significant decision has already been made and reviewed. Code review catches implementation mistakes, not design mistakes.

### Theme 2: Quantify Before Optimizing

You cannot improve what you have not measured. Every optimization task in this plan — threading, motion profiling, CAN tuning, SysId — must be preceded by a baseline measurement. WPILib provides the tools. They get integrated at the start of Phase 1 and are never removed.

---

## WPILib Measurement Tools

These tools should be integrated into the codebase from Phase 1 onward and treated as permanent infrastructure, not debugging aids.

### `frc::Tracer` / `ScopedTracer`
Measures wall time between named checkpoints within a loop. Primary tool for finding where loop time goes.

```cpp
// In Periodic():
m_tracer.ResetTimer();
UpdateOdometry();
m_tracer.AddEpoch("Odometry");
UpdateVisionPose();
m_tracer.AddEpoch("Vision");
RunPID();
m_tracer.AddEpoch("PID");
m_tracer.PrintEpochs();
// Logs: "Odometry: 1.2ms, Vision: 4.8ms, PID: 0.3ms"
```

Add `Tracer` epochs to every subsystem `Periodic()` from day one — not when a problem is suspected.

### `Watchdog` (built into `TimedRobot`)
Fires when a loop overruns its allotted time and prints which function was executing at the time. Most teams ignore this output. The objective is zero watchdog overruns under normal operation. Any overrun is a bug to fix, not a warning to dismiss.

```cpp
AddPeriodic([this] {
    GetWatchdog().AddEpoch("SwervePeriodic");
    m_swerveDrive.Periodic();
}, 20_ms);
```

### `DataLogManager` + `wpi::log::DataLog`
Binary structured logging at high frequency. Every subsystem's key state — setpoints, measurements, outputs, mode flags — should be logged. The log file is the primary debugging tool, not the DS console.

### `RobotController::GetCANStatus()`
Returns CAN bus utilization percentage, off-nominal count, and error counts. Log this every loop. Before touching status signal rates, establish what utilization actually looks like.

### `frc::Timer::GetFPGATimestamp()`
Microsecond-resolution clock for bracketing specific operations directly in code.

```cpp
auto start = frc::Timer::GetFPGATimestamp();
auto result = baseLinkSubscriber.GetAtomic();
auto elapsed = frc::Timer::GetFPGATimestamp() - start;
frc::SmartDashboard::PutNumber("ROS2BridgeLatency_us",
    elapsed.convert<units::microseconds>().value());
```

### AdvantageKit + AdvantageScope
AdvantageKit wraps all I/O behind a logging layer enabling full match replay from logs alone. AdvantageScope visualizes those logs. These are already installed — the objective is to use them as the primary telemetry system from the start, not retrofit them later.

---

## Objectives

| Priority | Objective | Rationale |
|----------|-----------|-----------|
| 1 | SysId all actuated subsystems | Biggest single control quality improvement; all feedforward constants in Rebuilt-2026 are hand-tuned |
| 2 | Understand the build system (Gradle → Bazel) | Foundational; unblocks everything else |
| 3 | Implement dev containers | Reproducible environment across the team; prerequisite for CI and SystemCore cross-compilation |
| 4 | Multithreaded programming and its pitfalls | Critical for SystemCore; latent race conditions exist in Rebuilt-2026 today |
| 5 | Onboard motion profiling (MotionMagic / Smart Motion) | Offloads profiling from RoboRio CPU to motor controllers running at 1kHz |
| 6 | CANivore status signal tuning | Low effort; team is on CANivore but using default signal rates |
| 7 | Replace custom BallisticsInterpolator | 100+ lines of custom interpolation; WPILib has `InterpolatingDoubleTreeMap` |
| 8 | Fix blocking file I/O | CSV read/write happens synchronously on main thread during `DisabledInit()` |
| 9 | Refactor Turret God object | Turret owns motor control, ballistics, vision aiming, and NetworkTables — untestable as-is |
| 10 | Trigger pattern migration | Several commands poll state in `Execute()` instead of using one-shot Triggers |
| 11 | Port to WPILib 2027 / SystemCore | The vehicle for applying all of the above on the new platform |

---

## Task Progression

### Phase 1 — Tooling, Infrastructure & Measurement Foundation (3–4 weeks)

Every task in this phase begins with a written plan describing what will change and why, before any code is written.

#### Build System
1. Before touching `build.gradle`: draw a diagram of the dependency graph — vendordeps, Maven artifacts, WPILib plugins, cross-compilation toolchain. Understand what exists before changing anything.
2. Read through `build.gradle` and `settings.gradle` in `Rebuilt-2026` — understand every block
3. Trace vendordep resolution: understand how `vendordeps/*.json` files are consumed by GradleRIO and resolved against Maven
4. Add a custom Gradle task (e.g., emit a CAN ID manifest at build time)
5. Read WPILib's `buildSrc/` in `allwpilib` — understand how the cross-compilation toolchain is wired together
6. Explore Bazel: read `MODULE.bazel` and `BUILD.bazel` in `allwpilib`; run a simple Bazel build target

#### Dev Containers
7. Before writing the container: write down every tool, compiler, and environment variable the dev environment requires. This becomes the spec for the `Dockerfile`.
8. Create `.devcontainer/devcontainer.json` for `Rebuilt-2026` using the official WPILib base image
9. Add the SystemCore aarch64 cross-compiler from the downloaded SDK
10. Verify a full build runs inside the container on a clean machine
11. Push to GitHub and confirm GitHub Actions builds using the container (CI baseline)

#### Measurement Integration — before any optimization work
12. Add `frc::Tracer` epochs to every subsystem `Periodic()` in `Rebuilt-2026` and log each epoch to `DataLogManager`
13. Enable Watchdog epoch tracing on all `AddPeriodic()` callbacks
14. Log `RobotController::GetCANStatus()` every loop to establish a CANivore utilization baseline
15. Log `frc::Timer::GetFPGATimestamp()` brackets around the ROS2Bridge `GetAtomic()` call in Turret — get actual latency numbers
16. **Run the robot through a typical match routine and collect the baseline log. This is the before state. Every subsequent optimization must demonstrate improvement against it.**

#### SysId
17. Set up SysId on a bench motor — characterize one TalonFX through the full routine
18. Record and analyze results; replace one feedforward constant set; measure before/after tracking error in the log

---

### Phase 2 — Multithreading (3–4 weeks)

#### Part A: Concepts
19. Study the difference between **concurrency** (threads taking turns on one core; interleaved, not simultaneous) and **parallelism** (threads running simultaneously on separate cores). Understand which one `AddPeriodic()` gives you and under what conditions.
20. Learn the classic pitfalls: **race conditions**, **deadlocks**, **priority inversion**, **spurious wakeups**, **false sharing** (two threads modifying different variables that share a cache line)
21. Learn C++ synchronization primitives: `std::atomic<>`, `std::mutex`, `std::lock_guard`, `std::condition_variable`
22. Read WPILib's `Notifier` implementation in `allwpilib` — understand the timing guarantees it makes and does not make

#### Part B: Splitting a Single-Core Application into Multiple Threads

The starting point is the robot's single main loop doing everything sequentially. The skill is identifying where threading helps and restructuring without introducing bugs.

**Design first:**

23. Before touching any code, draw a **data flow diagram** of the current robot loop — every piece of state read or written in each subsystem's `Periodic()`, with arrows showing dependencies. This diagram determines what can be safely threaded.
24. From that diagram, identify **blocking work**: file I/O, network calls, anything with variable latency. Mark these as candidates for background threads.

**Implement and measure:**

25. Apply producer-consumer to the vision pipeline: a background thread produces pose measurements, the drive thread consumes them. Design the interface (what data crosses the boundary, protected by what primitive) before writing the thread.
26. Move CSV file I/O to a background `std::thread` — simplest real example from the existing code
27. Use `frc::Timer::GetFPGATimestamp()` to timestamp thread wake-up times and measure actual jitter against the Phase 1 baseline
28. Add `std::atomic<>` or `std::mutex` to all shared state identified in task 23 — verify no overruns or data corruption under load

#### Part C: Multicore — Dividing Independent Work Between Cores

**Design first:**

29. From the data flow diagram in task 23, identify **genuinely independent subsystems** — ones with no shared state mid-computation. In Rebuilt-2026, candidates are: vision pose estimation, telemetry logging, LED updates. Swerve control is NOT independent — it depends on vision and driver input.
30. For each independent subsystem, decide whether parallelizing it is worth the cost (synchronization overhead, complexity). Apply **Amdahl's Law**: if a task takes 1ms of a 20ms loop, parallelizing it saves at most 1ms regardless of core count.
31. Design the **thread ownership map**: which thread owns which subsystem, what data crosses thread boundaries, and what mechanism protects each crossing. This is the design artifact that gets reviewed before any code is written.

**Implement and measure:**

32. Pin independent threads to specific cores using `pthread_setaffinity_np()` — do not let the OS scheduler decide
33. Use `top -H` or log per-thread CPU time to verify two threads are consuming two cores simultaneously
34. Measure loop timing before and after — confirm actual improvement against the Phase 1 baseline log

**Synthesis:**

35. Produce a final **dependency and thread ownership document** for `Rebuilt-2026`: which subsystems run on which threads, at what frequency, with what latency tolerance, and what data crosses which boundaries. This document travels with the codebase into Phase 5 and becomes the starting point for SystemCore thread design.

---

### Phase 3 — Apply Remaining Improvements to Rebuilt-2026 (2–3 weeks)

36. Replace `BallisticsInterpolator` with `InterpolatingDoubleTreeMap` — measure lookup latency before and after with `Tracer`
37. Run SysId on Wrist and Turret; replace all hardcoded feedforward constants; log tracking error before and after
38. Migrate Wrist to REV Smart Motion, Turret to CTRE MotionMagic — measure CPU utilization before and after in the DataLog
39. Configure CANivore status signal update rates explicitly — measure bus utilization before and after using `GetCANStatus()` log
40. Rewrite the `Shoot` command using a Trigger-based one-shot pattern

---

### Phase 4 — Architecture Refactor (2–3 weeks)

41. Design the Turret split on paper first: define the interface between `BallisticsCalculator`, `VisionAimingController`, and the motor control layer before writing any code
42. Write unit tests for the existing ballistics behavior before extracting — use them to verify the behavior is preserved after refactoring
43. Extract `BallisticsCalculator` from Turret
44. Extract `VisionAimingController` from Turret
45. Design fallback states explicitly (what happens when a motor disconnects? when vision times out?) before implementing watchdog behavior

---

### Phase 5 — Port to WPILib 2027 / SystemCore (4–6 weeks, gated on vendor library releases)

46. Update dev container to WPILib 2027 alpha — the entire team switches over at once via a single container update
47. Port the thread ownership document from task 35 to the new platform. On SystemCore's quad-core ARM Cortex-A76, revisit which work to parallelize — more cores are available, but without the FPGA's hardware timing, software thread priority is the only mechanism for determinism.
48. Apply `SCHED_FIFO` and `pthread_setaffinity_np()` explicitly from the start — on SystemCore, these replace what the FPGA handled implicitly on the RoboRio
49. Integrate `frc::Tracer` and `DataLogManager` from the first commit — measure before any other optimization
50. Remap CAN bus names (`NKCANivore` → `can_s0`); remove deleted APIs (`SwerveControllerCommand`, `HolonomicDriveController`); rebuild clean
51. Re-run SysId on the new platform — SystemCore's different electrical characteristics may shift feedforward constants
52. Monitor vendor library releases (Phoenix 6 / REVLib alpha-5/6 support is the current blocker); validate on SystemCore hardware when available

---

## Key Findings from Code Audit (Rebuilt-2026)

### What the team did well
- Correct use of `SwerveDrivePoseEstimator` with dual-camera vision fusion
- Proper `DataLogManager` initialization and power telemetry logging
- CANivore bus used correctly — all swerve devices and Pigeon2 on dedicated bus
- `AddPeriodic()` used with intent to parallelize subsystem work
- AdvantageKit and DataLogManager integrated

### Specific issues to fix
| Issue | File | Priority |
|-------|------|----------|
| All feedforward constants are hand-tuned, not SysId-derived | `Turret.h`, `Wrist.h`, `Elevator.h` | High |
| CSV file I/O blocks main thread during `DisabledInit()` | `Robot.cpp:108–120` | High |
| Custom trilinear interpolation reimplements `InterpolatingDoubleTreeMap` | `BallisticsInterpolator.h` | Medium |
| No synchronization around shared state in `AddPeriodic()` threads | `Robot.cpp:291–300` | Medium |
| `Shoot` command re-sets state every 20ms instead of on change | `Shoot.cpp:18–26` | Medium |
| Magic polynomial coefficients with no documented origin | `Turret.cpp:342–345` | Medium |
| Turret subsystem owns motor control, ballistics, vision, and NetworkTables | `Turret.h:155–361` | Medium |
| ROS2Bridge `GetAtomic()` latency unmeasured | `Turret.cpp:142–143` | Low |
| CANivore status signal rates not configured | `SwerveModule.cpp:99–101` | Low |

### SystemCore migration notes
- `NKCANivore` CAN bus name must change to `can_s0` through `can_s4`
- `SwerveControllerCommand` and `HolonomicDriveController` were removed in WPILib 2027
- The FPGA (encoder counting, PWM generation, hardware interrupts) does not exist on SystemCore — these functions are handled by WPILib's HAL abstracting SmartIO, but real-time timing guarantees previously backed by hardware now require explicit `SCHED_FIFO` thread priority
- All vendor libraries (Phoenix 6, REVLib, PathPlannerLib, etc.) currently have no compatible release for WPILib alpha-5/6 — monitor for updates before committing to the port

---

## Reference: Cloned Repositories

| Directory | Source | Purpose |
|-----------|--------|---------|
| `allwpilib/` | `wpilibsuite/allwpilib` @ `v2027.0.0-alpha-6` | WPILib C++ source for analysis |
| `SystemcoreTesting/` | `wpilibsuite/SystemcoreTesting` | Alpha/Beta coordination docs and vendor compat |
| `systemcore-sdk/` | `LimelightVision/systemcore-os-public` Beta 11 | aarch64 cross-compilation toolchain and sysroot |
| `Rebuilt-2026/` | `NASAKnights/Rebuilt-2026` | Team 122's 2026 competition robot code |
