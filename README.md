# -TryHackMe-Cyber-Kill-Chain-Write-up
The Cyber Kill Chain is a framework developed by Lockheed Martin to understand and prevent cyber attacks. It divides an attack into seven distinct stages, allowing defenders to identify and stop adversaries at each phase.


⚙️ The 7 Stages

Reconnaissance
The attacker gathers information about the target — open ports, technologies, domains, employees, etc.

Goal: Identify weaknesses and prepare for exploitation.

Weaponization
Creating or configuring a malicious payload (e.g., malware, phishing document).

Goal: Build a tool for delivering the attack.

Delivery
Sending the payload via email, USB, drive-by download, or another method.

Goal: Get the payload onto the target system.

Exploitation
The payload triggers an exploit that takes advantage of a vulnerability.

Goal: Execute attacker’s code.

Installation
Installing backdoors or persistence mechanisms.

Goal: Maintain access even after reboots or patches.

Command & Control (C2)
Establishing a communication channel with the attacker’s server.

Goal: Remote control over the compromised system.

Actions on Objectives
The attacker performs their main goal — data theft, sabotage, or espionage.

Goal: Achieve mission objectives undetected.

🧩 Key Takeaways

Each stage offers a chance to detect and stop the attack.

Blue Teamers should monitor every layer — from reconnaissance logs to C2 traffic.

Understanding the attack chain helps both Red Teams (simulate) and Blue Teams (defend).

💬 Reflection

Completing this room helped me understand the attacker’s mindset and how defenders can break the chain before damage occurs.

Every stage is a lesson on how offense and defense intertwine in cybersecurity.

🧰 Tools Mentioned

Nmap

Shodan

Wireshark

Maltego

Metasploit

📅 Completed On

October 17, 2025

🏷️ Tags

#TryHackMe #CyberSecurity #RedTeam #BlueTeam #EthicalHacking #KillChain
