These are the enumerations and free-text fields defined in VERIS version 1.3 for subfields in Malware, Hacking, Social, Misuse, Physical, Error, and Environmental actions.

# Action.malware.variety
**Question text:** What varieties or functions of malware were involved?
**Purpose:** In the short term, variety is necessary to adequately describe the incident and its ramifications. In the long term, it gives insight into the evolving nature of malware and how criminals use it.
## Values
**Multi-select: choose all that apply**
* Adminware: System or network utilities (e.g., PsTools, Netcat)
* Adware: Adware
* Backdoor: Backdoor (enable remote access)
* Brute force: Brute force attack
* C2: Command and control (C2)
* Capture app data: Capture data from application or system process
* Capture stored data: Capture data stored on system disk
* Click fraud: Click fraud or Bitcoin mining
* Client-side attack: Client-side or browser attack (e.g., redirection, XSS, MitB)
* Destroy data: Destroy or corrupt stored data
* Disable controls: Disable or interfere with security controls
* DoS: DoS attack
* Downloader: Downloader (pull updates or other malware)
* Exploit vuln: Exploit vulnerability in code (vs misconfig or weakness)
* Export data: Export data to another site or system
* Packet sniffer: Packet sniffer (capture data from network)
* Password dumper: Password dumper (extract credential hashes)
* Ram scraper: Ram scraper or memory parser (capture data from volatile memory)
* Ransomware: Ransomware (encrypt or seize stored data)
* Rootkit: Rootkit (maintain local privileges and stealth)
* SQL injection: SQL injection attack
* Scan network: Scan or footprint network
* Spam: Send spam
* Spyware/Keylogger: Spyware, keylogger or form-grabber (capture user input or activity)
* Worm: Worm (propagate to other systems or devices)
* Other: Other
* Unknown: Unknown

# Action.malware.vector
**Question text:** What were the vectors or paths of infection?
**Purpose:** Understanding how malware was introduced into the network or system is essential to assessing control weaknesses/vulnerabilities and identifying mitigation strategies.
## Values
* Direct install: Directly installed or inserted by threat agent (after system access)
* Download by malware: Downloaded and installed by local malware
* Email attachment: Email via user-executed attachment
* Email autoexecute: Email via automatic execution
* Email link: Email via embedded link
* Instant messaging: Instant Messaging
* Network propagation: Network propagation
* Remote injection: Remotely injected by agent (i.e. via SQLi)
* Removable media: Removable storage media or devices
* Software update: Included in automated software update
* Web download: Web via user-executed or downloaded content
* Web drive-by: Web via auto-executed or "drive-by" infection
* Other: Other
* Unknown: Unknown

# Action.malware.cve
**Question text:** Enter any CVEs exploited by this malware.
**Purpose:** Identifying the specific vulnerability exploited is useful on many levels. It enables one to determine the percentage of malware that exploit vulnerabilities and which ones are exploited. The vulnerability ID also allows for useful secondary metrics like how long the vulnerability was publicly known, whether a patch existed (and for how long), etc.

This is a free-text field.

# Action.malware.name
**Question text:** Common name or strain  
**Purpose:** Collecting (and hopefully sharing) attributes like these can aid more effective detection and response.

This is a free-text field.

# Notes
This is just a free-text field where the analyst can record any relevant information that was not adequately described by the other variables or which explains the choices the analyst made in coding the incident.