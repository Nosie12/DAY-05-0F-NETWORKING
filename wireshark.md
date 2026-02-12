# 🕵️ Wireshark – The Network Spy Glass

## 🤔 What is Wireshark?

Wireshark allows you to capture and analyze every packet traveling through your network.

It provides deep visibility into network communication and is widely used for:

- Network troubleshooting
- Security analysis
- Traffic inspection
- Protocol learning
- Digital forensics

Think of it as X-ray vision for the internet.

![Wireshark Capture](image/wireshark.png)


---

## 📥 Installation

Download Wireshark (FREE):

https://www.wireshark.org

Available for:
- Windows
- macOS
- Linux

---

# 🏁 Getting Started – The Basics

## 📊 The Main Screen Explained

| Column | Meaning | Simple Explanation |
|--------|----------|--------------------|
| No. | Packet Number | Just counting packets |
| Time | Time since capture started | When it happened |
| Source | Sender IP | Where it came from |
| Destination | Receiver IP | Where it's going |
| Protocol | Communication type | TCP, UDP, ICMP, etc. |
| Length | Packet size | Size in bytes |
| Info | Packet details | Ports + extra information |

💡 **Pro Tip:**  
Bytes × 8 = Bits (because 1 byte = 8 bits)

---

# 🎮 Your First Packet Capture

## ✅ Step 1: Select Your Interface

Choose your active network adapter:
- Wi-Fi
- Ethernet
- ens5 (Linux)

The correct one usually shows traffic activity.

---

## ✅ Step 2: Start Capturing

Click the blue shark fin icon  
OR press:

```
Ctrl + K
```

Packets will immediately begin appearing.

---

## ✅ Step 3: Generate Traffic

Open a browser and visit:

```
google.com
```

Or open a terminal and run:

```
ping 8.8.8.8
```

---

## ✅ Step 4: Stop Capture

Click the red square (Stop button).

---

# 🔍 The Famous TCP 3-Way Handshake

This is critical for networking knowledge.

```
CLIENT                             SERVER
  |                                   |
  |  1. SYN  ---------------------->  |
  |                                   |
  |  2. SYN-ACK  <------------------  |
  |                                   |
  |  3. ACK  ----------------------->  |
  |                                   |
      CONNECTION ESTABLISHED
```

### 🤝 What It Means

1. SYN → Client says: “Can we talk?”
2. SYN-ACK → Server replies: “Yes, I’m here.”
3. ACK → Client confirms: “Let’s communicate.”

Connection established.

---

## 🔎 How to Find It in Wireshark

Use this display filter:

```
tcp.flags.syn == 1
```

Look for three packets in sequence with matching port numbers.

That’s your handshake.

---

# 🎨 Display Filters – Your Super Power

| What You Want | Filter |
|---------------|--------|
| Only ping traffic | `icmp` |
| Only web traffic | `http or tls` |
| Specific IP | `ip.addr == 192.168.1.1` |
| From a specific source | `ip.src == 192.168.1.10` |
| To a specific destination | `ip.dst == 8.8.8.8` |
| Only SYN packets | `tcp.flags.syn == 1` |
| Only port 80 | `tcp.port == 80` |
| Multiple conditions (OR) | `http or icmp` |
| AND condition | `ip.src == 1.1.1.1 && tcp.port == 80` |

💡 Filter Shortcut:
Right-click a packet → Apply as Filter → Selected

---

# 🧠 Packet Deep Dive – OSI Model in Action

When you click a packet, the bottom pane reveals protocol layers.

```
FRAME (Layer 1 – Physical)
 └── Packet number, time, size

ETHERNET II (Layer 2 – Data Link)
 └── MAC addresses

INTERNET PROTOCOL (Layer 3 – Network)
 └── Source and destination IP addresses

TCP / UDP (Layer 4 – Transport)
 └── Port numbers, sequence numbers, flags

APPLICATION DATA (Layer 5–7)
 └── Actual message payload
```

Wireshark lets you see the OSI model working in real time.

---

# 💾 Saving Your Work – PCAP Files

## Method 1: Inside Wireshark

File → Save As → filename.pcapng

---

## Method 2: Using tcpdump (Command Line)

```bash
# Capture traffic and save to file
tcpdump -i any -w mycapture.pcap
```

You can open `.pcap` or `.pcapng` files later in Wireshark.

---

## 🕵️ Why This Is Powerful

- Capture traffic on a server
- Save the file
- Send it to a colleague
- Analyze remotely
- Perform network forensics
- Investigate security incidents

This is real-world network engineering and cybersecurity workflow.

---

# 🧠 Key Concepts Practiced

- Packet capture
- TCP 3-way handshake
- ICMP analysis
- Display filters
- Protocol inspection
- OSI model mapping
- Traffic analysis fundamentals

---

# 🚀 Skills Demonstrated

- Network traffic analysis
- Protocol troubleshooting
- Packet filtering
- CLI packet capture (tcpdump)
- Practical networking visibility
- Understanding client-server communication

---

# 📎 Files Included

- Sample `.pcapng` capture file
- Screenshot of packet capture
- Screenshot of TCP handshake
- README documentation

---

# 🏆 Outcome

Successfully captured and analyzed live network traffic.

This lab builds a strong foundation for:

- Network troubleshooting
- Cybersecurity analysis
- SOC analyst skills
- Threat detection
- Incident response
- Advanced packet analysis
