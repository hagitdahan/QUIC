# Computer Networks Final Project
# QUIC Multiplexed Streams Simulator

**A simplified QUIC-like protocol simulator in Python**, designed to demonstrate how multiple streams can operate over a single connection with reliable delivery and performance tracking.

---

##  Features

- **Multiple concurrent streams** within a single connection
- **ACK handling** and flow completion signaling for each stream
- **Per-stream statistics**: throughput, packet rate, latency
- **Experimental analysis**: run simulations with varying number of streams and plot performance trends

---

##  Technology Stack

- **Language:** Python 3  
- **Libraries:** `matplotlib` (for plotting), `argparse` (for CLI options), `time` (for latency measurement)  
- Custom modules include:  
  - `Client.py` – handles sending data via simulated QUIC streams  
  - `Server.py` – receives and acknowledges data  
  - `QUIC.py` – core protocol logic for managing streams and ACKs  
  - `quic_statistics.py` – collects and formats stream-level metrics  
  - `file_buffer.py` & `file_handler.py` – simulate file or data handling per stream  
  - `Tests.py` – verify protocol behavior in different scenarios

---

##  Usage Instructions

1. **Clone the repository**:
   ```bash
   git clone https://github.com/hagitdahan/QUIC.git
   cd QUIC
