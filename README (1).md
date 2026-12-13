# ScaleLab — Interactive System Architecture & Data Pipeline Simulator

**Course:** Data Science — Term Project (Option 3: Simulation Website Clone)  
**Student Name:** Shehza Amjad  
**Roll Number:** MSDS26068  
**Supervised by:** Dr. Wasim Ahmad Khan  
**Reference Inspiration:** [Designed to Scale / ScaleLab](https://designed-to-scale.vercel.app)

---

## Project Overview
**ScaleLab** is an interactive, browser-based system architecture and traffic simulation platform. Users build distributed data and ML serving architectures by dragging infrastructure nodes onto a canvas, wiring request flows together, adjusting live Requests Per Second (RPS) and Read/Write ratios, scaling horizontal replicas, and injecting node failures to identify bottlenecks in real time.

## Core Interactive Features
1. **Node-Based Architecture Builder:**
   - Add **Users (Traffic Source)**, **Load Balancers**, **App / ML Servers**, **Redis Caches**, **Kafka Queues**, and **Primary Databases**.
   - Drag and position components freely on a 2D grid canvas.
2. **Interactive Wiring & Animated Request Packets:**
   - Click the round **`+`** port on any component and click a downstream component to connect them with Bezier curves.
   - Watch animated request packets flow across wires in real time (turning red when downstream nodes saturate or drop requests).
   - Click any wire to delete the connection.
3. **Traffic & Workload Sliders:**
   - Adjust incoming traffic from **100 RPS to 6,000 RPS** and toggle **Read vs. Write percentage** (0%–100%).
   - Observe how a **Redis Cache** absorbs read-heavy traffic to protect a bottlenecked Database.
4. **Horizontal Scaling & Chaos Fault Injection:**
   - Select any node to add/remove replica copies (`x1` to `x12`) or click **Crash one** to take down one copy at a time (**Recover all** restores them), simulate hardware failures and observe cascading load effects.
5. **Live Telemetry & Bottleneck Diagnostics ("What to fix"):**
   - Real-time calculation of **Throughput (RPS)**, **Success Rate (%)**, **Estimated Latency (ms)**, **Estimated Hourly Infrastructure Cost**, and automated bottleneck recommendations.

## Challenges
Each challenge sets its own traffic and read ratio, shows Pass / Not passed, and has its own working design. Passing needs at least 99% success, estimated latency under 60 ms and no queue backlog.

| Challenge | Traffic | Reads | Key idea |
|---|---|---|---|
| High-Read Web App | 2,000 RPS | 80% | Cache protects the database |
| Real-Time ML Inference API | 3,500 RPS | 90% | Horizontal scaling behind load balancers |
| Streaming Data Pipeline | 5,000 RPS | 20% | Queue buffers writes; database must drain them |

## Simulation Model and Limitations
- A cache serves 85% of the reads it receives; writes go to the queue when one is connected.
- A queue delivers writes at the database's spare capacity. Anything above that is reported as backlog.
- Latency is an estimate that rises as a component gets busier. Capacities, latencies and costs are illustrative teaching values, not benchmarks.

---

## Setup & Local Execution Instructions
This application is built with zero external runtime dependencies using pure **HTML5, CSS3, SVG, and Vanilla JavaScript**.

### Option A: Open Directly in Browser
1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/scalelab-simulator.git
   cd scalelab-simulator
   ```
2. Open `index.html` directly in Google Chrome, Microsoft Edge, Firefox, or Safari.

### Option B: Serve via Local HTTP Server
```bash
python -m http.server 8000
```
Navigate to `http://localhost:8000` in your browser.
