# Virtual Memory Manager (VMM) Simulator

<div align="center">

### A Multithreaded Operating System Memory Management Simulation

![Python](https://img.shields.io/badge/Python-3-blue?logo=python&logoColor=white)
![Dependencies](https://img.shields.io/badge/Dependencies-Zero-brightgreen)
![Architecture](https://img.shields.io/badge/Architecture-Multithreaded-orange)
![Memory](https://img.shields.io/badge/Memory-Demand%20Paging-purple)
![Algorithms](https://img.shields.io/badge/Algorithms-5-blue)
![Tests](https://img.shields.io/badge/Unit_Tests-26-success)

**Simulating how operating systems manage virtual memory, page faults, TLB translations, physical frames, and process scheduling.**

</div>

---

## Table of Contents

- [Project Overview](#project-overview)
- [Key Features](#key-features)
- [Key Technical Highlights](#key-technical-highlights)
- [Core Operating System Concepts](#core-operating-system-concepts)
- [Architecture and Execution Flow](#architecture--execution-flow)
- [Installation and Quick Start](#installation-and-quick-start)
- [Usage and CLI Options](#usage-and-cli-options)
- [Input Format and Workload Generator](#input-format-and-workload-generator)
- [Timing and Cost Model](#timing-and-cost-model)
- [Page Replacement Algorithms](#page-replacement-algorithms)
- [Performance Metrics and Benchmarking](#performance-metrics-and-benchmarking)
- [Real-World Applications](#real-world-applications)
- [Project Structure](#project-structure)
- [Screenshots and Demonstrations](#screenshots-and-demonstrations)
- [Testing](#testing)
- [Key Fixes and Improvements](#key-fixes-and-improvements)
- [Future Enhancements](#future-enhancements)
- [Contributing](#contributing)
- [License](#license)
- [Author](#author)

---

## Project Overview

The **Virtual Memory Manager (VMM) Simulator** is a multithreaded, demand-paging virtual memory simulation developed entirely in Python 3 without external dependencies.

The project demonstrates how an operating system manages virtual memory, translates virtual addresses into physical addresses, handles page faults, allocates physical memory frames, and executes multiple processes through scheduling mechanisms.

An OS scheduler thread dispatches processes to an MMU (Memory Management Unit) thread, which translates virtual addresses through a fully associative LRU Translation Lookaside Buffer (TLB) and per-process page tables.

When a requested page is unavailable in physical memory, the simulator generates a simulated `SIGUSR1` page fault, blocks the affected process during simulated disk I/O, and resumes execution when the required page becomes available.

The simulator supports multiple page replacement algorithms, CPU scheduling policies, memory configurations, performance measurements, and workload generation.

### Project Objectives

- Understand virtual memory management and address translation.
- Simulate demand paging and page fault handling.
- Implement and compare page replacement algorithms.
- Understand TLB caching and page table operations.
- Demonstrate multithreaded process scheduling.
- Simulate physical memory allocation and disk I/O.
- Analyze memory access performance and replacement overhead.
- Explore fundamental operating system architecture.

---

## Key Features

### 1. Page Replacement Algorithms

Supports five configurable page replacement algorithms:

- FIFO (First In First Out)
- LRU (Least Recently Used)
- LFU (Least Frequently Used)
- Clock (Second Chance)
- Random Replacement

### 2. Translation Lookaside Buffer (TLB)

- Fully associative LRU TLB implementation.
- Configurable TLB capacity.
- Automatic TLB invalidation during page eviction.
- TLB invalidation during process termination.
- Option to disable TLB using `--tlb-size 0`.

### 3. Demand Paging

- Loads pages into physical memory only when accessed.
- Tracks present, dirty, and referenced bits.
- Handles page faults and frame allocation.
- Supports dirty-page write-back.
- Supports free-frame allocation and victim selection.

### 4. CPU Scheduling

Supports three CPU scheduling policies:

- Round Robin (RR)
- FIFO
- Random Scheduling

Round Robin scheduling supports configurable time quantum values.

### 5. Process Management

- Independent page tables for each process.
- Ready and blocked process queues.
- Simulated process execution and termination.
- Automatic physical frame reclamation.
- Segmentation fault detection.
- Process isolation during memory access.

### 6. Simulated Disk I/O

- Models disk read operations.
- Models dirty-page write-back operations.
- Blocks processes during disk operations.
- Allows other ready processes to continue executing.
- Uses deterministic simulated ticks instead of real-time delays.

### 7. Configurable Memory Architecture

- Configurable physical memory size.
- Configurable page size.
- Configurable virtual address width.
- Support for K, M, and G memory-size suffixes.
- Configurable CPU, memory, TLB, and disk costs.
- Reproducible simulation using random seeds.

### 8. Performance Monitoring and Reporting

- Page fault statistics.
- TLB hit and miss statistics.
- Page hit statistics.
- Dirty-page write-back tracking.
- Average memory access time.
- Per-process execution statistics.
- JSON statistics export.
- CSV execution trace export.
- Replacement algorithm comparison.

### 9. Workload Generation

- Synthetic memory access workload generation.
- Configurable process count.
- Configurable request count.
- Spatial and temporal locality controls.
- Reproducible workload generation.

---

## Key Technical Highlights

| Feature | Technical Implementation |
|---|---|
| Programming Language | Pure Python 3 |
| Architecture | Multithreaded |
| Memory Management | Demand Paging |
| Address Translation | Virtual-to-Physical |
| Translation Cache | LRU TLB |
| Page Tables | Per-process |
| Memory Allocation | Physical Frame Allocation |
| Replacement Policies | FIFO, LRU, LFU, Clock, Random |
| CPU Scheduling | RR, FIFO, Random |
| Fault Handling | Simulated SIGUSR1 |
| Disk Operations | Simulated I/O |
| Memory Protection | Segmentation Fault Detection |
| Clock Management | Deterministic Tick Counter |
| Performance Analysis | Statistics and Benchmarking |
| Data Export | JSON and CSV |
| Testing | Python unittest |

---

## Core Operating System Concepts

The simulator implements several fundamental concepts used in modern operating systems.

| Concept | Implementation |
|---|---|
| Virtual Address Space | Configurable virtual address width |
| Physical Memory | Fixed-size physical frame allocation |
| Page Tables | Independent process page mappings |
| TLB | Fully associative LRU translation cache |
| Demand Paging | Pages loaded when required |
| Page Fault Handling | Simulated signal-based mechanism |
| Dirty Pages | Write-back before eviction |
| CPU Scheduling | Round Robin, FIFO, Random |
| Memory Protection | Segmentation fault detection |
| Page Replacement | Five replacement strategies |
| Disk Management | Simulated blocking I/O |
| Process Termination | Automatic frame reclamation |
| Memory Access | Simulated CPU and memory costs |

---

## Architecture & Execution Flow

### 1. Overall System Architecture

```mermaid
flowchart TD
    A[Input Workload] --> B[Workload Parser]
    B --> C[Process Manager]
    C --> D[OS Scheduler Thread]
    D --> E[Ready Queue]
    E --> F[MMU Thread]
    F --> G[TLB Lookup]
    G --> H[Page Table Lookup]
    H --> I{Page Present?}
    I -->|Yes| J[Address Translation]
    I -->|No| K[Page Fault Handler]
    K --> L[Frame Allocation]
    L --> M[Page Replacement]
    M --> N[Simulated Disk I/O]
    N --> O[Update Page Table and TLB]
    O --> J
    J --> P[Physical Memory Access]
    P --> Q[Statistics and Reporting]
```

### 2. Address Translation and Page Fault Path

```mermaid
flowchart TD
    VA[Virtual Address] --> Bounds{Within Address Space?}

    Bounds -->|No| SegFault[Segmentation Fault]
    SegFault --> Terminate[Terminate Process]

    Bounds -->|Yes| TLB{TLB Hit?}

    TLB -->|Yes| HitCost[TLB + Memory Access]
    TLB -->|No| PT{Page Present in RAM?}

    PT -->|Yes| LoadTLB[Update TLB]
    LoadTLB --> MissCost[TLB + 2 Memory Accesses]

    PT -->|No| Fault[Raise Simulated SIGUSR1]

    Fault --> Free{Free Frame Available?}

    Free -->|Yes| DiskRead[Simulated Disk Read]
    Free -->|No| Victim[Select Victim Page]

    Victim --> Dirty{Victim Dirty?}

    Dirty -->|Yes| WriteBack[Disk Write-Back]
    Dirty -->|No| DiskRead

    WriteBack --> DiskRead

    DiskRead --> Update[Update Page Table and TLB]
    Update --> Complete[Complete Address Translation]
```

### 3. Two-Thread Scheduler and MMU Coordination

```mermaid
sequenceDiagram
    participant Sched as Scheduler Thread
    participant MMU as MMU Thread
    participant Disk as Blocked Queue

    Sched->>Sched: Select next process
    Sched->>MMU: Dispatch memory access

    MMU->>MMU: Translate virtual address

    alt Normal Memory Access
        MMU-->>Sched: Return translation result
        Sched->>Sched: Re-queue process if requests remain
    else Page Fault
        MMU-->>Sched: Report page fault
        Sched->>Disk: Block faulting process
        Disk->>Disk: Advance simulated disk ticks
        Disk-->>Sched: Unblock process after I/O
        Sched->>Sched: Return process to ready queue
    else Segmentation Fault
        MMU-->>Sched: Report segmentation fault
        Sched->>Sched: Release allocated frames
        Sched->>Sched: Terminate process
    end
```

### 4. Virtual Memory Address Translation

The simulator follows the general virtual memory translation process:

1. Receive a virtual memory address.
2. Validate the address against the process address space.
3. Search the Translation Lookaside Buffer.
4. If the TLB hits, obtain the cached physical frame.
5. If the TLB misses, consult the process page table.
6. If the page is present, update the TLB.
7. If the page is absent, generate a page fault.
8. Allocate a free physical frame or select a replacement victim.
9. Perform simulated disk operations.
10. Update the page table and TLB.
11. Complete the memory access.

---

## Installation and Quick Start

### Prerequisites

- Python 3.
- Git.
- Windows, Linux, or macOS.

**External dependencies:** None. The project uses Python's standard library.

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
```

### 2. Navigate to the Project Directory

```bash
cd YOUR_REPOSITORY
```

### 3. Verify Python Installation

```bash
python --version
```

### 4. Run the Simulator

```bash
python main.py sample_requests.txt 4096
```

### 5. Run with a Specific Replacement Algorithm

```bash
python main.py workload_large.txt 8K -a lru
```

### 6. Run Algorithm Comparison

```bash
python main.py workload_large.txt 8K --compare --seed 42
```

### 7. Export Statistics

```bash
python main.py workload_large.txt 8K \
    --stats-json stats.json \
    --trace-csv trace.csv
```

---

## Usage & CLI Options

### Basic Command Syntax

```bash
python main.py <input_file> <memory_size> [options]
```

### Examples

```bash
# Basic simulation
python main.py sample_requests.txt 4096

# Configure random seed
python main.py sample_requests.txt 4096 --seed 1 --show-memory

# Use Clock replacement
python main.py workload_large.txt 8K -a clock --tlb-size 8 -q

# Compare all replacement algorithms
python main.py workload_large.txt 8K --compare --seed 5

# Export statistics and execution trace
python main.py workload_large.txt 8K -a lru \
    --stats-json stats.json \
    --trace-csv trace.csv
```

### Command-Line Options

| Option | Default | Description |
|---|---|---|
| `-a, --algorithm` | `lru` | Page replacement algorithm |
| `-s, --scheduler` | `rr` | CPU scheduling algorithm |
| `--quantum` | `1` | Requests per RR time slice |
| `--page-size` | `1024` | Page size in bytes |
| `--address-bits` | `16` | Virtual address width |
| `--tlb-size` | `4` | Number of TLB entries |
| `--tlb-time` | `1` | TLB lookup cost |
| `--memory-time` | `10` | Physical memory access cost |
| `--disk-time` | `1000` | Disk I/O cost |
| `--seed` | Random | Reproducibility seed |
| `-q, --quiet` | Off | Summary output only |
| `--show-memory` | Off | Display frame allocation after accesses |
| `--strict` | Off | Abort on malformed input |
| `--stats-json` | None | Export JSON statistics |
| `--trace-csv` | None | Export CSV execution trace |
| `--compare` | Off | Compare all replacement algorithms |

### Memory Configuration

Memory size is specified in bytes and supports:

- Bytes: `4096`
- Kilobytes: `8K`
- Megabytes: `1M`
- Gigabytes: `1G`

Memory size must be an exact multiple of the configured page size.

The number of physical frames does not need to be a power of two.

---

## Input Format & Workload Generator

The simulator accepts comma-separated memory access traces.

### Input Format

```text
pid,R|W,hex_address
```

Where:

- `pid`: Process identifier.
- `R`: Read operation.
- `W`: Write operation.
- `hex_address`: Virtual memory address in hexadecimal.

### Sample Input

```text
# pid,R|W,hex_address

1,R,04A0
1,W,04B0
2,R,0x0C10
2,W,0x0C20
3,R,0x1000
3,W,0x1200
```

### Input Parser Features

- Supports blank lines.
- Supports comments using `#`.
- Handles read and write operations.
- Supports hexadecimal addresses.
- Performs defensive input validation.
- Supports strict parsing mode.

### Synthetic Workload Generator

The project includes a workload generator that creates memory access patterns with spatial and temporal locality.

Generate a workload using:

```bash
python generate_workload.py -p 4 -n 100 --locality 0.8 --seed 7 > requests.txt
```

Parameters:

| Parameter | Description |
|---|---|
| `-p` | Number of processes |
| `-n` | Number of memory requests |
| `--locality` | Locality factor |
| `--seed` | Random seed |

Generated workloads can be used to evaluate memory access patterns and compare page replacement algorithms.

---

## Timing & Cost Model

The simulator uses a deterministic tick-based clock rather than real-time delays.

This approach makes simulation runs faster, reproducible, and easier to compare.

### Memory Access Cost

| Event | Simulated Cost |
|---|---|
| TLB Hit | `tlb_time + memory_time` |
| TLB Miss (Page Resident) | `tlb_time + 2 × memory_time` |
| Page Fault (Free Frame) | CPU cost + `disk_time` |
| Page Fault (Clean Victim) | CPU cost + `disk_time` |
| Page Fault (Dirty Victim) | CPU cost + `2 × disk_time` |

Where:

```text
CPU Cost = tlb_time + 2 × memory_time
```

### Page Fault Processing

When a page fault occurs:

1. The MMU detects that the requested page is absent.
2. A simulated page fault is generated.
3. The affected process is moved into the blocked queue.
4. A physical frame is allocated or a victim page is selected.
5. Dirty victims require disk write-back.
6. The requested page is loaded using simulated disk I/O.
7. Page tables and TLB entries are updated.
8. The blocked process returns to the ready queue.

---

## Page Replacement Algorithms

The simulator implements five different page replacement strategies.

### 1. FIFO (First In First Out)

FIFO replaces the page that has been present in memory for the longest time.

**Advantages:**
- Simple implementation.
- Low management overhead.
- Easy to understand.

**Limitations:**
- Does not consider recent page usage.
- Can suffer from Belady's anomaly.

### 2. LRU (Least Recently Used)

LRU replaces the page that has not been accessed for the longest period.

**Advantages:**
- Uses recent access history.
- Performs well on workloads with temporal locality.
- Common reference strategy for memory management studies.

**Limitations:**
- Requires tracking page access history.
- Can introduce additional management overhead.

### 3. LFU (Least Frequently Used)

LFU replaces the page with the lowest access frequency.

**Advantages:**
- Preserves frequently accessed pages.
- Can benefit workloads with stable access patterns.

**Limitations:**
- Historical access frequency can become misleading.
- Requires frequency tracking.

### 4. Clock (Second Chance)

Clock uses reference bits to provide a second chance to recently accessed pages.

**Advantages:**
- Efficient alternative to LRU.
- Uses reference-bit tracking.
- Avoids maintaining complete access history.

**Limitations:**
- Approximation of LRU.
- Victim selection can require multiple inspections.

### 5. Random Replacement

Random replacement selects an allocated physical frame randomly.

**Advantages:**
- Simple implementation.
- Low tracking overhead.
- Useful as a comparison baseline.

**Limitations:**
- Does not consider access frequency.
- Does not consider recent page usage.

### Algorithm Selection Commands

```bash
# FIFO
python main.py requests.txt 8K -a fifo

# LRU
python main.py requests.txt 8K -a lru

# LFU
python main.py requests.txt 8K -a lfu

# Clock
python main.py requests.txt 8K -a clock

# Random
python main.py requests.txt 8K -a random
```

### Compare All Algorithms

```bash
python main.py workload_large.txt 8K --compare --seed 42
```

The comparison mode executes the same workload under the supported replacement policies.

**Note:** Actual algorithm performance depends on workload locality, memory capacity, access patterns, and simulation parameters. No replacement algorithm is universally optimal.

---

## Performance Metrics & Benchmarking

The simulator collects detailed execution statistics to analyze memory-management performance.

### Available Metrics

| Metric | Description |
|---|---|
| Total Memory Accesses | Number of memory requests processed |
| Total Page Faults | Number of page faults generated |
| Page Fault Rate | Percentage of accesses resulting in page faults |
| TLB Hits | Number of successful TLB lookups |
| TLB Misses | Number of unsuccessful TLB lookups |
| TLB Hit Ratio | Percentage of successful TLB lookups |
| Page Hits | Number of accesses to resident pages |
| Page Replacements | Number of victim page selections |
| Dirty Write-Backs | Number of dirty pages written to disk |
| Average Access Time | Average simulated memory access cost |
| Execution Ticks | Total simulated execution time |
| Process Statistics | Individual process execution information |

### Benchmark Different Algorithms

```bash
python main.py workload_large.txt 8K --compare --seed 42
```

### Export Performance Results

```bash
python main.py workload_large.txt 8K \
    --stats-json results.json \
    --trace-csv execution_trace.csv
```

### JSON Statistics

The `--stats-json` option exports simulation summary and per-process statistics.

Example command:

```bash
python main.py sample_requests.txt 4096 --stats-json stats.json
```

### CSV Execution Trace

The `--trace-csv` option exports per-access execution information.

Example command:

```bash
python main.py sample_requests.txt 4096 --trace-csv trace.csv
```

The exported data can be used for additional analysis, visualization, and benchmarking.

---

## Real-World Applications

Although this project is a simulator rather than a production operating system memory manager, it demonstrates concepts fundamental to modern operating systems.

Potential applications of the concepts include:

- Understanding Linux and Windows virtual memory architecture.
- Studying memory allocation and process isolation.
- Understanding page faults and memory protection.
- Evaluating different page replacement strategies.
- Learning how TLB caching improves address translation.
- Studying the performance impact of disk I/O latency.
- Understanding multitasking and process scheduling.
- Exploring memory-management trade-offs in computer architecture.
- Understanding the relationship between virtual and physical memory.
- Learning how operating systems handle memory pressure.

---

## Project Structure

```text
Virtual-Memory-Manager/
│
├── main.py
│   └── CLI entry point and argument handling
│
├── generate_workload.py
│   └── Synthetic workload generator with locality controls
│
├── vmm/
│   │
│   ├── config.py
│   │   └── Simulation configuration and validation
│   │
│   ├── memory.py
│   │   └── Page tables, physical frames, TLB integration,
│   │       and MMU fault handling
│   │
│   ├── replacement.py
│   │   └── FIFO, LRU, LFU, Clock, and Random algorithms
│   │
│   ├── tlb.py
│   │   └── Fully associative LRU TLB and invalidation logic
│   │
│   ├── scheduler.py
│   │   └── Ready/blocked queues and scheduling policies
│   │
│   ├── simulator.py
│   │   └── Scheduler and MMU threads, tick clock,
│   │       and process lifecycle coordination
│   │
│   ├── stats.py
│   │   └── Metrics aggregation, comparison output,
│   │       JSON and CSV exporters
│   │
│   ├── workload.py
│   │   └── Input trace parser and workload helpers
│   │
│   ├── exceptions.py
│   │   └── Custom VMM exceptions
│   │
│   └── utils.py
│       └── Base/address conversion and parsing utilities
│
├── tests/
│   └── test_vmm.py
│       └── Unit test suite (26 tests)
│
├── sample_requests.txt
│   └── Example memory access workload
│
├── README.md
│   └── Project documentation
│
└── LICENSE
    └── Project license (if included)
```

---

## Screenshots & Demonstrations

Screenshots and terminal demonstrations can be added here to showcase the simulator's functionality.

### 1. Simulator Execution

<!-- Replace this placeholder with your terminal screenshot -->

![Simulator Execution](screenshots/simulator-execution.png)

### 2. Page Replacement Comparison

<!-- Replace this placeholder with your algorithm comparison screenshot -->

![Page Replacement Comparison](screenshots/algorithm-comparison.png)

### 3. Physical Memory Frame Allocation

<!-- Replace this placeholder with your memory visualization screenshot -->

![Memory Frame Allocation](screenshots/memory-allocation.png)

### 4. Performance Statistics

<!-- Replace this placeholder with your statistics screenshot -->

![Performance Statistics](screenshots/performance-statistics.png)

### 5. CSV Trace and JSON Reports

<!-- Replace this placeholder with your exported report screenshot -->

![Execution Reports](screenshots/execution-reports.png)

**Note:** Add your actual screenshots to a `screenshots/` directory before enabling these image links.

---

## Testing

The project includes a unit test suite containing 26 tests covering important memory-management and simulation functionality.

### Run All Tests

```bash
python -m unittest discover -s tests -v
```

### Testing Coverage Areas

- Memory configuration validation.
- Virtual address handling.
- Page table operations.
- TLB lookup and invalidation.
- Page fault handling.
- Physical frame allocation.
- Page replacement algorithms.
- Process scheduling.
- Process termination.
- Memory protection.
- Input parsing.
- Statistics and reporting.

Testing helps ensure that the simulator behaves consistently across different memory configurations and workloads.

---

## Key Fixes & Improvements

The following improvements address important issues from the original implementation.

1. **Import Safety:** Removed top-level execution from VMM modules so only `main.py` starts the simulation.

2. **Process Re-queuing:** Ensured processes are re-queued after non-faulting accesses as well as page faults.

3. **Clean Thread Shutdown:** Replaced premature `os._exit(0)` calls with coordinated thread hand-off, shutdown signaling, and error propagation.

4. **Physical Address Width:** Replaced 16-bit truncation with shift-based physical address calculation to prevent frame number overflow.

5. **Page Metadata Reset:** Cleared stale dirty bits and frame mappings during eviction and prevented newly loaded pages from incorrectly inheriting dirty status.

6. **TLB Coherency:** Invalidated stale TLB translations whenever pages are evicted or processes terminate.

7. **Frame Reclamation:** Released physical frames allocated to processes when they complete or encounter segmentation faults.

8. **Memory Size Validation:** Replaced `math.log(P, 2)` assumptions with explicit validation supporting non-power-of-two frame counts and K/M/G sizing.

9. **Input and Bounds Checking:** Added handling for blank lines, comments, malformed entries, and out-of-range virtual addresses.

10. **Victim Selection Safety:** Prevented random eviction from selecting unallocated frames and separated free-frame lookup from victim selection.

11. **Formatting Utilities:** Fixed negative binary padding in `inttobin` and removed unnecessary string manipulation hacks.

12. **Exception Formatting:** Fixed exception `__str__` behavior and corrected naming and spelling inconsistencies.

13. **Documentation:** Aligned file paths, CLI flags, and documented behavior with the implementation.

---

## Future Enhancements & Development Roadmap

The following features are potential directions for future versions.

### Memory Visualization

- [ ] Graphical memory-management dashboard.
- [ ] Real-time physical frame allocation visualization.
- [ ] Interactive virtual-to-physical address translation.
- [ ] Page fault timeline visualization.
- [ ] Live TLB hit/miss monitoring.

### Advanced Memory Management

- [ ] Multi-level page table simulation.
- [ ] Working-set model implementation.
- [ ] Thrashing detection and analysis.
- [ ] Memory fragmentation analysis.
- [ ] Segmented and paged memory management.
- [ ] Enhanced memory protection mechanisms.

### Performance Analysis

- [ ] Advanced benchmark visualization.
- [ ] Automated benchmark report generation.
- [ ] Comparative algorithm performance charts.
- [ ] Memory access pattern analysis.
- [ ] Configurable workload scenarios.

### Scheduling Improvements

- [ ] Priority-based scheduling.
- [ ] Shortest Job First scheduling.
- [ ] Multilevel queue scheduling.
- [ ] Additional process synchronization scenarios.

---

## Contributing

Contributions, suggestions, bug reports, and feature requests are welcome.

If you would like to improve this project:

1. Fork the repository.
2. Create a new feature branch.
3. Implement your changes.
4. Add appropriate unit tests.
5. Run the existing test suite.
6. Commit your changes.
7. Submit a pull request.

### Contribution Guidelines

- Maintain Python coding standards.
- Keep implementations modular.
- Include meaningful comments and documentation.
- Add tests for new functionality.
- Avoid introducing unnecessary external dependencies.
- Ensure existing functionality remains compatible.

---

## License

This project is intended for educational, research, and development purposes.

If you choose the MIT License, include a `LICENSE` file containing the appropriate MIT License text.

---

## Author

**YOUR NAME**

Python Development | Operating Systems | Computer Architecture | Memory Management

- **GitHub:** https://github.com/YOUR_USERNAME
- **LinkedIn:** YOUR_LINKEDIN_PROFILE

---

<div align="center">

### Virtual Memory Manager (VMM) Simulator

**Exploring the internals of operating systems through Python.**

If you find this project useful, consider giving the repository a ⭐ on GitHub!

</div>
