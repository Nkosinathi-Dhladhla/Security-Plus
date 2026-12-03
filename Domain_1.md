# Domain 1: General Security Concepts (Weight 12%) 

# Security Controls
- Anything that reduces the risk of a security threat or protects an organization's systems, data, or people

## Control Categories
### Technical controls: 
Protecting systems using technology
- E.g: Firewalls, anti-virus, Encryption

### Managerial controls: 
Policies created by management that explain to people the best way to manage their computers or data
- Administrative controls associated with security design and implementation
- E.g: Security policies, standard operating procedures

### Operational controls: 
Using people to implement and set these controls instead of systems
- E.g: Security guards, security awareness training, backup procedures

### Physical controls: 
Controls that limits someone's access to a building, a room, or a device
- Locks
- CCTV cameras
- Security guards
- Fences

## Control types
Control categories are who or what implements the control. Control types are what is the control's purpose.

### Preventive control type
Stops an attack before it happens
E.g:
- Firewall
- Follow security policy
- Guard shack checks all identification
- Enable door locks (Physical devices preventing access to a room)

### Deterrent control types
This control type does not directly prevent access but it discourages an intrusion attempt. In simpler terms it makes the attacker think twice before attacking
E.g:
- Application splash screens that provides security information and restricts people who are not authorized to gain access in the system
- Threat of demotion/dismissal
- Front reception desk
- Posted warning signs

### Detective control types
This control type detects that something has happened
E.g:
- Collect and review system logs
- Review login reports
- Regularly patrol the property
- Enable motion detectors

### Corrective control types
Fixes the problem after an incident 
E.g: 
- Restoring from backups can mitigate a ransomware infection
- Create policies for reporting security issues
- Contact law enforcement to manage criminal activity
- Use a fire extinguisher 

### Compensating control types
- Provides an alternative when the ideal control can't be used
E.g:
- Firewall blocks a specific application instead of patching the app
- Implement a separation of duties
- Require simultaneous guard duties
- Generator used after power outage

### Directive control type
- Tells people what they should do 
E.g:
- Store all sensitive files in a protected folder
- Create compliance policies and procedures
- Train users on proper security policy
- Post a sign for "Authorized Personnel Only"

In case you are confused think of it like this:
- Category = What kind of vehicle is it? (SUV, sedan, Truck)
- Type: What is the vehicle used for (Transporting people, towing, racing)

<img width="1109" height="429" alt="Screenshot (11)" src="https://github.com/user-attachments/assets/29f00d11-927d-417c-bdcc-f17bb97311fc" />

# The CIA Triad (Confidentiality, Integrity, Availability)
- The most important security concept. These are the three goals of security 

## Confidentiality 
- Keep information secret so only authorized people can access it
- Certain information should only be known to certain people
E.g: 
- Passwords
- Encryption
- Access control
- Example: Your bank account should only be visible to you and the bank, not everyone on the internet

## Integrity
- Ensure that information is accurate and has not been altered without authorization
E.g:
- Hashing: Map data of an arbitrary length to data of a fixed length
- Digital signatures: Takes a hash and encrypts it with an asymmetric encryption algorithm
- Certificates: To be able to identify devices or people
- Non-repudiation: Provides proof of integrity
- Example: If you transfer R500 to a friend, integrity ensures it doesn't get changed to R5,000 while being processed.

## Availability
- Make sure systems and data are available when authorized users need them
E.g:
- Backups
- Redundant servers
- Disaster recovery plans
- Example: An online banking website should still work when you need to check your balance

# Non-repudiation 
- Non-repudiation provides proof that a particular person performed an action.

## Proof of integrity 
- Proof of integrity means that any data that we receive we can verify that it is exactly the same as the data we sent. Verifying that it has not been altered.
- In cryptography we use a hash to protect this data. A hash is a short string of text that we can create based on data that is contained within the plane text.
- If the data changes the hash changes
- If the hash is different then the data integrity has been compromised.

## Proof of origin 
- Using these hashes we can provide proof of integrity.
- We can also add an additional level of integrity called proof of origin where we can verify the person that sent the data to us. Sometimes you will see this refer to as Authentication.
- Provide non-repudiation (Make sure that the data that was sent is not fake, in other words its making sure that the data comes from the condescending party).
- Sign with the private key that is only known to the person who is sending the data.
- A public key is used to verify the private key. This verifies that the information received is not only the same as what was sent but we know that it had to be sent by the person who provided the digital signature.
- You share the public key openly to encrypt data or verify signatures, while keeping the private key secret to decrypt data or create signatures

### Creating a digital signature:
- Think of a conversation between Alice and Bob
  - Alice sends a message to Bob saying: "you're hired Bob"
  - The first thing that happens when a message is sent, a Hash of the message is created
  - That Hash is encrypted with a private key to verify that it truly came from Alice
  - That encrypted hash is sent along with the plain text and digital signature so that Bob receives the message.
 
### Verifying the digital signature
- We will continue the same example.
  - Bob receives that message with the digital signature
  - Bob will use Alice's public key to examine the digital signature, and decrypt it using that public key.
  - Once the decryption has taken place, we are gonna have the original hash created from the message.
  - Bob wants to see if the Hash that was in that digital signature matches the hash of what he received.
  - So he is gonna perform the same hashing function that Alice originally performed.
  - Bob will compare to see if the hash that included the digital signature is the same as the hash that he created from the plain text.
  - If it matches we will know that the message had to be sent from Alice. 

# IAAA Framework (Identification, Authentication, Authorization, Accountability)
### Identification
- This is who you claim to be
- Usually your username

### Authentication
- Proving that you are who you say you are
- Password and other authentication factors

### Authorization 
- What access do you have based on your identification and authentication

### Accounting
- A log of exactly what happened 
- Login time, data, and logout time

## Authorization Models
- After the authentication process we authorize the device to have access to resources within our network using the authorization models
- There is a big list of different authorization models

# Gap Analysis 
- Gap Analysis is used to compare where you are now (the current state) with where you want to be (the desired future state). The "gap" is the difference between those two states, and the analysis helps identify what needs to change to close it.

## Gap analysis process:
- Choosing a framework (Work towards a known baseline by determining the end goal)
- Evaluate people and processes.
- Compare and contrast the existing systems running
- Detail a baseline stating where we are and where we would like to be 

# Zero Trust 
- Zero trust is an approach to network security where you have to authenticate or prove yourself each time you want to gain access to a particular resource.

## Ways to start implementing zero trust within a network
### Planes of operation
- planes of operation are logical separations that divide device or system functions by role. Separating these functions improves speed, security, scalability, and reliability.
- Taking security devices and breaking them to smaller components
- Data Plane:
   - The Part of the device performing the security process
   - Switch, router, firewall
- Control Plane:
   - This is where we manage all the actions occurring in the data plane
   - This is where we configure policies and rules 
   - Determines how networks should be forwarded
 
# Physical Security
## Barricade 
- Prevents access to certain areas

## Access control vestibules
- This is where there is a room you must pass through to gain access to other accessibility

## Fence
- Build a perimeter ( Usually very obvious.)
- Transparent/opague, Robust, Prevent climbing

## Video surveillance
- CCTV

## Guards and access badges
- Security guard

# Deception and Disruption
- Disruption is preventing or interrupting an attacker's ability to operate
- Deception is used to mislead attackers or make them reveal themselves

## Types/forms of Deception technology: Honey-Something deliberately made attractive to an attacker. 
### Honeypot
- A way to attract the attackers to your system and keep them involved in the system to see what type of security techniques they're trying to use
- In simpler terms it is fake systems designed to attract attackers

### Honeynet
- A network containing multiple honeypots
- Consists of workstations, servers, and firewalls

### Honeyfile
- A fake file designed to attract an attacker
- Files that have fake information or they may be files that appear to be very important
- If someone gains access to the files you may want to have alerts

### Honeytokens 
- A honeytoken is a fake, realistic piece of digital data planted inside a system or network to detect unauthorized access. Because legitimate users and normal workflows never use it, any interaction with a honeytoken triggers a high-confidence security alert.
- A piece of information or credential that can alert defenders when its used
- Tracks the malicious actors

# Change Management
- When making a change to an application or operating system the change is usually based in a single computer. But making a change within a company one single change could affect thousands of systems. So when making a change you need to go through a formal process to make sure that the change is going to work properly.
- The company should set policies that employees must follow

## In order to have a safe change process, the company must follow the following change approval process: 
- Complete the request forms
- Determine the purpose of the change
- Identify the scope of the change
- Schedule a date and time of the change
- Determine affected systems and the impact
- Analyze the risk associated with the change
- Get approval from the change control board
- Get end-user acceptance after the change is complete

# Technical change management *(Re-Watch the video)
- Technical change management refers to the implementation of the change management discussed in the previous points
- Change management is often concerned with what needs to change and technical change is who will implement the change management

# Public Key Infrastructure (PKI)
- Refers to policies, procedures, hardware, software, people that is responsible for creating, distributing, managing, storing, revoking, and performing other processes associated with digital certificates
- In simpler terms it is a digital trust system that proves who or what you are interacting with online and keeps your data private

### Symmetric encryption
- Means that anytime you decrypt something you use the same key that you used to encrypt that information (A single, shared key)

### Asymmetric encryption
- Means that you use two different keys to encrypt and decrypt
- when creating these keys you will assign one of them as the private key and the other as a public key
- Private key:
  - The private key is the one that one person/device has access to
- Public key
  - The public key is the one that anyone has access to. Anyone can see or use this key
 
### The key pair
- Building both the public and the private key at the same time

### Key escrow
- This when a third party holds your decryption keys
- When dealing with a single person who happens to have their own public and private key pair, it is up to the individual to manage those

# Encrypting Data 
- Encryption is very important for protecting data on storage devices.

### Database encryption 
- Database encryption is protecting stored and transmitted data
- Transparent encryption:
  - Encrypting all database information with a symmetric key
- Record level encryption:
  - Encrypt individual columns
  - Use separate symmetric keys
- It is important not to encrypt everything in the database only sensitive content

### Transport encryption
- Protect data traversing the network
- Encryption in the application
- VPN (Encrypts all data transmitted over the network)

### Encryption algorithms
- For both sides to have a successful encryption and decryption an encryption algorithm is used.
- Encryption algorithm is formula used to encrypt and decrypt
- It is important for both parties to use the same encryption algorithm

### Cryptographic keys
- You have to have a proper key in encryption and decryption
- That key is what determines the output

### Key lengths
- Larger keys tend to be more secure
- 128-bit or larger symmetric keys are commons

# Key Exchange 
- Encrypting a large amount of data over the internet will bring up a logistical challenge. How do you share that encryption key between those two people without physically transferring that encryption key medium like the internet. This can be done in one of the following ways:
- **Out-of-band key exchange**
  - Don't send the symmetric key over the network
  - Telephone, courier, in-person
 
- ***In-band key exchange**
  - It's on the network
  - Protect the key with additional encryption mechanisms e.g: Use an asymmetric encryption to deliver a symmetric key. Send that symmetric key to a third party, and they can decrypt it to obtain the symmetric key.
  - This will allow us to securely transfer the encryption keys through the network
- This is something commonly done for keys that may only be used for a short period of time

- **Sharing a symmetric key using asymmetric encryption**
  - Client encrypts a random (symmetric) key with a server's public key
  - The server decrypts this shared key and uses it to encrypt data
  - This is the session key 

# Encryption Technologies
### Trusted Platform Module (TPM) 
- If you were to look at a modern motherboard you would find a chip or subsystem called TPM
- A TPM is hardware that is designed to provide cryptographic functions to the computer
- **Persistent Memory**
  - Keys created and burned into this TPM, unique only to this machine

- **Versatile Memory**
  - You can have the TPM create and store those keys within the system
  - This can also securely store the keys on the local machine
  - This is password protected
- TPM provides encryption function for a single device
- If you want to provide encryption for thousands of devices, Hardware Security Module (HSM) can be used

### Hardware Security Module
  - Used in large environments
  - Usually clustered together with a redundant power supply
  - Many of these have a separate plugin card or separate hardware that can connect to the HSM
  - This is also designed to securely store keys
 
#### Key management system
- This is used to manage all of these keys
- This management system can be run On-premises or on the cloud
- Often provided as third-party software

#### Keeping data private
- One of the ways to provide privacy of data is through the secure enclave
- **Secure enclave**
  - A protected area for our secrets
  - This is a separate processor who's primary goal is to keep data secure and private
  - Has its own boot ROM
  - Monitors the system boot process
  - Real-time memory encryption
 
# Obfuscation
- Obfuscation is a process where you take something easy to understand and make it difficult to understand
- Hiding information in plain sight

### Steganography
- One of the ways Obfuscation is used is through steganography. This is when information is hidden inside an image

#### Common steganography techniques
- Information can be hidden in network traffics
  - Embed messages in TCP packets
- Use an image
- Invisible watermarks
  - Yellow dots on printers
- Audio steganography
  - Similar to image steganography but the info is hidden in an audio
- Video steganography
  - Similar to image but hidden in the video
 
### Tokenization
- This is a popular form of obfuscation. This is taking sensitive data and replace it with a token
  - E.g: SSN 266-12-1112 is now 691-61-8539
- This isn't encryption or hashing. The original data and token are not mathematically related. 

### Data masking
- This is another type of data obfuscation where you hide some of the original data using an asterisk.
  - E.g: ************2512
 
# Hashing and Digital signature
### Hashes
- A hash is used to represent data as a short string of text
- This cryptographic hash is not encryption. You cannot recreate the data if the only thing you have is the hash. Just as how you cannot recreate a person if all you have is their fingerprint
- A hash can be used to verify that a document downloaded is the same as the original
- These hashes can also be used to create a digital signature

#### Collision
- Different inputs should never create the same hash. If they do then its a collision
- MD5 has a collision problem so it is not advised to be used

### Adding some salt
- A password is protected using a hash. Additional information is added on the password to make it more difficult to brute force. This additional information is called salt

### Digital signature
- Hashes are also used to create something we call a digital signature. A digital signature is very similar to a signature you might use on any other document. But this one is a digital version that proves that the message received was not changed during the process of sending the message to you.
- Proves non-repudiation
- The digital signature is signed using a private key
- A public key is used to verify the digital signature

# Blockchain Technology
- Often described as a distributed ledger. It is used to keep track of transactions
- Everyone participating on a blockchain can maintain the ledger

### Practical applications:
- Payment processing
- Digital identification
- Digital voting

# Certificates (Re-wacth video later)
- A digital certificate is a file that contains both a public key and digital signature
- A digital signatures adds trust

### What is in a digital certificate 
- X.509 (Standard format)
- Certificate details:
  - Serial number
  - Version
  - Signature Algorithm
  - Issuer
  - Name of cert holder
  - Public key
  - Extensions
  - And more...
 
### Root of trust 
- This is an inherently trusted component

### Third party certificate authorities
- This process that a browser uses to trust a website is built in to the browser 
