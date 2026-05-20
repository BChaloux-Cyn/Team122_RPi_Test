# The FRC Build System — Gradle, Maven, and GradleRIO

## What problem a build system solves

A build system answers one question: given a set of source files, how do I produce a runnable artifact? For an FRC robot that means: given `.cpp` and `.h` files, produce a binary that runs on a specific target platform (RoboRio or SystemCore). The naive approach — a shell script that calls `g++` on everything — works but runs everything every time and has no concept of dependencies between files. Gradle's answer is a directed acyclic graph of tasks where each task declares what it reads (inputs) and what it produces (outputs), and only runs when its inputs have changed.

---

## The three files in every GradleRIO project

### `gradle-wrapper.properties`
Declares which version of Gradle itself to use. The `gradlew` / `gradlew.bat` script reads this and downloads that exact Gradle version on first run, caching it at `~/.gradle/wrapper/dists/`. This is why the first build on a new machine takes longer — it is downloading Gradle itself, not just your code's dependencies.

```properties
distributionUrl=https://services.gradle.org/distributions/gradle-8.11-bin.zip
```

### `settings.gradle`
Runs before anything else. Its job is to tell Gradle where to find the GradleRIO plugin before evaluating `build.gradle`. On Windows it points at the local WPILib installation:

```groovy
def frcHome = new File("C:\\Users\\Public\\wpilib\\2026")
maven { url = new File(frcHome, 'maven') }
```

When the season year changes (`frcYear = '2026'` → `'2027'`), this single line shifts the entire toolchain — Gradle will look for plugins in the 2027 WPILib installation instead. This is the first file to change when migrating to a new WPILib season.

### `build.gradle`
The actual build definition. Three blocks matter:

```groovy
// 1. Which plugin version to load
id "edu.wpi.first.GradleRIO" version "2026.2.1"

// 2. Where the robot deploys to
roborio(getTargetTypeClass('RoboRIO')) {
    team = project.frc.getTeamNumber()  // reads from .wpilib/wpilib_preferences.json
}

// 3. What gets compiled and linked
sources.cpp {
    source {
        srcDir 'src/main/cpp'
        include '**/*.cpp', '**/*.cc'   // glob: all C++ files, recursively
    }
    exportedHeaders {
        srcDir 'src/main/include'       // adds -I flag to every compile invocation
    }
}
wpi.cpp.vendor.cpp(it)   // reads vendordeps/*.json and wires in all vendor libraries
wpi.cpp.deps.wpilib(it)  // wires in WPILib itself
```

Gradle finds source files by walking `src/main/cpp/` and matching the glob pattern. Adding a new `.cpp` file to that directory makes it visible to the next build automatically — individual files are never registered manually.

---

## What Maven is

Maven is not a build tool. It is a **repository format and coordinate system** — a structured directory of files organized by three coordinates: `groupId`, `artifactId`, and `version`. A Maven repository looks like this on disk:

```
maven/
└── com/ctre/phoenix6/
    └── wpiapi-cpp/
        └── 26.1.0/
            ├── wpiapi-cpp-26.1.0-headers.zip       ← C++ headers
            ├── wpiapi-cpp-26.1.0-linuxathena.zip   ← compiled binary for RoboRio
            └── wpiapi-cpp-26.1.0.pom               ← metadata
```

When Gradle needs a library it constructs that path from the three coordinates, checks if the file is already in `~/.gradle/caches/`, and downloads it from the declared URL if not. The WPILib installer pre-populates `C:\Users\Public\wpilib\2026\maven\` with everything WPILib itself needs, which is why builds work offline after initial setup.

---

## How vendordeps work

Each file in `vendordeps/` is a JSON declaration of one vendor library. It tells GradleRIO:
- Where to find the Maven repository for this library
- The groupId/artifactId/version of each artifact it needs
- Which platforms each artifact is valid for
- Whether to use it in hardware simulation mode or software simulation mode

```json
{
    "mavenUrls": ["https://maven.ctr-electronics.com/release/"],
    "cppDependencies": [{
        "groupId": "com.ctre.phoenix6",
        "artifactId": "wpiapi-cpp",
        "version": "26.1.0",
        "libName": "CTRE_Phoenix6_WPI",
        "headerClassifier": "headers",
        "binaryPlatforms": ["linuxathena"],   // only links on RoboRio
        "simMode": "hwsim"
    }]
}
```

The `binaryPlatforms` field is why one JSON file works for both deployment and simulation. When building for `linuxathena` (RoboRio), Gradle downloads and links the hardware binary. When building for `desktop` (simulation), it uses the `simMode: "swsim"` entries instead.

The `wpi.cpp.vendor.cpp(it)` call in `build.gradle` processes every JSON file in `vendordeps/`, resolves all Maven coordinates, downloads missing artifacts, extracts their headers, and adds `-I` and `-l` flags to every compile and link invocation automatically.

---

## The three phases Gradle runs every time

**1. Initialization** — `gradlew` starts, downloads Gradle if needed, reads `settings.gradle` to locate plugins.

**2. Configuration** — Every `build.gradle` is evaluated. No compilation happens. Gradle constructs the complete task graph: every task, its inputs, its outputs, and its dependencies on other tasks. Calls like `wpi.cpp.deps.wpilib(it)` run here, adding include paths and library flags to the compile model.

**3. Execution** — Gradle traverses the task graph in dependency order, skipping any task whose inputs and outputs have not changed since the last run (incremental build).

---

## The task graph for a C++ robot project

```
[*.cpp source files]
        │
        ▼
compileRoborioRelease*Cpp
  → arm-frc2026-linux-gnueabi-g++ -c [flags] Robot.cpp -o build/obj/Robot.o
  → arm-frc2026-linux-gnueabi-g++ -c [flags] SwerveDrive.cpp -o build/obj/SwerveDrive.o
  → ... one task per source file ...
        │  outputs: build/obj/**/*.o
        ▼
linkRoborioReleaseFrcUserProgram
  → arm-frc2026-linux-gnueabi-g++ build/obj/*.o
        -lCTRE_Phoenix6_WPI -lREVLib ...
        -o build/exe/frcUserProgram
        │  output: build/exe/frcUserProgram
        ▼
deployFrcUserProgram
  → SSH to 10.1.22.2
  → copy binary to /home/lvuser/frcUserProgram
  → restart robot process
```

Each arrow is a `dependsOn` relationship. Gradle determines this ordering automatically from declared inputs and outputs — the linker needs `.o` files which the compiler produces, so compile must run first. If only `Robot.cpp` changed, only `Robot.o` is recompiled. The linker still runs because one of its inputs changed.

---

## How the toolchain works

Gradle's `cpp` plugin knows how to model C++ compilation abstractly. A toolchain tells it which actual binaries to call. GradleRIO registers a toolchain for each platform target:

| Platform | Toolchain | Location |
|----------|-----------|----------|
| `linuxathena` (RoboRio) | `arm-frc2026-linux-gnueabi-g++` | `C:\Users\Public\wpilib\2026\roborio\bin\` |
| `systemcore` (2027) | `aarch64-buildroot-linux-gnu-g++` | `C:\Users\Public\wpilib\2027\systemcore\bin\` |
| `desktop` (simulation) | your machine's native `g++` or MSVC | system PATH |

The cross-compilers are downloaded by the WPILib installer. When GradleRIO registers the toolchain during configuration, it points at the correct compiler binary for the target platform. Every compile task then invokes that binary with flags assembled from the source set, WPILib headers, and vendor library headers.

---

## What changes when migrating to WPILib 2027 / SystemCore

The version number is the key that unlocks the new toolchain, but a few manual changes are also required.

### Automatic (driven by version number)
- `settings.gradle` year change pulls in the 2027 GradleRIO plugin
- GradleRIO 2027 knows about SystemCore and registers its toolchain
- Cross-compiler changes from 32-bit ARM (`arm-*-gnueabi`) to 64-bit ARM (`aarch64-buildroot-linux-gnu`)
- WPILib headers and libraries update to 2027 API

### Manual changes required

| File | Change |
|------|--------|
| `settings.gradle` | `frcYear = '2026'` → `'2027'` |
| `build.gradle` | GradleRIO version `"2026.2.1"` → `"2027.x.x"` |
| `build.gradle` | `roborio(getTargetTypeClass('RoboRIO'))` → `systemcore(getTargetTypeClass('SystemCore'))` |
| `vendordeps/*.json` | Replace every JSON with the vendor's 2027-compatible release |

The vendordep JSON files are independent of the WPILib version — each vendor publishes their own JSON for each season. As of WPILib alpha-6, no vendor (CTRE, REV, PathPlanner) has published a compatible JSON for alpha-5/6. That is the current blocker for Phase 5 of the off-season plan.

---

## Key mental model

```
settings.gradle      → finds the GradleRIO plugin
build.gradle         → describes WHAT to build and WHERE to deploy
vendordeps/*.json    → declares WHICH external libraries to include
~/.gradle/caches/    → local disk cache of all downloaded Maven artifacts
C:\Users\Public\wpilib\<year>\maven\   → pre-cached WPILib artifacts (offline builds)
C:\Users\Public\wpilib\<year>\roborio\ → cross-compiler toolchain
```

Gradle assembles a compile command from all of these inputs and runs it. Adding a new vendor library means adding one JSON file to `vendordeps/` — Gradle handles the rest.
