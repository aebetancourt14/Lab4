# WES 237A: Introduction to Embedded System Design
## Lab 4: Network Communication (Winter 2026)

### Project Overview
This lab explores the fundamentals of network communication using the PYNQ-Z2 board. The primary objectives were to configure network interfaces, implement a Python-based client-server architecture using the `socket` library, and analyze the underlying TCP/IP protocol stack using Wireshark.

---

### 1. Network Configuration
To establish a connection, the PYNQ board was connected via Ethernet to a network switch. The following network parameters were identified:

* **Board IP (eth0):** 192.168.0.177
* **Board Netmask:** 255.255.255.0
* **Local Machine IP:** 100.81.33.73
* **Static USB Interface:** `eth0:1` (192.168.2.99)

#### Group Network (Lab_Group3_Router)
* **AnthonyPC:** 192.168.0.119
* **Anthony PYNQ:** 192.168.0.177
* **Joe PYNQ:** 192.168.0.176

---

### 2. Socket Programming
The lab involved implementing a TCP stream between two PYNQ boards and between a board and a local lab machine.

#### Server-Side Operations
1. **Initialize:** `socket.socket(socket.AF_INET, socket.SOCK_STREAM)`
2. **Bind:** Assign the IP and port (e.g., 12345) to the socket.
3. **Listen:** Set the socket to listen for incoming connection requests.
4. **Accept:** Establish the connection with the client.

#### Client-Side Operations
1. **Initialize:** Create the socket object.
2. **Connect:** Reach out to the server's IP and port.
3. **Send/Receive:** Communicate data using `sendall()` and `recv()`.

---

### 3. Protocol Analysis
Using Wireshark, the TCP three-way handshake was observed during the initiation of the connection.

* **Handshake Sequence:** SYN -> SYN-ACK -> ACK
* **Sequence Numbers:** The initial relative sequence number for the SYN segment was 0 (Raw: 1928725354).
* **Verification:** The "SYN" flag in the TCP header identifies the segment as a synchronization request.

---

### 4. Files in this Repository
* `sockets_example.ipynb`: Jupyter Notebook containing the core Python implementation.
* `server_script.py`: The modified server script used for local machine communication.

---
