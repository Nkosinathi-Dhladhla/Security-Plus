# Threat actors
- A threat actor is the cause of an event that has an impact on the safety of another entity
- In simple terms, threat actor refers to a person, organization, or group responsible for causing/attempting to cause harm in a system.  
- The actions that they take often have an impact on others

### Attributes of threat actors
- Internal/external
  - Sometimes the threat actors can be from inside the organization. Sometimes they are outside the organization
- Resources/funding
  - If the threat actor does not have money they may have limited access to resources. If they have a large amount of money available they can provide a number of different attacks
- Level of sophistication/capability
  - Blindly runs scripts or automated vuln scans
  - Can write their own attacks/scripts

### Motivations of threat actors
- Financial gain
- Revenge
- Blackmail
- Disruption/chaos

### Different threat actors
#### Nation states
- External entity (Government and national security)
- Many possible motivations:
  - Data exfiltration
  - Revenge
  - Disruption
  - War
 
#### Unskilled attackers
- Attackers that run scripts without any knowledge of what is really happening
- Motivated by the hunt
  - Disruption
  - Data exfilration
- Can be internal or external but usually external
- Limited resources and no formal funding

#### Hacktivist 
- A hacker motivated by politics
- Often an external entity
- They perform very specific hacks
- DoS, web site defacing, private document release

#### Insider threat
- Motivated by revenge or financial gain
- They use the organizations resources against themselves
- The insider knows what to hit because attacks can be directed at vulnerable systems

#### Organized crime
- Professional criminals motivated by money
- Almost always an external entity
- They usually have structure. One person hacks, the other manages the exploits, another sells the data

#### Shadow IT 
- Within the organization and works around the existing policies and procedures of the IT department
- Builds their own infrastructure

## Summary of threat actors:
<img width="1152" height="864" alt="image" src="https://github.com/user-attachments/assets/1b6f88d9-5ed5-427f-bc95-263986e49c0a" />


# Common Threat Vectors
### Threat vector
- A threat vector is a method used by an attacker to gain access to your systems

### Common places of threat vectors
#### Message-based vectors
- Email: Malicious links in an email which leads you to a malicious site
- SMS: Attacks can also occur in an SMS directly in a text message
- Phishing attacks: Links in an email, links send via text
- Social engineering attacks

#### Image-based vectors
- It is more difficult to identify the threat in an image
- Some image formats can be a threat:
  - The SVG format
  - XML
- An attacker can inject code within the image

#### File-based vectors
- Files that we run on our systems can be a potential threat
  - Adobe PDF
  - ZIP/RAR files
  - Microsoft office
 
#### Voice call vectors 
- Vishing (Phishing over the phone)
- Spam over IP

#### Removable device vectors 
- Get around the firewall using USB flash drives

#### Vulnerable software vectors
- There's often many security vulnerabilities within a software. If the attackers find a vulnerability first, they might gain unauthorized access on the system and affect all the connected clients

#### Unsupported system vectors
- Patching is an important prevention tool

#### Unsecure network vectors
- The attackers know that your network creates a digital highway that allows them to move freely within the system
- This provides ease of access for the attackers
- E.g: If you have a wireless structure, make sure you are using the latest security protocols

#### Open service ports
- When you install a web server to a data center, there are a number of open ports available to provide services to the network.
- Most network-based services connect over a TCP or UDP (An "open" port)

#### Default credentials
- Most devices have default usernames and passwords
- You can find default credentials in the following website:
  - https://www.routerpasswords.com
 
#### Supply chain vectors
- This allows a third party to gain access to infrastructure by writing inside existing equipment being installed 

# Phishing 
- Phishing is a term used to describe social engineering that use communication methods to make you think something is real when it is not.
- Often delivered by email, text, etc.

# Impersonation 
- When an attacker pretends to be someone that they are not

### Goals of the attacker:
#### Eliciting information
- Extracting information from the victim
- This is often seen with vishing (Voice phishing)

#### Identity fraud
- When an attacker pretends to be you using your private information
- For example: An attacker uses your information to open up a credit card under your name and purchase things using that credit card

# Other Social Engineering attacks
### Misinformation/disinformation
- Disseminate factually incorrect information 
- Contains factually incorrect information to confuse a group of people

### Brand impersonation
- Pretend to be a well-known brand  (Coca-cola, McDonalds, Apple)

# Memory Injections
- Memory injection most commonly refers to a cybersecurity technique where code or data is written directly into the RAM of a running program so it executes inside that trusted process—helping attackers evade disk-based antivirus and inherit the host's permissions.
- Software that runs in the computer runs in the memory
- Malware needs memory in order to run/operate
- Memory contains processes such as DLLs, Threads, Buffers
- Malware runs in its own process

### DLL Injection 
- Dynamic-link library
- It is a type of executable on the system that many applications can use
- Attackers inject a path to a malicious DLL
- This is one of the most popular memory injection methods

# Buffer Overflows
- A buffer overflow attack happens when a program writes more data into a fixed-size memory space (a buffer) than it can hold, spilling into neighboring memory to crash the app, leak data, or run malicious code
- Think of a buffer like a 10-cup pitcher: if you pour 15 cups of water into it, the extra 5 cups spill onto the counter. In software, that "counter" is adjacent memory holding variables, pointers, or instructions

# Race Conditions
- When two events happen at the same time in the application and the application does not take into account that these two conditions are operating simultaneously.

### A common type of race condition:
**Time-of-check to time-of-use attack (TOCTOU)**
- The application checks the system to retrieve information then perform a function. But sometimes a different process occurs behind the scenes between the time info was retrieved and a function was performed.

# Malicious Updates 
- Always keep the operating systems updated. This helps to avoid any type of vulnerabilities
- Make sure the sources are trusted

# Operating system vulnerabilities
- An operating system is a foundational computing platform
- OS's are complex which means there's more opportunities for vulnerabilities
- vulnerabilities are there, we just have not found them yet
- To avoid any vulnerabilities always update your system and have a fallback plan

# SQL injection 
- SQL injection is when an attacker puts their own code into into information that is input to the application.
- SQLi allows the attacker to put their own SQL requests into an existing application.

 # Cross-site scripting (XSS)
 - One of the most common web app vulnerabilities.
 - XSS commonly uses Javascript

### Non-persistent/reflected attack
- This is when a third party website is configured in a way that allows scripts

### Persistent XSS attack
- When an attacker posts a message that includes a payload on a social media site.
- No specific target its all viewers to the page
- Everyone who views the message can have it posted to their page 

# Hardware vulnerabilities
- Hardware is a device that has an operating system running in it.
- Since these devices are connected to a network, they have a potential security risk
- This means that hardware systems could potentially have vulnerabilities

### Firmware 
- Firmware is the software/operating system running inside a hardware

### End of life
- Sometimes the manufacturer of these devices will inform you when a device is no longer able to be updated 
- End of Life (EOL)
  - Manufacturer stops selling a product but may continue supporting the product
- End of service life (EOSL)
  - Manufacturer stops selling a product and support is no longer available for the product

### Legacy platforms
- Legacy platforms referrers to devices that remained installed for a long time.
- Older operating systems, applications, middleware
- May require additional security protections

# Virtualization Vulnerabilities
- Virtual machines can appear anywhere and be built with different configurations
- VM has its own CPU, Storage, memory

### VM escape protection
- Allows the attacker to jump from one virtual machine to another on the same hypervisor

# Cloud specific vulnerabilities
- Many companies are using the cloud, which means they store data in the cloud
- Which is why it is important to find ways to maintain security for all of these cloud based applications.

### Attack the service
- Denial of Service (Dos)
- Authentication bypass (Take advantage of weak or faulty authentication)
- Directory traversal (Faulty configurations put data at risk)
- Remote code execution (Take advantage of unpatched systems)

### Attack the application
- Applications also have to be patched
- Application vulnerabilities include:
   - Log4j and Spring Cloud Function
   - XSS
   - SQLi
