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
**Multi-select: choose all that apply**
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

# Action.hacking.variety
_VERIS uses WASC's Threat Classification as a baseline for this list; descriptions of these attacks [can be found there](http://projects.webappsec.org/w/page/13246978/Threat%20Classification). We have considered incorporating or allowing other attack classifications (e.g., [CAPEC](http://capec.mitre.org/), and would appreciate feedback from the community on this._

**Question text:** What varieties or methods of hacking were involved?  
**Purpose:** The specific variety involved is essential to adequately describing the incident, assessing control weaknesses/vulnerabilities, and identifying mitigation strategies.

_The list of hacking varieties is quite long. You may wish to organize them into categories (e.g., “Authentication Attacks”) to aid users. The categories themselves should not be selectable._

## Values
**Multi-select: choose all that apply**
* Abuse of functionality: Abuse of functionality
* Brute force: Brute force or password guessing attacks
* Buffer overflow: Buffer overflow
* CSRF: Cross-site request forgery
* Cache poisoning: Cache poisoning
* Cryptanalysis: Cryptanalysis
* DoS: Denial of service
* Footprinting: Footprinting and fingerprinting
* Forced browsing: Forced browsing or predictable resource location
* Format string attack: Format string attack
* Fuzz testing: Fuzz testing
* HTTP Response Splitting: HTTP Response Splitting
* HTTP request smuggling: HTTP request smuggling
* HTTP request splitting: HTTP request splitting
* HTTP response smuggling: HTTP response smuggling
* Integer overflows: Integer overflows
* LDAP injection: LDAP injection
* Mail command injection: Mail command injection
* MitM: Man-in-the-middle attack
* Null byte injection: Null byte injection
* OS commanding: OS commanding
* Offline cracking: Offline password or key cracking (e.g. rainbow tables Hashcat JtR)
* Other: Other
* Path traversal: Path traversal
* Pass-the-hash: Pass-the-hash
* RFI: Remote file inclusion
* Reverse engineering: Reverse engineering
* Routing detour: Routing detour
* SQLi: SQL injection
* SSI injection: SSI injection
* Session fixation: Session fixation
* Session prediction: Credential or session prediction
* Session replay: Session replay
* Soap array abuse: Soap array abuse
* Special element injection: Special element injection
* URL redirector abuse: URL redirector abuse
* Unknown: Unknown
* Use of backdoor or C2: Use of Backdoor or C2 channel
* Use of stolen creds: Use of stolen authentication credentials
* Virtual machine escape: Virtual machine escape
* XML attribute blowup: XML attribute blowup
* XML entity expansion: XML entity expansion
* XML external entities: XML external entities
* XML injection: XML injection
* XPath injection: XPath injection
* XQuery injection: XQuery injection
* XSS: Cross-site scripting

# Action.hacking.vector
**Question text:** What was the vector or path of attack?  
**Purpose:** The vector of attack supplements information regarding the type selected above. In some cases, the same type of action conducted through different vectors requires very different defenses.

_This refers to intermediate assets or services exploited rather than the terminal point or target asset of the attack._

## Values
**Multi-select: choose all that apply**
* 3rd party desktop: 3rd party online desktop sharing (LogMeIn Go2Assist)
* Backdoor or C2: Backdoor or command and control channel
* Command shell: Remote shell
* Desktop sharing: Graphical desktop sharing (RDP VNC PCAnywhere Citrix)
* Other: Other
* Partner: Partner connection or credential
* Physical access: Physical access or connection (i.e. at keyboard or via cable) 
* Unknown: Unknown
* VPN: VPN
* Web application: Web application

# Action.hacking.cve
**Question text:** Enter any CVEs exploited through hacking.  
**Purpose:** Identifying the specific vulnerability exploited is useful on many levels. It enables one to determine the percentage of attacks that exploit vulnerabilities and which ones are exploited. The CVE also allows for useful secondary metrics like how long the vulnerability was publicly known, whether a patch existed (and for how long), etc.

This is a free-text field.

# Action.social.variety
**Question text:** What varieties of social tactics were involved?  
**Purpose:** The specific variety involved is essential to adequately describing the incident, assessing control weaknesses/vulnerabilities, and identifying mitigation strategies.

## Values
**Multi-select: choose all that apply**
* Baiting: Baiting (planting infected media)
* Bribery: Bribery or solicitation
* Elicitation: Elicitation (subtle extraction of info through conversation)
* Extortion: Extortion or blackmail
* Forgery: Forgery or counterfeiting (fake hardware software documents etc)
* Influence: Influence tactics (Leveraging authority or obligation framing etc)
* Phishing: Phishing (or any type of *ishing)
* Pretexting: Pretexting (dialogue leveraging invented scenario)
* Propaganda: Propaganda or disinformation
* Scam: Online scam or hoax (e.g. scareware 419 scam auction fraud)
* Spam: Spam (unsolicited or undesired email and advertisements)
* Other: Other
* Unknown: Unknown

# Action.social.vector
**Question text:** What vectors or communication channels were used?  
**Purpose:** Because the social tactics can be conducted through different vectors (e.g., pretexting over the phone or in-person), this helps to further establish policies and procedures and educate employees to recognize and resist social tactics.

## Values
**Multi-select: choose all that apply**
* Documents: Documents
* Email: Email
* IM: Instant messaging
* In-person: In-person
* Phone: Phone
* Removable media: Removable storage media
* SMS: SMS or texting
* Social media: Social media or networking
* Software: Software
* Website: Website
* Other: Other
* Unknown: Unknown

# Action.social.target
**Question text:** Who was the target of these social tactics?  
**Purpose:** Knowing who is targeted helps to focus policies and procedures and better educate appropriate employees to recognize and resist social attacks.

_Technically speaking, the human targets of a social attack should be represented as an Asset (People category ) in the A4 model. We ask specifically for it here because many forget to include them in the assets section. Please indulge us and pardon the redundancy._

## Values
**Multi-select: choose all that apply**
* Auditor: Auditor
* Call center: Call center staff
* Cashier: Cashier teller or waiter
* Customer: Customer (B2C)
* Developer: Software developer
* End-user: End-user or regular employee
* Executive: Executive or upper management
* Finance: Finance or accounting staff
* Former employee: Former employee
* Guard: Security guard
* Helpdesk: Helpdesk staff
* Human resources: Human resources staff
* Maintenance: Maintenance or janitorial staff
* Manager: Manager or supervisor
* Partner: Partner (B2B)
* System admin: System or network administrator
* Other: Other
* Unknown: Unknown

# Action.misuse.variety
**Question text:** What varieties of misuse were involved?  
**Purpose:** The specific variety involved is essential to adequately describing the incident, assessing control weaknesses/vulnerabilities, and identifying mitigation strategies.

## Values
**Multi-select: choose all that apply**
* Data mishandling: Handling of data in an unapproved manner
* Email misuse: Inappropriate use of email or IM
* Illicit content: Storage or distribution of illicit content
* Knowledge abuse: Abuse of private or entrusted knowledge
* Net misuse: Inappropriate use of network or Web access
* Possession abuse: Abuse of physical access to asset
* Privilege abuse: Abuse of system access privileges
* Unapproved hardware: Use of unapproved hardware or devices
* Unapproved software: Use of unapproved software or services
* Unapproved workaround: Unapproved workaround or shortcut
* Other:  Other
* Unknown: Unknown

# Action.misuse.vector
**Question text:** What vectors or access methods were misused?  
**Purpose:** Identifying the vector helps to further establish policies and procedures to deter, prevent, and detect misuse.

## Values
**Multi-select: choose all that apply**
* LAN access: Local network access within corporate facility
* Non-corporate: Non-corporate facilities or networks
* Physical access: Physical access within corporate facility
* Remote access: Remote access connection to corporate network (i.e. VPN)
* Other: Other
* Unknown: Unknown

# Action.physical.variety
**Question text:** What varieties of physical attacks were involved?  
**Purpose:** The specific variety involved is essential to adequately describing the incident, assessing control weaknesses/vulnerabilities, and identifying mitigation strategies.

## Values
**Multi-select: choose all that apply**
* Assault: Assault (threats or acts of physical violence)
* Bypassed controls: Bypassed physical barriers or controls
* Disabled controls: Disabled physical barriers or controls
* Connection: Connection
* Destruction: Destruction (deliberate damaging or disabling)
* Skimmer: Installing card skimming device
* Snooping: Snooping (sneak about to gain info or access)
* Surveillance: Surveillance (monitoring and observation)
* Tampering: Tampering (alter physical form or function)
* Theft: Theft (taking assets without permission)
* Wiretapping: Wiretapping (Physical tap to comms line)
* Other: Other
* Unknown: Unknown

# Action.physical.vector
**Question text:** How was access gained to the location(s)?  
**Purpose:** The way in which physical access was obtained has a direct bearing on which controls can effectively prevent it.

## Values
**Multi-select: choose all that apply**
* Partner facility: Partner facility or area
* Partner vehicle: Partner vehicle (e.g. delivery truck)
* Personal residence: Personal residence
* Personal vehicle: Personal vehicle
* Public facility: Public facility or area
* Public vehicle: Public vehicle (e.g. plane taxi)
* Privileged access: Held privileged access to location
* Uncontrolled location: The location was uncontrolled (public)
* Victim grounds: Victim outdoor grounds
* Victim public area: Victim public or customer area (e.g. lobby storefront)
* Victim secure area: Victim high security area (e.g. server room R&D labs)
* Victim work area: Victim private or work area (e.g. office space)
* Visitor privileges: Given temporary visitor access
* Other: Other
* Unknown: Unknown

# Action.error.variety
**Question text:** What varieties of errors were involved?  
**Purpose:** The specific variety involved is essential to adequately describing the incident, assessing control weaknesses/vulnerabilities, and identifying mitigation strategies.

## Values
**Multi-select: choose all that apply**
* Capacity shortage: Poor capacity planning
* Classification error: Classification or labeling error
* Data entry error: Data entry error
* Disposal error: Disposal error
* Gaffe: Gaffe (social or verbal slip)
* Loss: Loss or misplacement
* Maintenance error: Maintenance error
* Malfunction: Technical malfunction or glitch
* Misconfiguration: Misconfiguration
* Misdelivery: Misdelivery (direct or deliver to wrong recipient)
* Misinformation: Misinformation (unintentionally giving false info)
* Omission: Omission (something intended but not done)
* Physical accidents: Physical accidents (e.g. drops bumps spills)
* Programming error: Programming error (flaws or bugs in custom code)
* Publishing error: Publishing error (private info to public doc or site)
* Other: Other
* Unknown: Unknown

# Action.error.vector
**Question text:** Why did these errors occur?  
**Purpose:** Helps establish policies and procedures and educate employees on how errors can be avoided.

## Values
**Multi-select: choose all that apply**
* Carelessness: Carelessness
* Inadequate personnel: Inadequate or insufficient personnel
* Inadequate processes: Inadequate or insufficient processes
* Inadequate technology: Inadequate or insufficient technology resources
* Random error: Random error (no reason no fault)
* Other: Other
* Unknown: Unknown

# Action.environmental.variety
**Question text:** What varieties of environmental events were involved?  
**Purpose:** Helps establish strategies to avoid or recover from environmental events.

## Values
**Multi-select: choose all that apply**
* Deterioration: Deterioration and degradation
* EMI: Electromagnetic interference (EMI)
* ESD: Electrostatic discharge (ESD)
* Earthquake: Earthquake
* Fire: Fire
* Flood: Flood
* Hazmat: Hazardous material
* Humidity: Humidity
* Hurricane: Hurricane
* Ice: Ice and snow
* Landslide: Landslide
* Leak: Water leak
* Lightning: Lightning
* Meteorite: Meteorite
* Particulates: Particulate matter (e.g. dust smoke)
* Pathogen: Pathogen
* Power failure: Power failure or fluctuation
* Temperature: Extreme temperature
* Tornado: Tornado
* Tsunami: Tsunami
* Vermin: Vermin
* Volcano: Volcanic eruption
* Wind: Wind
* Other: Other
* Unknown: Unknown


# Notes
This is just a free-text field where the analyst can record any relevant information that was not adequately described by the other variables or which explains the choices the analyst made in coding the incident.