# ⚡ Systems-Web — Full-Stack Systems & Web Application

## 📝 Intro
Systems-Web bridges low-level high-performance systems logic with modern frontend web interfaces. By combining Rust/C++ backends with dynamic web communication, the project delivers near-zero latency data execution paired with a clean, interactive user control panel.

## 🛠 Technologies I Used
- **Systems Languages:** Rust, C++
- **Frontend / Web:** HTML5, Modern JavaScript / TypeScript, WebSockets
- **Tooling:** Cargo, CMake, Node.js

## ✨ Features
- **High-Throughput Core:** Systems-level logic powered by Rust and C++ for memory safety and maximum execution speed.
- **Interactive Dashboard:** Real-time web panel displaying live metrics and accepting direct user execution controls.
- **Concurrent Streaming:** Asynchronous data channels pushing backend events to web clients without polling overhead.

## 🔄 The Process
1. **Low-Level Design:** Built core systems routines in Rust/C++ targeting low memory allocations and safe concurrency.
2. **IPC / Socket Layer:** Established a local WebSocket server to bridge native backend code directly with the browser runtime.
3. **Frontend Integration:** Built a responsive UI dashboard to display streaming system metrics in real time.
4. **Stress Testing:** Benchmarked throughput under concurrent data streams to eliminate bottlenecks.

## 💡 What I Learned
- Understood Rust ownership and concurrency models when handling multi-threaded data feeds.
- Learned how to coordinate state synchronization between a compiled low-level binary and a web client.
- Mastered building clean cross-language project structures.

## 🚀 How It Could Be Improved
- **WebAssembly (WASM):** Compile the core calculation engine directly to WebAssembly to execute logic client-side inside the browser.
- **Docker Containerization:** Package both the backend system binary and web server into a unified Docker image.
- **Authentication Layer:** Add token-based security for WebSocket control commands.

## ⚙️ Running the Project

### Prerequisites
- [Rust Toolchain](https://www.rust-lang.org/) installed (`cargo`)
- Node.js (v18+)

### Steps
```bash
# Clone the repository
git clone [https://github.com/amirzulfadhli/systems-web.git](https://github.com/amirzulfadhli/systems-web.git)
cd systems-web

# Build and run the systems backend
cargo build --release
cargo run

# Serve the web client (in a second terminal)
cd frontend && npm install && npm start
