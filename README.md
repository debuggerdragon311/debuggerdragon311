<div align="center">

# Soumyajit Bala

**Systems, Compilers & Infrastructure**  
Working on language runtimes, developer tooling, and low-level software in C, Rust, Go and Python.

</div>

### About

I read a lot of source code. If I use a tool every day, I usually end up digging into its repository, and sometimes I rebuild a small version of it from scratch to understand its memory layout and execution model. Most of my work centers around language runtimes, compiler tooling, build infrastructure, and systems software.

### Contributions

* **[Forgejo](https://codeberg.org/forgejo)**
  * [#1837](https://codeberg.org/forgejo/docs/pulls/1837): Fixed Nginx subpath reverse-proxy routing to prevent percent-encoded slashes (`%2F`) from being prematurely decoded into 404 errors, configuring `merge_slashes off` and routing with `$request_uri`.
  * [#1836](https://codeberg.org/forgejo/docs/pulls/1836): Updated dependency automation configuration and migration paths for Renovate tooling.
* **[Quaint-Studios/Reia](https://github.com/Quaint-Studios/Reia)**
  * [#46](https://github.com/Quaint-Studios/Reia/pull/46): Rebuilt GitHub Actions CI workflows for multi-platform Rust GDExtension binary builds and release artifacts.
* **[phasespace-labs/palinode](https://github.com/phasespace-labs/palinode)**
  * [#45](https://github.com/phasespace-labs/palinode/pull/45): Replaced shell-reliant `os.system` calls with parameterized `subprocess.run` for safer test execution.

I also follow, test, and participate in discussions and issue triage across editor, language, and runtime projects like Zed, Lapce, and Rux.

### Projects

#### 1) [fern-core](https://github.com/fern-tui/fern-core)
An experimental TUI framework written completely from scratch in pure Zig with zero dependencies. It follows the Elm Architecture (Model-Update-View), renders directly with raw ANSI escape sequences, and runs on both Linux and macOS.

#### 2) [todo](https://github.com/debuggerdragon311/todo)
A background daemon in C with no external dependencies. It parses source trees for `TODO`, `FIXME`, and `HACK` comments, serving a fast, searchable web dashboard on localhost. It scans large codebases like the SQLite3 tree in a few seconds using raw POSIX directory streams, Berkeley sockets, and a vanilla JS UI.

#### 3) [aerobook](https://github.com/debuggerdragon311/aerobook)
A reservation and inventory management platform written in Java. It coordinates concurrent bookings across flights, hotels, and cargo shipping, using database locks and transactional state checks to prevent double-booking during checkout spikes.

#### 4) [mgit](https://github.com/debuggerdragon311/mgit) (Archived)
A Git implementation written in Rust without using `libgit2`. It handles loose object storage, blob, tree, and commit serialization, SHA hashing, index staging, and graph traversal. I built it to understand Git's binary disk format and DAG internals. (Completed learning reference, no longer maintained.)

### What I Work With

- **Languages:** C, C++, Rust, Zig, Go, Python, Java
- **Runtimes & Systems:** POSIX, bytecode VMs, AST traversal, memory and cache layout, Linux internals
- **DevOps & Infrastructure:** GitHub Actions CI/CD pipelines, Docker, Linux build systems (Make, CMake, Cargo), Nginx reverse proxies
- **ML & Compute:** Local model runtimes (Ollama, llama.cpp), inference benchmarking, native extension bindings

### Right Now

- Working on **[aerobook](https://github.com/debuggerdragon311/aerobook)** to benchmark inventory locks under concurrent checkout loads.
- Writing a tree-walk and bytecode `lox` interpreter in C and reading through `cpython` and `rustc`.

### Writings

I take notes and write short posts on tools and internals:
- **Read online:** [debuggerdragon311.github.io/writings](https://debuggerdragon311.github.io/writings/)

### Work & Consulting

I take select technical contracts for teams and open-source infrastructure:

- Systems utilities, CLI tools, and runtime optimizations (Rust, C, Go, Zig)
- Multi-platform CI/CD pipelines, native packaging, and build-system tooling
- Profiling memory bottlenecks, debugging native crashes, and C/Rust extension bindings
- Local ML inference pipeline setup and backend integration

---

<div align="center">

  <sub>
    <a href="https://debuggerdragon311.github.io/writings/">Website</a> &nbsp;&bull;&nbsp;
    <a href="https://www.linkedin.com/in/soumyajit-bala-337776361/">LinkedIn</a> &nbsp;&bull;&nbsp;
    <a href="https://x.com/DebuggerDragon_">X</a> &nbsp;&bull;&nbsp;
    <a href="https://leetcode.com/u/god311/">LeetCode</a>
  </sub>

</div>
