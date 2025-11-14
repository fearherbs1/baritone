# CLAUDE.md - AI Assistant Guide to Baritone

This document provides a comprehensive guide for AI assistants working with the Baritone codebase. It explains the project structure, development workflows, architectural patterns, and conventions to help AI assistants navigate and contribute effectively to this repository.

## Project Overview

**Baritone** is a Minecraft pathfinding bot that uses A* pathfinding with custom optimizations for Minecraft's environment. It's designed as a library that can be integrated into Minecraft utility clients.

- **Language**: Java 8
- **Minecraft Versions**: 1.12.2 (primary), with support for 1.13.2-1.16.5
- **Build System**: Gradle with ForgeGradle 2.3
- **Current Version**: 1.2.15
- **License**: LGPL 3.0 (with anime exception)
- **Key Technologies**:
  - Mixin 0.7.11 (bytecode manipulation)
  - ForgeGradle (Minecraft mod development)
  - ProGuard (code obfuscation)
  - JUnit 4.12 (testing)

### What Baritone Does

Baritone is a sophisticated pathfinding bot that can:
- Navigate long distances intelligently using A* pathfinding
- Break and place blocks as part of pathing
- Mine specific blocks/ores
- Build structures from schematics
- Follow players or entities
- Farm crops automatically
- Execute complex movement (parkour, ladder climbing, falling with water buckets)
- Cache chunks for efficient long-distance navigation

## Repository Structure

```
baritone/
├── src/
│   ├── api/           # Public API (supported for external usage)
│   ├── main/          # Core implementation (internal)
│   ├── launch/        # Mixin integration and Minecraft hooks
│   ├── schematica_api/# Schematica mod integration
│   └── test/          # JUnit tests
├── buildSrc/          # Custom Gradle tasks
├── gradle/            # Gradle wrapper
├── scripts/           # Build scripts (ProGuard config)
├── .github/           # CI/CD workflows
├── build.gradle       # Main build configuration
├── settings.gradle    # Project settings
└── [Documentation files: README.md, FEATURES.md, USAGE.md, SETUP.md]
```

### Source Directory Breakdown

#### `src/api/` - Public API Layer

**Purpose**: Defines the public contract for external usage. This is the ONLY package that should be used by external code.

**Key packages**:
- `baritone.api` - Core entry points (`BaritoneAPI`, `IBaritone`, `Settings`)
- `baritone.api.behavior` - Behavior interfaces (pathing, look, movement)
- `baritone.api.cache` - World caching interfaces (chunks, waypoints, container memory)
- `baritone.api.command` - Command system with argument parsing
- `baritone.api.event` - Event system (listeners, events)
- `baritone.api.pathing` - Pathfinding interfaces (goals, movements, calculations)
- `baritone.api.process` - High-level task processes (Mine, Follow, Build, Farm, etc.)
- `baritone.api.schematic` - Building system
- `baritone.api.utils` - Utilities (positions, player context, rotations)

**Important**: When making API changes, ensure backward compatibility as external mods depend on this.

#### `src/main/` - Core Implementation

**Purpose**: Implements all API interfaces and contains the pathfinding engine.

**Key packages**:
- `baritone/` - Main classes (`Baritone.java`, `BaritoneProvider.java`)
- `baritone.behavior` - Behavior implementations (path execution, memory, inventory)
- `baritone.cache` - Chunk caching with 2-bit compression (AIR, SOLID, WATER, AVOID)
- `baritone.command` - Command implementations (36+ default commands in `defaults/`)
- `baritone.event` - Event bus (`GameEventHandler.java`)
- `baritone.pathing` - Pathfinding engine:
  - `calc/` - A* implementation (`AStarPathFinder.java`)
  - `movement/` - 8 movement types (ascend, descend, diagonal, parkour, pillar, etc.)
  - `path/` - Path execution
- `baritone.process` - Process implementations (8 process types)
- `baritone.utils` - Internal utilities and helpers

**Critical files**:
- `PathingBehavior.java` - Path calculation and execution orchestration
- `AStarPathFinder.java` - Core A* algorithm
- `MovementHelper.java` - Movement validation (largest utility, 25,748 chars)
- `Settings.java` - 1330 lines of configuration (~100 settings)
- `GameEventHandler.java` - Central event bus

#### `src/launch/` - Launch Layer

**Purpose**: Mixin integration for hooking into Minecraft without modifying base classes.

**Structure**:
- `BaritoneTweaker.java` - Entry point for Minecraft Forge/tweaker system
- `mixins/` - 24 Mixin classes hooking into:
  - Chunk loading and rendering
  - Player entity and controls
  - Network packets
  - Chat and tab completion
  - Block state and world state

**Mixin configuration**: `resources/mixins.baritone.json`

#### `src/schematica_api/` - Schematica Integration

Stub classes for interfacing with the Schematica mod for building.

#### `src/test/` - Test Suite

JUnit 4 tests covering:
- Cache functionality
- Pathfinding algorithms (A*, open sets)
- Goal calculations
- Movement costs
- Utility classes (positions, block types)

## Architectural Patterns

### 1. Service Provider Pattern

Baritone uses Java's ServiceLoader for dependency injection:
```
BaritoneAPI.getProvider() → ServiceLoader → BaritoneProvider → Baritone instances
```

- **API Entry Point**: `BaritoneAPI` (static accessor)
- **Provider Interface**: `IBaritoneProvider`
- **Implementation**: `BaritoneProvider` (registered in `META-INF/services/`)
- **Benefits**: Clean API/implementation separation, testability

### 2. Event-Driven Architecture

Central event bus pattern:
- **Event Bus**: `GameEventHandler`
- **Listeners**: Implement `IGameEventListener` or extend `AbstractGameEventListener`
- **Event Types**: Chat, Chunk, Packet, Path, Player, Render, Rotation, Sprint, Tick, World
- **Event Flow**: Minecraft → Mixins → GameEventHandler → Registered Listeners → Behaviors/Processes

### 3. Process System (Strategy Pattern)

High-level tasks are modeled as "processes":
- **Manager**: `PathingControlManager` (schedules processes by priority)
- **Interface**: `IBaritoneProcess`
- **Implementations**: 8 process types (Follow, Mine, Builder, Explore, Farm, CustomGoal, GetToBlock, Backfill)
- **Execution**: Only one process controls pathing at a time based on priority
- **Process Lifecycle**: Request control → Control granted → Set goal → Execute → Release control

### 4. Behavior System

Core behaviors respond to game events:
- **PathingBehavior** - Executes paths, manages segments
- **LookBehavior** - Controls camera rotation
- **MemoryBehavior** - Tracks world state, containers, death locations
- **InventoryBehavior** - Manages inventory and tools

Behaviors are always active, listening to events and maintaining state.

### 5. API/Implementation Separation

**Critical Principle**: Strict boundary between `baritone.api.*` (public) and `baritone.*` (internal)

- API defines interfaces and contracts
- Main implements concrete classes
- External code should NEVER import from `baritone.*` (only `baritone.api.*`)
- ProGuard obfuscates everything except API for distribution

### 6. Mixin Architecture

Uses SpongePowered Mixin for bytecode manipulation:
- Hooks into Minecraft at runtime without modifying base classes
- 24 mixins covering critical game systems
- Enables Baritone to receive game events and override behavior
- Configured in `mixins.baritone.json`

## Development Setup

### Prerequisites

- **Java**: Oracle JDK 8 (required - later versions may not work due to missing javax classes)
- **Git**: For version control
- **IDE** (optional): IntelliJ IDEA or Eclipse with Gradle support

### Setup Steps

1. **Clone the repository**:
   ```bash
   git clone https://github.com/cabaletta/baritone.git
   cd baritone
   ```

2. **Build the project**:
   ```bash
   ./gradlew build  # On Mac/Linux
   gradlew build    # On Windows
   ```

   This will:
   - Compile all source sets (api, main, launch, schematica_api, test)
   - Run tests
   - Run ProGuard obfuscation
   - Create 5 distribution artifacts in `dist/`

3. **Run tests only**:
   ```bash
   ./gradlew test
   ```

4. **IDE Setup**:
   - Import as Gradle project
   - Ensure Java 8 is configured
   - Gradle will configure source sets automatically

### Build Artifacts

Building creates 5 jars in `dist/`:
1. **baritone-api-VERSION.jar** - API with obfuscated internals (for mod integration)
2. **baritone-api-forge-VERSION.jar** - API packaged for Forge
3. **baritone-standalone-VERSION.jar** - Fully obfuscated (no other mods)
4. **baritone-standalone-forge-VERSION.jar** - Standalone packaged for Forge
5. **baritone-unoptimized-VERSION.jar** - Nothing obfuscated (development only)

### Gradle Tasks

Key tasks defined in `build.gradle`:
- `./gradlew build` - Full build with ProGuard
- `./gradlew test` - Run JUnit tests
- `./gradlew proguard` - Run ProGuard obfuscation only
- `./gradlew createDist` - Create distribution artifacts
- `./gradlew install` - Install to local Maven repository

## CI/CD

GitHub Actions workflows in `.github/workflows/`:

### `gradle_build.yml` - Build Workflow
- Triggered on: Push, Pull Request
- Uses: JDK 8, Ubuntu
- Steps: Checkout → Setup Java → Build → Archive artifacts + mappings

### `run_tests.yml` - Test Workflow
- Triggered on: Push, Pull Request
- Uses: JDK 8, Ubuntu
- Steps: Checkout → Setup Java → Run tests

Both workflows must pass for PRs to be merged.

## Code Navigation Guide

### Finding Code by Functionality

| Task | Where to Look |
|------|---------------|
| **API changes** | `src/api/baritone/api/` - Start here, this is the contract |
| **Pathfinding algorithm** | `src/main/java/baritone/pathing/calc/AStarPathFinder.java` |
| **Path execution** | `src/main/java/baritone/behavior/PathingBehavior.java` |
| **Movement validation** | `src/main/java/baritone/pathing/movement/MovementHelper.java` |
| **Specific movement types** | `src/main/java/baritone/pathing/movement/movements/` (8 types) |
| **Command implementations** | `src/main/java/baritone/command/defaults/` (36+ commands) |
| **Process implementations** | `src/main/java/baritone/process/` (8 processes) |
| **Settings/configuration** | `src/api/java/baritone/api/Settings.java` |
| **Event handling** | `src/main/java/baritone/event/GameEventHandler.java` |
| **Minecraft hooks** | `src/launch/java/baritone/launch/mixins/` (24 mixins) |
| **Chunk caching** | `src/main/java/baritone/cache/` |
| **World scanning** | `src/main/java/baritone/cache/WorldScanner.java` |
| **Tests** | `src/test/java/baritone/` (mirrors main structure) |

### Key Entry Points

1. **Application Bootstrap**: `src/launch/java/baritone/launch/BaritoneTweaker.java`
2. **API Entry**: `src/api/java/baritone/api/BaritoneAPI.java`
3. **Main Instance**: `src/main/java/baritone/Baritone.java`
4. **Event Bus**: `src/main/java/baritone/event/GameEventHandler.java`

### Understanding the Flow

**User types command → Command execution:**
```
Chat event → Mixin intercepts → GameEventHandler → CommandManager →
Specific Command → Process activated → Goal set → PathingBehavior →
AStarPathFinder → Path calculated → Path executed
```

**Path calculation and execution:**
```
Process sets goal → PathingBehavior.path() → AStarPathFinder.calculate() →
Explores nodes → Generates movements → Validates costs → Returns path →
PathingBehavior executes segments → Input overrides → Player moves
```

## Common Development Tasks

### Adding a New Command

1. Create command class in `src/main/java/baritone/command/defaults/`
2. Extend `Command` class
3. Implement `execute()` and `getShortDesc()`
4. Add tab completion in `tabComplete()` if needed
5. Register in `DefaultCommands.java` constructor
6. Document in `USAGE.md`

**Example locations**:
- Command class: `src/main/java/baritone/command/defaults/GotoCommand.java`
- Registration: `src/main/java/baritone/command/defaults/DefaultCommands.java:62`

### Adding a New Setting

1. Add field to `Settings.java` in API with JavaDoc
2. Use `public Setting<Type>` pattern
3. Initialize with `new Setting<>(defaultValue)`
4. Document behavior and default value in JavaDoc
5. Setting will auto-save/load from `minecraft/baritone/settings.txt`

**Location**: `src/api/java/baritone/api/Settings.java`

**Example**:
```java
/**
 * Allow breaking blocks as part of pathing
 */
public Setting<Boolean> allowBreak = new Setting<>(true);
```

### Adding a New Process

1. Create class in `src/main/java/baritone/process/`
2. Implement `IBaritoneProcess` interface (from API)
3. Key methods: `isActive()`, `onTick()`, `isTemporary()`, `priority()`, `displayName()`
4. Register in `Baritone.java` constructor
5. Process gains control when `isActive()` returns true and priority is highest

**Example location**: `src/main/java/baritone/process/MineProcess.java`

### Adding a New Movement Type

1. Create class in `src/main/java/baritone/pathing/movement/movements/`
2. Extend `Movement` class
3. Implement cost calculation in constructor
4. Override `updateState()` for execution logic
5. Add movement generation in `Moves.java`

**Example**: `src/main/java/baritone/pathing/movement/movements/MovementParkour.java`

### Adding a New Goal Type

1. Create class in `src/api/java/baritone/api/pathing/goals/`
2. Implement `Goal` interface
3. Implement distance heuristic methods: `heuristic()`, `isInGoal()`, `toString()`
4. Goal is used by processes to define pathfinding target

**Example**: `src/api/java/baritone/api/pathing/goals/GoalBlock.java`

### Adding a Mixin

1. Create mixin class in `src/launch/java/baritone/launch/mixins/`
2. Annotate with `@Mixin(TargetClass.class)`
3. Use `@Inject`, `@Redirect`, etc. for hooking
4. Register in `src/launch/resources/mixins.baritone.json`
5. Test thoroughly - mixins can break Minecraft if incorrect

**Example**: `src/launch/java/baritone/launch/mixins/MixinEntityPlayerSP.java`

### Adding Tests

1. Create test class in `src/test/java/baritone/` (mirror main structure)
2. Use JUnit 4 annotations (`@Test`, `@Before`, etc.)
3. Test algorithmic logic, not Minecraft integration
4. Run with `./gradlew test`

**Example**: `src/test/java/baritone/pathing/movement/ActionCostsTest.java`

## Conventions and Best Practices

### Code Style

1. **Indentation**: 4 spaces (no tabs)
2. **Line Length**: No strict limit, but keep reasonable (~120 chars)
3. **Braces**: Opening brace on same line
4. **Naming**:
   - Interfaces: `IInterfaceName`
   - Classes: `ClassName`
   - Methods: `methodName` (camelCase)
   - Constants: `CONSTANT_NAME` (UPPER_SNAKE_CASE)
5. **Comments**:
   - JavaDoc for all public API methods and classes
   - Inline comments for complex logic
   - Explain WHY, not WHAT

### API Design Principles

1. **API Stability**: Never break backward compatibility in `baritone.api.*`
2. **Interface First**: Define interfaces in API, implement in main
3. **Documentation**: Comprehensive JavaDoc for all API elements
4. **Immutability**: Prefer immutable data structures in API
5. **Nullability**: Document null behavior clearly

### Performance Considerations

1. **Pathfinding**: Heavily optimized - be careful with changes
2. **Caching**: Chunk caching is critical for performance
3. **Threading**: Path calculation runs on separate thread pool
4. **Memory**: 2-bit chunk representation keeps memory usage low
5. **Settings**: Many performance knobs in `Settings.java`

### Git Workflow

1. **Branching**: Feature branches off `master`
2. **Commits**: Clear, descriptive commit messages
3. **PRs**: Must pass CI (build + tests)
4. **Code Review**: Expected for all changes
5. **Versioning**: Follows semantic versioning (1.2.15)

### Testing Philosophy

1. **Unit Tests**: For algorithmic logic (pathfinding, calculations, utilities)
2. **No Integration Tests**: Can't easily test Minecraft integration
3. **Coverage**: Focus on core pathfinding and movement logic
4. **Fast Tests**: Tests should run quickly
5. **Deterministic**: No flaky tests

### Documentation

1. **README.md**: Project overview and quick start
2. **FEATURES.md**: Detailed feature list and algorithm explanation
3. **USAGE.md**: Command reference and usage guide
4. **SETUP.md**: Installation and build instructions
5. **JavaDoc**: API documentation (generated at https://baritone.leijurv.com/)
6. **Code Comments**: For complex/non-obvious logic

## Important Files Reference

### Core Files to Understand

| File | Lines/Size | Purpose | Location |
|------|-----------|---------|----------|
| `Settings.java` | 1330 lines | All configuration settings | `src/api/java/baritone/api/Settings.java` |
| `Baritone.java` | 236 lines | Main instance, initializes all subsystems | `src/main/java/baritone/Baritone.java` |
| `PathingBehavior.java` | ~24KB | Path execution orchestration | `src/main/java/baritone/behavior/PathingBehavior.java` |
| `AStarPathFinder.java` | Large | Core A* algorithm | `src/main/java/baritone/pathing/calc/AStarPathFinder.java` |
| `MovementHelper.java` | 25,748 chars | Movement validation logic | `src/main/java/baritone/pathing/movement/MovementHelper.java` |
| `GameEventHandler.java` | 5,175 chars | Event bus implementation | `src/main/java/baritone/event/GameEventHandler.java` |
| `build.gradle` | 170 lines | Build configuration | `build.gradle` |
| `mixins.baritone.json` | ~100 lines | Mixin configuration | `src/launch/resources/mixins.baritone.json` |

### Configuration Files

- `build.gradle` - Gradle build configuration
- `settings.gradle` - Project name
- `scripts/proguard.pro` - ProGuard obfuscation rules
- `.github/workflows/*.yml` - CI/CD workflows
- `src/launch/resources/mixins.baritone.json` - Mixin definitions

### Documentation Files

- `README.md` - Project overview
- `FEATURES.md` - Feature list and pathfinding algorithm details
- `USAGE.md` - Command reference
- `SETUP.md` - Installation guide
- `CODE_OF_CONDUCT.md` - Community guidelines
- `LICENSE` - LGPL 3.0 license
- `CLAUDE.md` - This file (AI assistant guide)

## Understanding the Pathfinding Algorithm

Baritone uses A* with several key modifications for Minecraft:

### 1. Segmented Calculation
Traditional A* calculates until reaching the goal. Baritone calculates in segments because:
- Limited render distance (can't see entire path)
- Calculation timeout (prevent lag)
- Execution can start before full path is calculated

**End conditions**:
- Path reaches goal (ideal)
- Timeout reached (continues from best node)
- Edge of render distance (incremental cost backoff)

### 2. Incremental Cost Backoff
When calculation ends early, selects best node using varying coefficients:
- Finds best node by different metrics
- Picks node with least coefficient that moves ≥5 blocks forward
- Ensures progress even without complete path

### 3. Minimum Improvement Repropagation
Ignores alternate routes with <0.01 tick improvement:
- Reduces calculation overhead
- Sacrifices negligible optimality for speed
- Makes pathfinding ~30x faster than alternatives

### 4. Backtrack Cost Favoring
Decreases cost of backtracking current segment when calculating next:
- Enables early splicing onto next segment
- Reduces total path time
- Only backtracks if actually beneficial (cost still positive)

### 5. Backtrack Detection and Pausing
Pauses execution when next path will backtrack through current position:
- Avoids wasted movement
- Main thread monitors calculation thread's best path
- Resumes when calculation completes

## Goals System

Goals define pathfinding targets. Common goal types:

- **GoalBlock**: Stand inside specific block (foot level)
- **GoalXZ**: Reach X,Z coordinate (any Y) - for long distance
- **GoalYLevel**: Reach specific Y level
- **GoalTwoBlocks**: Stand in block (foot or eye level)
- **GoalGetToBlock**: Stand adjacent/below/on top of block
- **GoalNear**: Get within radius of position
- **GoalAxis**: Reach axis (x=0, z=0, x=z) at specific Y
- **GoalComposite**: Any one of multiple goals (e.g., any diamond ore)

## Process System Details

Processes are high-level tasks that control pathfinding:

| Process | Priority | Purpose | Key Command |
|---------|----------|---------|-------------|
| **FollowProcess** | High | Follow entities/players | `#follow player Bob` |
| **MineProcess** | High | Mine specific blocks | `#mine diamond_ore` |
| **BuilderProcess** | High | Build from schematics | `#build house.schematic` |
| **ExploreProcess** | Medium | Explore randomly | `#explore` |
| **FarmProcess** | Medium | Farm crops | `#farm` |
| **CustomGoalProcess** | Medium | Navigate to custom goal | `#goto 100 65 200` |
| **GetToBlockProcess** | Medium | Navigate to block type | `#goto ender_chest` |
| **BackfillProcess** | Low | Fill tunnels behind | Auto (during mining) |

Only the highest priority active process controls pathing at any time.

## Movement System

Baritone supports 8 movement types:

1. **MovementAscend** - Climb up one block
2. **MovementDescend** - Step down one block
3. **MovementDiagonal** - Diagonal movement (45°)
4. **MovementDownward** - Jump/fall down 2-3 blocks
5. **MovementFall** - Controlled falling (water bucket at 23 blocks, unlimited into water)
6. **MovementParkour** - Sprint jump over 1-3 block gaps
7. **MovementPillar** - Jump and place block underneath (pillar up)
8. **MovementTraverse** - Standard horizontal movement

Each movement calculates:
- **Cost**: Time to execute in ticks
- **Validity**: Whether movement is physically possible
- **State**: Execution state machine

## Event System

Events flow through the system:

**Event Types**:
- `ChatEvent` - Chat messages
- `ChunkEvent` - Chunk loading/unloading
- `PacketEvent` - Network packets
- `PathEvent` - Path calculation/execution
- `PlayerUpdateEvent` - Player state updates
- `RenderEvent` - Rendering
- `RotationMoveEvent` - Camera rotation
- `SprintStateEvent` - Sprint state changes
- `TickEvent` - Game ticks
- `WorldEvent` - World changes

**Event Modifiers**:
- `Cancellable` - Can be cancelled
- `Overrideable` - Can be overridden
- `EventState` - PRE/POST states

**Listener Registration**:
Behaviors and processes register as listeners in their constructors.

## Command System Architecture

Commands use a sophisticated argument parsing system:

1. **Command Class**: Extends `Command`, implements `execute()`
2. **Arguments**: Type-safe with `argparser/` framework
3. **Data Types**: Converters in `datatypes/` (blocks, coords, goals, etc.)
4. **Tab Completion**: Auto-generated from argument types
5. **Exceptions**: Typed exceptions in `exception/`
6. **Helpers**: Pagination, confirmation, clickable text

**Example Flow**:
```
User: "#mine diamond_ore 64"
→ CommandManager parses
→ MineCommand.execute(args)
→ ArgParser converts "diamond_ore" to Block, "64" to Integer
→ MineProcess.mine(block, count)
→ Process activates, sets goal
```

## Caching System

Baritone caches world data for efficient pathfinding:

### Chunk Caching
- **2-bit representation**: Each block is AIR (00), SOLID (01), WATER (10), or AVOID (11)
- **Compression**: Reduces memory usage dramatically
- **Persistence**: Can save to disk in `minecraft/baritone/cache/`
- **Purpose**: Enables pathfinding beyond render distance

### Container Memory
- Remembers chest/container locations
- Stores in `minecraft/baritone/container_memory.json`
- Useful for `#goto chest` command

### Waypoints
- Death locations (auto-saved)
- Home locations (bed right-click)
- User waypoints (manually created)
- Stored in `minecraft/baritone/waypoints/`

## Resources and Links

### Official Resources
- **GitHub Repository**: https://github.com/cabaletta/baritone
- **Releases**: https://github.com/cabaletta/baritone/releases
- **API Javadocs**: https://baritone.leijurv.com/
- **Settings Documentation**: https://baritone.leijurv.com/baritone/api/Settings.html
- **Discord Server**: http://discord.gg/s6fRBAUpmr

### Documentation
- **README.md**: Project overview and installation
- **FEATURES.md**: Detailed feature list
- **USAGE.md**: Command reference
- **SETUP.md**: Setup instructions
- **CODE_OF_CONDUCT.md**: Community guidelines

### Videos
- **Showcase**: https://youtu.be/CZkLXWo4Fg4
- **Tutorial Playlist**: https://www.youtube.com/playlist?list=PLnwnJ1qsS7CoQl9Si-RTluuzCo_4Oulpa
- **Chunk Caching Demo**: https://www.youtube.com/watch?v=dyfYKSubhdc

### Integration
Baritone is integrated into several Minecraft clients:
- Impact Client (primary integration)
- KAMI Blue
- Aristois
- RusherHack
- And others

## Tips for AI Assistants

### When Navigating Code

1. **Start with API**: Always check `src/api/` first for interfaces and contracts
2. **Understand Flow**: Follow the event flow for behavior changes
3. **Check Settings**: Many behaviors are configurable in `Settings.java`
4. **Use Tests**: Look at tests for usage examples
5. **Follow Patterns**: Match existing patterns when adding features

### When Making Changes

1. **API Compatibility**: Never break `baritone.api.*` contracts
2. **Performance**: Pathfinding is performance-critical
3. **Settings**: Make behavior configurable when reasonable
4. **Documentation**: Update JavaDoc and relevant .md files
5. **Testing**: Add tests for algorithmic changes
6. **Mixins**: Be extremely careful - can crash Minecraft

### When Debugging

1. **Settings**: Check if behavior is disabled by setting
2. **Events**: Verify events are being fired/received
3. **Processes**: Check which process has control (`debug` command)
4. **Logs**: Baritone logs extensively
5. **Render**: Visual debugging with path rendering

### Common Pitfalls

1. **Using internal classes**: External code should only use `baritone.api.*`
2. **Thread safety**: Path calculation is multi-threaded
3. **Mixin conflicts**: Multiple mixins on same method can conflict
4. **Settings persistence**: Settings save/load automatically
5. **Minecraft versions**: Different versions require different branches

## Quick Reference: File Locations by Task

**Adding a feature**:
- API: `src/api/java/baritone/api/`
- Implementation: `src/main/java/baritone/`
- Tests: `src/test/java/baritone/`

**Adding a command**:
- Command class: `src/main/java/baritone/command/defaults/`
- Registration: `src/main/java/baritone/command/defaults/DefaultCommands.java`

**Adding a setting**:
- Settings file: `src/api/java/baritone/api/Settings.java`

**Adding a process**:
- Process class: `src/main/java/baritone/process/`
- Registration: `src/main/java/baritone/Baritone.java` (constructor)

**Modifying pathfinding**:
- Algorithm: `src/main/java/baritone/pathing/calc/AStarPathFinder.java`
- Execution: `src/main/java/baritone/behavior/PathingBehavior.java`

**Modifying movement**:
- Validation: `src/main/java/baritone/pathing/movement/MovementHelper.java`
- Types: `src/main/java/baritone/pathing/movement/movements/`

**Adding Minecraft hooks**:
- Mixin class: `src/launch/java/baritone/launch/mixins/`
- Mixin config: `src/launch/resources/mixins.baritone.json`

**Build configuration**:
- Gradle: `build.gradle`
- ProGuard: `scripts/proguard.pro`

---

**Last Updated**: 2025-01-14 (Generated for version 1.2.15)

This document should be updated whenever major architectural changes occur or new patterns are introduced to the codebase.
