<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/server-room.png">
    <img src="./assets/server-room.gif" width="100%" alt="Pixel art of a dark server room with blinking racks and one server flagged red, with the name Ansh Gupta. A row of short and long lights glows on the floor.">
  </picture>
</p>

I'm **Ansh Gupta**, an aspiring SOC analyst. I build tools that detect threats and explain their decisions, and I train students in ethical hacking.

**Open to SOC Analyst and Security Analyst internships.**

### Featured projects

<p align="center">
  <a href="https://github.com/anshgupta8381-jpg/agentguard-testbed"><img src="./assets/agentguard-rack.svg" width="32%" alt="AgentGuard, an LLM agent security testbed: 100 attacks, 10 defences"></a>
  <a href="https://github.com/anshgupta8381-jpg/Network-Intrusion-Detection-System"><img src="./assets/nids-rack.svg" width="32%" alt="Network Intrusion Detection System: 94.72% accuracy on CICIDS2017, 2.8M+ flows"></a>
  <a href="https://github.com/anshgupta8381-jpg/malware-xai"><img src="./assets/threatlens-rack.svg" width="32%" alt="ThreatLens XAI, an explainable static malware classifier: 98.45% accuracy, 4 classes"></a>
</p>

### Skills

| Area | Tools and topics |
| :-- | :-- |
| **Security** | Intrusion detection, malware analysis, threat detection, ethical hacking |
| **AI security** | Prompt injection testing, OWASP LLM and Agentic Top 10, RAG, MCP |
| **Networking** | CCNA topics, TCP/IP, Wireshark, Nmap, PCAP analysis |
| **Systems** | Red Hat Linux, Kali Linux, AWS |
| **Programming and ML** | Python, SQL, C, C++, scikit-learn, XGBoost, SHAP |

### Try the challenge

A three-stage CTF is hidden in this profile. Look at the yellow lights on the floor of the banner, then open the logs.

<details>
<summary><img src="./assets/night-shift.svg" width="92%" align="middle" alt="Night Shift, a three-stage CTF. Open the logs."></summary>

**NIGHT SHIFT** &nbsp; A server just turned red. Find out who did it before your shift ends.

### 01 · The floor lights

The yellow lights on the floor are a signal. A short light is a dot, a long light is a dash, and a wider gap starts a new letter. Read them left to right to get a four-letter word.

Light transcript &nbsp; <code>.--.</code> &nbsp; <code>---</code> &nbsp; <code>.-.</code> &nbsp; <code>-</code>

### 02 · The access log

One host is scanning the network. The noisiest host is not always the guilty one. Find the scanner and keep the **last number** of its IP address.

```text
22:01:07  SRC=10.0.4.12  DPT=443
22:01:09  SRC=10.0.4.31  DPT=53
22:01:12  SRC=10.0.4.47  DPT=22
22:01:15  SRC=10.0.4.12  DPT=443
22:01:16  SRC=10.0.4.12  DPT=443
22:01:21  SRC=10.0.4.47  DPT=80
22:01:24  SRC=10.0.4.31  DPT=443
22:01:28  SRC=10.0.4.12  DPT=443
22:01:30  SRC=10.0.4.47  DPT=445
22:01:33  SRC=10.0.4.12  DPT=80
22:01:35  SRC=10.0.4.12  DPT=443
22:01:39  SRC=10.0.4.47  DPT=3389
22:01:42  SRC=10.0.4.31  DPT=53
22:01:44  SRC=10.0.4.12  DPT=443
```

### 03 · The sealed message

Join your word (in capitals) and your number, with no space. That is the key. XOR it with the bytes below, repeating the key as needed.

```text
11 01 01 1c 4f 43 38 2a 0d 38 55 5a 20 10 21 31 51 44 0f 2a 24 31 46 4e 0f 3c 31 35 5a 4a
```

The result is your flag, in the form <code>ANSH{...}</code>. To check it, compare its SHA-256 hash:

```text
791e087c5d55605841b71506c014b73d58e3ec4c2b72f024478ebdac241406b0
```

</details>

<p align="center">
  <a href="https://www.linkedin.com/in/anshgupta-security"><img src="./assets/linkedin-rack.svg" height="40" alt="LinkedIn"></a>&nbsp;
  <a href="https://github.com/anshgupta8381-jpg/Cybersecurity-Learning-Journey-"><img src="./assets/journey-rack.svg" height="40" alt="Learning Journey"></a>
</p>
