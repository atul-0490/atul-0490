# Hi, I'm Atul Kumar 👋

B.Tech student in **Computer Science and Engineering at IIT Delhi**. I like building systems from the ground up: storage engines, network stacks, processor simulators and low-latency code, and then measuring where the time actually goes.

**Languages:** C++ (17/20) · C · Python  
**Systems:** Linux · FreeBSD · raw sockets / `kqueue` · CMake · Make · Git  
**Libraries & tools:** Apache Arrow · LevelDB · Qt 5 · NumPy · Valgrind/Cachegrind · tcpdump · LaTeX

---

## Featured projects

### Databases & storage
| Project | What it is | Stack |
|---|---|---|
| [**cpp-dataframe-query-engine**](https://github.com/atul-0490/cpp-dataframe-query-engine-cop290) | DataFrame library on Apache Arrow with eager and lazy execution. A fixed-point query optimizer (predicate, projection and limit pushdown, constant folding) rewrites the logical plan before execution. 32 tests. | C++17, Arrow, CMake |
| [**leveldb-range-ops**](https://github.com/atul-0490/leveldb-range-ops-cop290) | Google's LevelDB extended with `Scan`, `DeleteRange` and a synchronous `ForceFullCompaction` that reports compaction statistics. | C++17, LevelDB |

### Computer architecture & performance
| Project | What it is | Stack |
|---|---|---|
| [**riscv-out-of-order-simulator**](https://github.com/atul-0490/riscv-out-of-order-simulator-col216) | Cycle-level out-of-order RISC-V core with register renaming, reservation stations, a reorder buffer for precise exceptions, and 2-bit branch prediction. | C++ |
| [**cache-friendly-graph-bfs**](https://github.com/atul-0490/cache-friendly-graph-bfs-col216) | The same BFS over pointer adjacency lists and over CSR. CSR is **1.5–3.7× faster** from memory layout alone. | C, Cachegrind |
| [**low-latency-options-pricer**](https://github.com/atul-0490/low-latency-options-pricer) | Black–Scholes repricing engine for a low-latency contest: table-driven normal CDF, cache-aligned state, no allocations on the hot path, feedback-driven quoting. | C++20 |

<!-- Networking: uncomment once these repositories are public.
### Networking
| Project | What it is | Stack |
|---|---|---|
| [**raw-socket-tcp-http**](https://github.com/atul-0490/raw-socket-tcp-http-col334) | TCP/IPv4 written from scratch over raw sockets (handshake, RTO estimation, Reno fast retransmit and recovery) with an HTTP/1.1 client and server on top. | C++17, Linux |
| [**socket-exchange-server**](https://github.com/atul-0490/socket-exchange-server-col334) | Single-threaded `kqueue` stock-exchange server with order matching and market data. Held **70,000 concurrent connections**. | Python, FreeBSD |
-->

<!-- Artificial intelligence: uncomment once these repositories are public.
### Artificial intelligence
| Project | What it is | Stack |
|---|---|---|
| [**robocup-football-agent**](https://github.com/atul-0490/robocup-football-agent-col333) | RoboCup 2D 5-a-side team: expected-value search over ball actions and a role assignment shared without communication, tuned by thousands of A/B-tested matches. | Python |
| [**mdp-planning-q-learning**](https://github.com/atul-0490/mdp-planning-q-learning-col333) | Exact MDP planning with vectorised value iteration, plus a tabular Q-learning agent for a highway-driving simulator. | Python, NumPy |
| [**nurse-scheduling-csp**](https://github.com/atul-0490/nurse-scheduling-csp-col333) | Nurse rostering as a CSP: backtracking with forward checking, MRV and restarts, plus local search to balance shifts. | Python |
-->

### Applications
| Project | What it is | Stack |
|---|---|---|
| [**qt-svg-vector-editor**](https://github.com/atul-0490/qt-svg-vector-editor-cop290) | Desktop vector-graphics editor with SVG import and export and command-pattern undo/redo. | C++17, Qt 5 |

### Competitive programming
[**cf-solutions**](https://github.com/atul-0490/cf-solutions): my Codeforces solutions, organised by topic.

---

<sub>Most of these started as course projects at IIT Delhi; each repository's README credits teammates and course-provided code.</sub>
