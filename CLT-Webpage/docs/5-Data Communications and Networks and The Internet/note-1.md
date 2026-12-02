# DATA COMMUNICATIONS, COMPUTER NETWORKS, AND THE INTERNET



# PART ONE: DATA COMMUNICATIONS AND COMPUTER NETWORKS

## 1.0 Introduction to Data Communications

### 1.1 What Is Data Communication?

Data communication refers to the process of exchanging information between two or more electronic devices through a transmission medium.

The devices involved may include computers, smartphones, servers, printers, routers, and other network-enabled equipment.

For example, when a student sends an email to a lecturer, information travels from the student's device through a network to the recipient's email server. The lecturer can then retrieve the message using an email application.

Data communication makes it possible for individuals and organisations to exchange information regardless of their physical locations.

### 1.2 Components of a Data Communication System

A basic data communication system consists of five major components.

| Component | Description | Example |
|---|---|---|
| Sender | The device that originates and sends information. | Laptop sending an email |
| Receiver | The device that receives the information. | Lecturer's smartphone |
| Message | The information being communicated. | Text, image, audio, or video |
| Transmission medium | The physical or wireless path through which information travels. | Fibre-optic cable or Wi-Fi |
| Protocol | The rules that govern how information is transmitted and received. | TCP, IP, HTTP |

**Example: Sending a WhatsApp message**

1. The sender types a message on a smartphone.
2. The smartphone converts the message into digital data.
3. The data is transmitted through a network connection.
4. Network protocols control how the data is communicated.
5. The recipient's device receives and displays the message.

### 1.3 Characteristics of Effective Data Communication

An effective data communication system should demonstrate the following characteristics:

- **Delivery:** Data must reach the intended destination.
- **Accuracy:** Data should arrive without errors or unintended modification.
- **Timeliness:** Data should arrive within an acceptable period.
- **Low jitter:** Variation in packet arrival times should be sufficiently small, particularly for real-time applications such as video conferencing.

For example, delayed information may be acceptable when downloading a document, but excessive delay during an online meeting can make conversation difficult.

---

## 2.0 Types of Data in Communication Systems

Data refers to information that can be represented, processed, stored, and transmitted by electronic systems.

Common types of data include:

### 2.1 Text Data

Text data consists of letters, numbers, punctuation marks, and other characters.

Examples include:

- Emails.
- SMS messages.
- Word-processing documents.
- Online articles.
- Student examination records.

Computers represent text using character encoding standards such as ASCII and Unicode.

### 2.2 Numeric Data

Numeric data consists of numbers that can be used in calculations, measurements, and statistical analysis.

Examples include:

- Examination scores.
- Bank balances.
- Temperature readings.
- Financial transactions.
- Population statistics.

### 2.3 Image and Graphics Data

Image data represents visual information, including photographs, diagrams, illustrations, and charts.

Common image formats include JPEG, PNG, GIF, and WebP.

For example, a student uploading a photograph of an assignment to an online learning platform is transmitting image data.

### 2.4 Audio Data

Audio data represents sound, including human speech, music, and environmental sounds.

Examples include:

- Voice recordings.
- Telephone conversations.
- Podcasts.
- Music streaming.
- Audio messages.

### 2.5 Video Data

Video data represents moving visual information, usually accompanied by audio.

Examples include:

- Online lectures.
- Video conferencing.
- Movies.
- Live broadcasts.
- Security camera recordings.

Video communication often requires high bandwidth because it involves transmitting many images over time, sometimes alongside audio.

---

## 3.0 Communication Signals

A communication signal is an electrical, optical, or electromagnetic representation of information that can travel through a transmission medium.

The two major categories of signals are analog and digital signals.

### 3.1 Analog Signals

An analog signal is a continuous signal that changes smoothly over time.

Its values can vary continuously within a range.

Analog signals are commonly described using:

- **Amplitude:** The strength or height of the signal.
- **Frequency:** The number of complete cycles occurring per second, measured in Hertz (Hz).
- **Phase:** The relative position of a waveform within its cycle.

Examples include traditional radio transmissions and analogue audio signals.

### 3.2 Digital Signals

A digital signal represents information using discrete values.

In digital computer systems, information is commonly represented using binary digits:

- `0` represents one binary state.
- `1` represents another binary state.

A sequence of binary digits can represent text, images, sound, video, and other forms of information.

For example, computers can encode the word `HELLO` into binary using a character encoding system.

### 3.3 Differences Between Analog and Digital Signals

| Analog Signals | Digital Signals |
|---|---|
| Continuous in nature. | Represented using discrete values. |
| Can take a range of values. | Commonly represented using binary digits. |
| More susceptible to accumulated noise and distortion in many transmission situations. | Can often be regenerated to reduce accumulated noise effects. |
| Used in traditional radio and analogue audio systems. | Used extensively in computers and digital networks. |
| Quality may degrade progressively with noise. | Errors can sometimes be detected and corrected using appropriate techniques. |

### 3.4 Conversion Between Analog and Digital Signals

Many real-world signals, such as human speech, are naturally analog. Computers, however, process information digitally.

An Analog-to-Digital Converter (ADC) converts analog signals into digital representations.

A Digital-to-Analog Converter (DAC) converts digital representations into analog signals.

For example, when a person speaks into a smartphone, the microphone captures sound and the device converts it into digital data for processing and transmission.

---

## 4.0 Data Communication Channels and Transmission Media

A communication channel is the path through which information travels from a sender to a receiver.

Transmission media are generally classified into two major categories:

1. Guided transmission media.
2. Unguided transmission media.

### 4.1 Guided Transmission Media

Guided media use a physical path, such as a cable, to carry signals.

#### A. Twisted-Pair Cable

Twisted-pair cable consists of two insulated copper wires twisted around each other to reduce electromagnetic interference.

It is commonly used in telephone systems and Ethernet networks.

Two common categories are:

- **Unshielded Twisted Pair (UTP):** Does not have additional metallic shielding.
- **Shielded Twisted Pair (STP):** Includes shielding to reduce electromagnetic interference.

Common Ethernet cable categories include Cat5e, Cat6, and Cat6a.

**Advantages:**

- Relatively inexpensive.
- Easy to install.
- Widely available.
- Suitable for many local area networks.

**Disadvantages:**

- Limited transmission distance compared with fibre-optic cable.
- Can experience electromagnetic interference.
- Performance depends on cable category and installation quality.

#### B. Coaxial Cable

Coaxial cable consists of a central conductor surrounded by insulation, metallic shielding, and an outer protective covering.

It is used in cable television systems, broadband Internet access, and some communication installations.

**Advantages:**

- Good resistance to external interference.
- Suitable for carrying signals over moderate distances.
- Can support broadband transmission.

**Disadvantages:**

- Less flexible than some twisted-pair cables.
- Can be more expensive or difficult to install in some environments.
- Shared cable systems may experience performance variation during periods of heavy usage.

#### C. Fibre-Optic Cable

Fibre-optic cable transmits information using pulses of light through thin strands of glass or plastic.

It is widely used in telecommunications infrastructure, Internet backbones, and high-speed network connections.

**Advantages:**

- Supports very high transmission speeds.
- Suitable for long-distance communication.
- Resistant to electromagnetic interference.
- Can support large amounts of data.

**Disadvantages:**

- Installation may be expensive.
- Requires specialised equipment and expertise.
- Some fibre types and installations require careful handling.

### 4.2 Unguided Transmission Media

Unguided media transmit signals through the air or space using electromagnetic waves rather than physical cables.

#### A. Radio Waves

Radio waves are electromagnetic signals used for wireless communication.

Applications include:

- Radio broadcasting.
- Wi-Fi.
- Bluetooth.
- Mobile communication.

#### B. Microwaves

Microwave communication uses high-frequency electromagnetic waves.

It is commonly used in:

- Point-to-point wireless communication.
- Cellular network infrastructure.
- Satellite communication.
- Wireless backhaul connections.

Some microwave systems require a clear line of sight between transmitting and receiving antennas.

#### C. Satellite Communication

Satellite communication uses satellites to relay signals between distant locations.

Applications include:

- Satellite television.
- Satellite Internet.
- Navigation systems.
- Communication in remote areas.

#### D. Infrared Communication

Infrared communication uses infrared light to transmit information over relatively short distances.

Examples include:

- Television remote controls.
- Some short-range device communication systems.
- Infrared sensors.

### 4.3 Comparison of Transmission Media

| Medium | Transmission Method | Common Applications |
|---|---|---|
| Twisted-pair cable | Electrical signals | Ethernet and telephone networks |
| Coaxial cable | Electrical signals | Cable television and broadband |
| Fibre-optic cable | Light pulses | Internet backbone and high-speed networks |
| Radio waves | Electromagnetic waves | Wi-Fi, Bluetooth, and broadcasting |
| Microwaves | High-frequency electromagnetic waves | Cellular backhaul and point-to-point links |
| Satellite | Relayed electromagnetic signals | Satellite Internet and broadcasting |
| Infrared | Infrared light | Remote controls and short-range communication |

---

## 5.0 Communication Modes and Transmission Methods

Communication systems can be classified according to the direction in which information flows.

### 5.1 Simplex Communication

Simplex communication allows information to travel in only one direction.

One device sends information while the other receives it.

**Examples:**

- Traditional radio broadcasting.
- Television broadcasting.
- A keyboard sending input to a computer in a basic one-way communication arrangement.

### 5.2 Half-Duplex Communication

Half-duplex communication allows information to travel in both directions, but not simultaneously.

Devices take turns transmitting information.

**Example:** Walkie-talkies, where one person speaks while the other listens.

### 5.3 Full-Duplex Communication

Full-duplex communication allows information to travel in both directions simultaneously.

**Examples:**

- Telephone conversations.
- Modern video conferencing.
- Full-duplex Ethernet connections.

### 5.4 Comparison

| Communication Mode | Direction | Simultaneous Communication? |
|---|---|---|
| Simplex | One direction | No |
| Half-duplex | Both directions | No |
| Full-duplex | Both directions | Yes |

### 5.5 Serial and Parallel Transmission

Data can also be transmitted using serial or parallel methods.

**Serial transmission** sends bits sequentially over a communication channel. It is widely used in modern communication systems.

**Parallel transmission** sends multiple bits simultaneously over separate communication paths. It is used in certain short-distance internal computer connections.

Serial transmission is generally more suitable for longer communication links because it avoids some timing and interference problems associated with multiple parallel signal paths.

---

## 6.0 Communication Devices

Communication devices are hardware components that enable computers and other electronic devices to connect and exchange information.

### 6.1 Network Interface Card (NIC)

A Network Interface Card is a hardware component that allows a computer or other device to connect to a network.

A NIC may provide a wired Ethernet connection or wireless connectivity.

It has a Media Access Control (MAC) address used to identify its network interface at the data-link level.

### 6.2 Modem

A modem is a device that enables communication over a particular transmission system by performing the signal conversion and modulation functions required by that technology.

The term modem originates from *modulator-demodulator*.

Modems are used in different forms of Internet access, including cable and some cellular broadband systems.

### 6.3 Hub

A hub is a basic networking device that connects multiple devices in a network.

It receives incoming signals and repeats them to its other ports.

A traditional Ethernet hub does not intelligently direct traffic to the intended destination.

### 6.4 Switch

A network switch connects devices within a local area network.

It learns MAC addresses and uses them to forward Ethernet frames through the appropriate ports.

Switches are commonly used in schools, offices, computer laboratories, and enterprise networks.

### 6.5 Router

A router connects different networks and forwards packets between them using network-layer addressing.

For example, a home router connects a local home network to an Internet Service Provider's network.

Routers use routing information to determine where packets should be forwarded.

### 6.6 Wireless Access Point

A wireless access point allows wireless devices to connect to a wired network through Wi-Fi.

It is commonly installed in homes, offices, schools, hotels, and public spaces.

### 6.7 Repeater

A repeater receives a signal and regenerates or retransmits it to extend the communication distance.

Repeaters are useful when a signal becomes too weak over a long transmission path.

### 6.8 Bridge

A bridge connects network segments and forwards frames based on MAC addresses.

It can reduce unnecessary traffic between network segments.

### 6.9 Gateway

A gateway connects systems or networks that may use different communication protocols or architectures.

The term is also commonly used for the device that provides a route from a local network to another network.

### 6.10 Firewall

A firewall monitors and controls network traffic according to defined security rules.

It can help prevent unauthorised access and block unwanted network connections.

Firewalls may be implemented as hardware appliances, software applications, or integrated network services.

### 6.11 Comparison of Common Networking Devices

| Device | Main Function |
|---|---|
| NIC | Provides a network interface for a device. |
| Modem | Performs communication functions required by a modem-based access technology. |
| Hub | Repeats incoming signals to connected ports. |
| Switch | Forwards frames within a network using MAC addresses. |
| Router | Forwards packets between networks using IP addresses. |
| Access point | Connects wireless devices to a network. |
| Repeater | Regenerates or retransmits signals. |
| Bridge | Connects and filters traffic between network segments. |
| Gateway | Connects systems or networks using different protocols or architectures. |
| Firewall | Controls network traffic according to security policies. |

---

## 7.0 Computer Networks

### 7.1 What Is a Computer Network?

A computer network is a collection of interconnected computing devices that communicate and share information and resources through agreed communication protocols.

A network may connect two computers in a small office or millions of devices across different countries.

Examples of network resources include:

- Files and documents.
- Printers.
- Applications.
- Databases.
- Internet connections.
- Storage systems.
- Processing resources.

### 7.2 Importance of Computer Networks

Computer networks provide several benefits.

**Resource sharing:** Users can share printers, files, storage, and other resources.

**Communication:** Networks support email, instant messaging, voice calls, and video conferencing.

**Information access:** Users can retrieve information from remote servers and online databases.

**Collaboration:** Employees and students can work together using shared applications and documents.

**Centralised management:** Organisations can manage user accounts, data, applications, and security policies centrally.

**Cost reduction:** Shared resources can reduce the cost of purchasing and maintaining separate equipment for every user.

### 7.3 Network Architecture

Network architecture describes the overall design and organisation of a computer network, including its devices, communication protocols, services, and methods of interaction.

Two common network architecture approaches are peer-to-peer and client-server.

#### A. Peer-to-Peer Architecture

In a peer-to-peer network, devices can communicate and share resources directly without relying on a dedicated central server for every operation.

Each participating computer may act as both a client and a provider of resources.

**Advantages:**

- Relatively simple to establish.
- Suitable for small networks.
- Lower initial infrastructure cost.
- Does not always require a dedicated server.

**Disadvantages:**

- Difficult to manage as the network grows.
- Security and access control can be inconsistent.
- Resource availability may depend on individual computers.
- Centralised backup and administration are more difficult.

#### B. Client-Server Architecture

In a client-server network, client devices request services or resources from dedicated servers.

The server processes requests and provides the required responses.

**Example:** A student uses a web browser to access a university learning management system. The browser acts as a client, while the web server provides the requested pages and services.

**Advantages:**

- Centralised administration.
- Easier management of users and permissions.
- Centralised backup and security management.
- Suitable for large organisations.
- Resources can be managed more consistently.

**Disadvantages:**

- Servers may be expensive to establish and maintain.
- Requires skilled administration.
- Server failure can disrupt services unless redundancy is provided.
- Heavy demand may require additional server capacity.

### 7.4 Network Topologies

A network topology describes how devices and communication links are arranged in a network.

Common topologies include:

#### A. Bus Topology

All devices connect to a shared communication cable.

**Advantages:**

- Simple and relatively inexpensive for small installations.
- Requires less cable than some other topologies.

**Disadvantages:**

- A failure in the main cable can disrupt the network.
- Performance may decline as traffic increases.
- Fault identification can be difficult.

#### B. Star Topology

All devices connect to a central device, usually a switch.

**Advantages:**

- Easy to install and manage.
- Failure of one endpoint cable normally affects only that device.
- Easy to add new devices.
- Commonly used in modern Ethernet LANs.

**Disadvantages:**

- Failure of the central switch can affect all connected devices.
- Requires more cabling than some other arrangements.

#### C. Ring Topology

Each device connects to two neighbouring devices, forming a circular path.

**Advantages:**

- Can provide orderly access to the communication medium in some implementations.
- Predictable traffic behaviour in certain ring systems.

**Disadvantages:**

- A link or device failure can disrupt a basic ring.
- Expansion and troubleshooting may be difficult.

#### D. Mesh Topology

Devices are connected through multiple communication paths.

A full mesh connects every device directly to every other device. A partial mesh provides multiple paths for selected devices.

**Advantages:**

- High redundancy.
- Alternative paths may be available when a link fails.
- Can improve network resilience.

**Disadvantages:**

- Expensive to implement in a full mesh.
- Complex to configure and maintain.
- Requires more communication links.

#### E. Tree Topology

A tree topology organises devices in a hierarchical structure, often combining multiple star networks.

It is useful in large organisations where networks are divided into departments or sections.

### 7.5 Network Topology Comparison

| Topology | Structure | Main Advantage | Main Limitation |
|---|---|---|---|
| Bus | Shared backbone cable | Simple arrangement | Backbone failure affects the network |
| Star | Devices connect to a central switch | Easy management | Central device is a critical point |
| Ring | Devices form a circular path | Orderly communication in some designs | Link failure may disrupt the ring |
| Mesh | Multiple interconnected paths | High redundancy | Expensive and complex |
| Tree | Hierarchical arrangement | Supports structured expansion | Higher-level device failure can affect branches |

---

## 8.0 Classification of Computer Networks

Computer networks can be classified according to the geographical area they cover.

The three commonly studied categories are LAN, MAN, and WAN.

### 8.1 Local Area Network (LAN)

A Local Area Network connects computers and other devices within a relatively small geographical area.

Examples include:

- A school computer laboratory.
- A university department.
- A home network.
- An office network.
- A hospital building.

LANs are commonly implemented using Ethernet and Wi-Fi technologies.

**Characteristics of LANs:**

- Cover a limited geographical area.
- Usually managed by one organisation or individual.
- Support resource sharing.
- Commonly provide high-speed local communication.
- Can use wired or wireless connections.

### 8.2 Metropolitan Area Network (MAN)

A Metropolitan Area Network connects multiple LANs across a city or metropolitan area.

For example, a university with campuses in different parts of a city may use a MAN to connect its campus networks.

**Characteristics of MANs:**

- Cover a city or metropolitan region.
- Connect multiple LANs.
- May use fibre-optic links or wireless communication.
- Often depend on telecommunications infrastructure.

### 8.3 Wide Area Network (WAN)

A Wide Area Network connects networks across large geographical distances, such as regions, countries, or continents.

Examples include:

- A multinational company's network.
- A bank's network connecting branches across a country.
- International telecommunications networks.
- The Internet.

**Characteristics of WANs:**

- Cover large geographical areas.
- Connect multiple smaller networks.
- Often depend on telecommunications providers.
- May use fibre-optic cables, satellite links, and other long-distance technologies.

### 8.4 LAN, MAN, and WAN Comparison

| Feature | LAN | MAN | WAN |
|---|---|---|---|
| Full meaning | Local Area Network | Metropolitan Area Network | Wide Area Network |
| Coverage | Building or limited site | City or metropolitan area | Country, region, or worldwide |
| Typical example | School computer laboratory | City-wide university network | International company network |
| Ownership | Often private | Private, public, or provider-managed | Often uses multiple service providers |
| Main purpose | Connect nearby devices | Connect networks across a city | Connect distant networks |

---

## 9.0 Network Communication Strategies and Protocols

### 9.1 What Is a Network Protocol?

A network protocol is a set of rules that governs communication between devices.

Protocols define matters such as:

- How data is formatted.
- How devices identify one another.
- How messages are transmitted.
- How devices respond to received messages.
- How errors are detected or handled.
- How communication sessions are established and terminated.

Without common protocols, devices from different manufacturers would have difficulty communicating reliably.

### 9.2 Examples of Network Protocols

| Protocol | Main Function |
|---|---|
| IP | Provides logical addressing and packet forwarding across networks. |
| TCP | Provides reliable, ordered delivery of a byte stream. |
| UDP | Provides connectionless transport with low overhead. |
| HTTP | Supports communication between web clients and web servers. |
| HTTPS | Provides HTTP communication protected using TLS. |
| DNS | Resolves domain names to IP addresses and provides other DNS information. |
| DHCP | Automatically provides network configuration information to devices. |
| SMTP | Transfers email between mail systems and from clients to mail servers. |
| SSH | Provides secure remote access and command execution. |
| FTP | Supports file transfer. |

### 9.3 Packet Switching

Packet switching is a communication method in which data is divided into smaller units called packets before being transmitted across a network.

Each packet contains information that helps networks forward it towards its destination.

The packets may travel through different network paths and are processed at the receiving end.

The Internet primarily uses packet switching.

**Example:**

When a student opens an online article, the webpage's content is transmitted through network packets. The receiving device processes the data and displays the webpage in the browser.

**Advantages:**

- Network resources can be shared among many users.
- Different packets can travel through different routes.
- Networks can adapt to changing traffic conditions.
- It is suitable for communication among many distributed devices.

### 9.4 Circuit Switching

Circuit switching establishes a dedicated communication path between two endpoints for the duration of a communication session.

Traditional telephone networks are a common example of circuit-switched communication.

**Advantages:**

- Dedicated communication resources during the session.
- Predictable performance when the circuit is established.

**Disadvantages:**

- Resources may remain reserved even when no information is being transmitted.
- Establishing and maintaining circuits can be inefficient for bursty computer data.

### 9.5 Packet Switching and Circuit Switching Compared

| Packet Switching | Circuit Switching |
|---|---|
| Data is divided into packets. | A dedicated path is established. |
| Network resources are shared. | Resources are reserved for the connection. |
| Packets may follow different paths. | Communication follows the established circuit. |
| Suitable for Internet data traffic. | Historically common in telephone networks. |

---

# PART TWO: THE OSI MODEL AND TCP/IP MODEL

## 10.0 Introduction to Network Layering

Computer networks involve many different activities, including transmitting electrical or optical signals, identifying devices, routing packets, managing communication sessions, and supporting applications.

Managing all these activities as one large function would make network design and troubleshooting difficult.

To simplify networking, communication functions are organised into layers.

Each layer performs specific tasks and interacts with the layers above and below it.

Layering makes it easier for equipment and software developed by different manufacturers to communicate using standardised interfaces and protocols.

## 11.0 The Open Systems Interconnection (OSI) Model

### 11.1 What Is the OSI Model?

The Open Systems Interconnection (OSI) model is a conceptual framework developed by the International Organization for Standardization (ISO) to describe how data communication occurs between networked systems.

The model divides network communication into seven layers.

Each layer has specific responsibilities and provides services to the layer above it.

The seven layers are:

1. Physical Layer.
2. Data Link Layer.
3. Network Layer.
4. Transport Layer.
5. Session Layer.
6. Presentation Layer.
7. Application Layer.

### 11.2 The Seven Layers of the OSI Model

| Layer Number | Layer Name | Main Responsibility |
|---|---|---|
| 7 | Application | Provides network services to user applications. |
| 6 | Presentation | Handles data representation, translation, compression, and encryption-related functions. |
| 5 | Session | Establishes, manages, and terminates communication sessions. |
| 4 | Transport | Provides end-to-end data transport and, where required, reliability. |
| 3 | Network | Provides logical addressing and routing between networks. |
| 2 | Data Link | Handles local-link delivery, framing, and media access. |
| 1 | Physical | Transmits raw bits as physical signals through a medium. |

### 11.3 Layer 1: Physical Layer

The Physical Layer is the first and lowest layer of the OSI model.

It is responsible for transmitting raw bits across a physical communication medium.

It defines characteristics such as:

- Electrical and optical signal properties.
- Radio transmission characteristics.
- Cable and connector specifications.
- Data transmission rates.
- Physical network interfaces.
- Bit transmission and signal timing.

**Examples of technologies and equipment associated with this layer:**

- Ethernet physical interfaces.
- Fibre-optic cables.
- Copper cables.
- Radio transmission systems.
- Repeaters.
- Hubs.

**Practical example:**

When a computer sends data through an Ethernet cable, the Physical Layer is responsible for transmitting the encoded bit stream as electrical or optical signals.

### 11.4 Layer 2: Data Link Layer

The Data Link Layer is responsible for communication between devices on the same local network link.

It organises bits into frames and provides mechanisms for local delivery.

Its functions include:

- Framing.
- Physical addressing using MAC addresses.
- Media access control.
- Error detection.
- Local-link delivery.

**Examples of technologies and equipment:**

- Ethernet.
- Wi-Fi link-layer mechanisms.
- Network switches.
- Network bridges.
- MAC addresses.

**Practical example:**

When a laptop sends data to a printer on the same local Ethernet network, the Data Link Layer helps identify the destination network interface and deliver the frame across the local network.

### 11.5 Layer 3: Network Layer

The Network Layer is responsible for logical addressing and forwarding packets between different networks.

Its main functions include:

- Logical addressing.
- Routing.
- Packet forwarding.
- Selecting paths between networks.
- Supporting communication across interconnected networks.

**Examples of protocols and equipment:**

- Internet Protocol (IPv4 and IPv6).
- Routers.
- Layer 3 switches.
- Routing protocols such as OSPF and BGP.

**Practical example:**

When a student in Accra accesses a website hosted on a server in another country, the Network Layer helps route packets across multiple interconnected networks to reach the destination.

### 11.6 Layer 4: Transport Layer

The Transport Layer provides communication between processes running on different devices.

It supports end-to-end transport and may provide reliability, ordering, flow control, and error recovery.

Two important transport protocols are TCP and UDP.

**Transmission Control Protocol (TCP):**

TCP provides reliable, connection-oriented communication. It uses sequence numbers, acknowledgements, and retransmission mechanisms to support ordered delivery.

Common applications include web communication, email, and file transfer.

**User Datagram Protocol (UDP):**

UDP provides connectionless communication with lower overhead. It does not guarantee delivery, ordering, or retransmission.

It is useful in applications where low latency is important, such as certain real-time communication and streaming systems.

**Other transport-layer concepts include:**

- Port numbers.
- Segmentation.
- Reassembly.
- Flow control.
- Congestion control.

**Practical example:**

When a user downloads a document over TCP, the receiving system can detect missing data and request retransmission where necessary.

### 11.7 Layer 5: Session Layer

The Session Layer manages communication sessions between applications.

Its responsibilities include:

- Establishing communication sessions.
- Managing ongoing sessions.
- Coordinating exchanges between applications.
- Terminating sessions.
- Supporting synchronisation and recovery points in some systems.

**Practical example:**

A collaborative application may maintain a communication session while two users exchange information.

In modern network implementations, many session-related functions are handled by application protocols and libraries rather than by a distinct OSI session-layer protocol.

### 11.8 Layer 6: Presentation Layer

The Presentation Layer is concerned with how data is represented and interpreted by communicating systems.

Its functions may include:

- Data format conversion.
- Character encoding.
- Data compression.
- Data encryption and decryption.
- Data representation.

**Examples:**

- Character encoding such as UTF-8.
- Image formats such as JPEG and PNG.
- Data serialisation formats such as JSON.
- Compression formats.
- Encryption-related data representation.

**Practical example:**

A system may convert information into a standard data format so that another system using a different operating environment can interpret it correctly.

### 11.9 Layer 7: Application Layer

The Application Layer is the highest layer of the OSI model.

It provides network-related services to user applications.

It supports activities such as:

- Web browsing.
- Email communication.
- File transfer.
- Name resolution.
- Remote access.
- Network management.

**Examples of application-layer protocols:**

- HTTP and HTTPS.
- SMTP.
- DNS.
- FTP.
- SSH.
- DHCP.

**Practical example:**

When a student enters a website address into a browser, application-layer protocols support the exchange of requests and responses between the browser and the web server.

### 11.10 Summary of the OSI Model

| Layer | Name | Key Function | Examples |
|---|---|---|---|
| 7 | Application | Network services for applications | HTTP, DNS, SMTP |
| 6 | Presentation | Data representation and transformation | Encoding, compression, encryption |
| 5 | Session | Session management | Session coordination |
| 4 | Transport | End-to-end transport | TCP, UDP |
| 3 | Network | Logical addressing and routing | IP, routers |
| 2 | Data Link | Frames and local-link delivery | Ethernet, MAC addresses, switches |
| 1 | Physical | Transmission of bits | Cables, radio, fibre |

### 11.11 How Data Moves Through the OSI Layers

When a user sends information over a network, the data moves down the layers of the sending device.

Each layer adds the control information required for its communication function. This process is called **encapsulation**.

At the receiving device, the data moves up the layers. Each layer processes and removes the corresponding control information. This process is called **decapsulation**.

A simplified illustration is:

```text
SENDING DEVICE

Application Layer       Data
          |
Presentation Layer      Data representation
          |
Session Layer           Session information
          |
Transport Layer         Segment
          |
Network Layer           Packet
          |
Data Link Layer         Frame
          |
Physical Layer          Bits and signals
          |
       NETWORK
          |
RECEIVING DEVICE

Physical Layer          Bits and signals
          |
Data Link Layer         Frame
          |
Network Layer           Packet
          |
Transport Layer         Segment
          |
Session Layer           Session information
          |
Presentation Layer     Data representation
          |
Application Layer      Original application data
```

The exact protocol data-unit names depend on the protocol being used. The diagram illustrates the general layering concept.

### 11.12 Protocol Data Units

A Protocol Data Unit (PDU) is the unit of information exchanged or processed at a particular network layer.

Common terms include:

| OSI Layer | Common PDU Name |
|---|---|
| Application, Presentation, Session | Data |
| Transport | Segment (TCP) or Datagram (UDP) |
| Network | Packet |
| Data Link | Frame |
| Physical | Bits |

### 11.13 Importance of the OSI Model

The OSI model is important because it:

1. Provides a standard way of understanding network communication.
2. Helps network engineers design and manage network systems.
3. Supports interoperability between different technologies.
4. Makes network troubleshooting easier.
5. Separates complex communication functions into manageable layers.
6. Helps students understand how protocols and devices work together.

### 11.14 Practical Application: Troubleshooting Using the OSI Model

Consider a situation where a student cannot access the Internet from a laptop.

A network technician can use the OSI model to investigate the problem systematically.

| Layer | Possible Problem | Example of Investigation |
|---|---|---|
| Physical | Damaged cable or weak Wi-Fi signal | Check cable connection or wireless signal. |
| Data Link | Incorrect local network connection | Check network adapter and local link status. |
| Network | Incorrect IP address or gateway | Check IP configuration and test routing. |
| Transport | Port blocked or transport connection failing | Check firewall rules and connection behaviour. |
| Session | Application session cannot be maintained | Investigate session establishment and timeout behaviour. |
| Presentation | Data format or encryption incompatibility | Check encoding, certificates, and supported formats. |
| Application | Browser or application problem | Test another browser or application service. |

The OSI model helps technicians narrow down the source of a problem rather than investigating every part of the network at once.

---

## 12.0 The TCP/IP Model

### 12.1 What Is the TCP/IP Model?

The TCP/IP model describes the network architecture used by the Internet and many modern computer networks.

TCP/IP stands for Transmission Control Protocol/Internet Protocol.

Unlike the seven-layer OSI reference model, the commonly taught five-layer Internet model combines some of the OSI functions into fewer layers.

The five layers are:

1. Application.
2. Transport.
3. Network.
4. Data Link.
5. Physical.

### 12.2 The Five Layers of the TCP/IP Model

| Layer | Main Function | Examples |
|---|---|---|
| Application | Supports network applications and application protocols. | HTTP, HTTPS, DNS, SMTP |
| Transport | Provides process-to-process communication. | TCP, UDP |
| Network | Provides logical addressing and routing. | IPv4, IPv6 |
| Data Link | Supports local network delivery. | Ethernet, Wi-Fi |
| Physical | Transmits bits through physical media. | Copper, fibre, radio |

### 12.3 Relationship Between the OSI and TCP/IP Models

The OSI and TCP/IP models are related, but they are not identical.

The OSI model provides a seven-layer conceptual reference framework. The five-layer TCP/IP model groups some of the functions together.

| OSI Model | Five-Layer TCP/IP Model |
|---|---|
| Application | Application |
| Presentation | Application |
| Session | Application |
| Transport | Transport |
| Network | Network |
| Data Link | Data Link |
| Physical | Physical |

The TCP/IP model is widely used to describe practical Internet communication, while the OSI model is particularly useful for teaching, design, and troubleshooting.

### 12.4 OSI and TCP/IP: Key Differences

| OSI Model | TCP/IP Model |
|---|---|
| Has seven layers. | Commonly taught with five layers. |
| Developed as a general reference model by ISO. | Developed around the Internet protocol architecture. |
| Separates Application, Presentation, and Session layers. | Groups these functions into the Application layer. |
| Separates Data Link and Physical layers. | The five-layer version also separates Data Link and Physical layers. |
| Mainly used as a reference and teaching model. | Used to describe the architecture of the Internet and practical networks. |

**Important:** Some textbooks describe TCP/IP using four layers instead of five. In the four-layer version, the Data Link and Physical layers are combined into a Network Access or Link layer.

---

# PART THREE: THE INTERNET

## 13.0 Introduction to the Internet

### 13.1 What Is the Internet?

The Internet is a worldwide system of interconnected computer networks that communicate using standardised protocols, especially the Internet Protocol (IP).

It connects billions of computing devices, including:

- Desktop computers.
- Laptops.
- Smartphones.
- Servers.
- Tablets.
- Smart televisions.
- Internet of Things (IoT) devices.
- Network infrastructure equipment.

The Internet is often described as a **network of networks** because it connects many independently managed networks across the world.

### 13.2 Brief History of the Internet

The development of the Internet involved several important milestones.

| Period | Development |
|---|---|
| 1960s | Research into packet switching and early computer networking. |
| 1969 | ARPANET connected its first nodes. |
| 1970s | Research into internetworking and communication protocols expanded. |
| 1974 | Vint Cerf and Bob Kahn published influential work on internetworking. |
| 1983 | ARPANET adopted TCP/IP as its standard networking protocol suite. |
| 1980s | The Domain Name System and other Internet technologies developed. |
| 1989–1991 | Tim Berners-Lee proposed and developed the foundations of the World Wide Web. |
| 1990s | The Web and commercial Internet access expanded rapidly. |
| 2000s onward | Broadband, mobile Internet, cloud services, social media, and streaming expanded. |

### 13.3 The Internet as a Network of Networks

The Internet consists of interconnected networks operated by different organisations.

These include:

- Home networks.
- University networks.
- Corporate networks.
- Mobile operator networks.
- Regional Internet Service Providers.
- National and international Internet Service Providers.
- Content provider networks.
- Data centre networks.

Routers and other networking equipment forward data between these networks.

### 13.4 Internet Protocols and Standards

Internet communication depends on protocols that define how devices exchange information.

Important examples include:

- IP for logical addressing and packet forwarding.
- TCP and UDP for transport.
- HTTP and HTTPS for web communication.
- DNS for domain-name resolution.
- SMTP for email transfer.
- Ethernet and Wi-Fi for local network communication.

Internet standards are developed through open technical processes.

Two important organisations are:

- **Internet Engineering Task Force (IETF):** Develops and promotes Internet standards and protocols.
- **Internet Society (ISOC):** Supports the open development and use of the Internet.

IETF technical documents are commonly published as Requests for Comments (RFCs).

---

## 14.0 How the Internet Works

The Internet enables devices to communicate by using addressing, routing, protocols, and interconnected networks.

Consider a student accessing a university website.

1. The student opens a web browser.
2. The student enters the website's domain name.
3. The device uses DNS to obtain the corresponding IP address.
4. The browser establishes communication with the web server.
5. Network packets are transmitted through the user's local network and Internet Service Provider.
6. Routers forward packets towards the destination network.
7. The web server processes the request and sends a response.
8. The browser receives the response and displays the webpage.

### 14.1 Clients and Servers

A **client** is a device or application that requests a service or resource.

A **server** is a system or application that provides a service or resource to clients.

Examples include:

- A web browser requesting a webpage from a web server.
- An email application retrieving messages from a mail server.
- A mobile application requesting information from an application programming interface (API).

### 14.2 Internet Addresses

Devices communicate over IP networks using IP addresses.

Two major versions are:

**IPv4:** Uses 32-bit addresses, commonly written as four decimal numbers separated by periods.

Example:

```text
192.168.1.10
```

**IPv6:** Uses 128-bit addresses, written in hexadecimal groups separated by colons.

Example:

```text
2001:db8:85a3::8a2e:370:7334
```

IPv6 provides a much larger address space than IPv4.

### 14.3 Domain Names

A domain name is a human-readable name used to identify a resource or service on the Internet.

Examples include:

```text
google.com
wikipedia.org
example.edu
```

Domain names are easier for people to remember than numerical IP addresses.

### 14.4 Domain Name System (DNS)

The Domain Name System translates domain names into information needed to locate Internet resources, including IP addresses.

For example, when a user enters a website address into a browser, DNS helps the device discover the IP address associated with the domain.

Without DNS, users would often need to remember numerical IP addresses when accessing websites.

---

## 15.0 Internet Access Providers

### 15.1 What Is an Internet Service Provider?

An Internet Service Provider (ISP) is an organisation that provides individuals and institutions with access to the Internet.

ISPs operate or use telecommunications infrastructure to connect customers to wider networks.

They may provide:

- Broadband Internet access.
- Fibre-optic connectivity.
- Mobile Internet.
- Fixed wireless broadband.
- Business connectivity.
- Domain and hosting services.
- Internet-related security and support services.

### 15.2 Examples of Internet Service Providers

Examples of Internet access providers and telecommunications operators in Ghana include:

- MTN Ghana.
- Telecel Ghana.
- AT Ghana.
- Other licensed fixed, wireless, and enterprise connectivity providers.

The availability of specific services depends on location, infrastructure, licensing, and provider coverage.

### 15.3 Choosing an Internet Service Provider

When selecting an ISP, users should consider:

1. **Coverage:** Whether the provider offers service in the required location.
2. **Speed:** The advertised and actual download and upload speeds.
3. **Reliability:** How consistently the connection operates.
4. **Latency:** The time taken for data to travel between endpoints.
5. **Cost:** Installation fees, subscriptions, and data charges.
6. **Data limits:** Whether the plan has a usage cap or fair-use policy.
7. **Customer support:** Availability and quality of technical assistance.
8. **Security:** Available network security features.

---

## 16.0 Types of Internet Connections

Different technologies are used to connect devices and networks to the Internet.

### 16.1 Dial-Up Connection

Dial-up Internet uses a telephone line and a modem to establish a connection to an ISP.

It was common during the early development of consumer Internet access.

**Limitations:**

- Very low transmission speeds compared with modern broadband.
- Telephone line may be occupied during connection.
- Poor suitability for modern multimedia applications.

### 16.2 Digital Subscriber Line (DSL)

DSL provides Internet access through existing telephone copper lines.

It allows voice and data services to use different frequency ranges on the same line.

DSL performance depends on factors such as the distance between the subscriber and the provider's equipment and the quality of the telephone line.

### 16.3 Cable Broadband

Cable broadband provides Internet access through cable television infrastructure.

It commonly uses a hybrid fibre-coaxial network.

Multiple users may share parts of the cable access network.

### 16.4 Fibre-Optic Internet

Fibre-optic Internet uses optical fibre to transmit data using light.

It can provide high speeds, low latency, and reliable long-distance communication.

Fibre is widely used in modern broadband and telecommunications infrastructure.

### 16.5 Mobile Broadband

Mobile broadband provides Internet access through cellular networks.

Common generations include:

- 3G.
- 4G LTE.
- 5G.

Users can access mobile broadband through smartphones, mobile routers, USB modems, and other compatible devices.

### 16.6 Wi-Fi

Wi-Fi is a wireless networking technology based on the IEEE 802.11 family of standards.

It allows devices to connect to a local network without requiring an individual physical cable connection.

A Wi-Fi network usually connects devices to a router or wireless access point, which may provide access to the Internet.

### 16.7 Satellite Internet

Satellite Internet provides connectivity through communication satellites.

It can be useful in rural and remote locations where terrestrial infrastructure is limited.

Performance depends on the satellite technology, network design, weather conditions, and service provider.

### 16.8 Fixed Wireless Broadband

Fixed wireless broadband uses radio communication between a provider's network and a fixed receiver at the customer's premises.

It can provide Internet access where fibre or cable infrastructure is unavailable.

### 16.9 Comparison of Internet Connection Types

| Connection Type | Transmission Medium | Main Characteristics |
|---|---|---|
| Dial-up | Telephone line | Legacy, low-speed connection |
| DSL | Copper telephone line | Broadband over telephone infrastructure |
| Cable | Coaxial and fibre infrastructure | Broadband with shared access segments |
| Fibre | Optical fibre | High capacity and long-distance transmission |
| Mobile broadband | Cellular radio | Internet access through mobile networks |
| Wi-Fi | Radio waves | Local wireless connectivity |
| Satellite | Satellite radio link | Useful for remote locations |
| Fixed wireless | Radio link | Broadband without a direct cable connection to the premises |

---

## 17.0 Common Applications of the Internet

The Internet supports many personal, educational, professional, and commercial activities.

### 17.1 Communication

Internet communication includes:

- Email.
- Instant messaging.
- Voice calls.
- Video conferencing.
- Social networking.

Examples include Gmail, WhatsApp, Microsoft Teams, and Zoom.

### 17.2 Education and E-Learning

The Internet provides access to educational resources and online learning platforms.

Examples include:

- Online lectures.
- Digital libraries.
- Learning management systems.
- Online examinations.
- Massive Open Online Courses (MOOCs).

### 17.3 E-Commerce

Electronic commerce involves buying and selling goods and services through digital networks.

Examples include:

- Online shopping.
- Electronic payments.
- Online marketplaces.
- Digital ticket sales.

### 17.4 Online Banking and Financial Services

The Internet enables users to:

- Check account balances.
- Transfer money.
- Pay bills.
- Review financial transactions.
- Access investment services.

Users should take appropriate security precautions when accessing financial services online.

### 17.5 Entertainment

Internet entertainment services include:

- Video streaming.
- Music streaming.
- Online gaming.
- Digital publications.
- Podcasts.

### 17.6 Research and Information Retrieval

Researchers and students use the Internet to access:

- Academic journals.
- Online books.
- Research databases.
- Government publications.
- Statistical resources.
- Technical documentation.

### 17.7 Social Networking

Social networking platforms enable users to communicate, share information, form communities, and collaborate.

Examples include Facebook, LinkedIn, Instagram, and other online social platforms.

### 17.8 Cloud Computing

Cloud computing provides access to computing resources through network-based services.

Examples include:

- Cloud storage.
- Online document editing.
- Virtual servers.
- Hosted databases.
- Software-as-a-Service applications.

---

## 18.0 Common Internet Services

Internet services are facilities that allow users and applications to perform different activities over the Internet.

### 18.1 World Wide Web (WWW)

The World Wide Web is an information system that allows users to access interconnected documents and resources through the Internet.

It commonly uses web browsers and protocols such as HTTP and HTTPS.

### 18.2 Electronic Mail (Email)

Email is an Internet service used to exchange electronic messages and attachments.

Common email services include Gmail, Outlook, and institutional email systems.

Important email protocols include:

- SMTP for sending and transferring email.
- IMAP for accessing and synchronising email stored on a server.
- POP3 for retrieving email from a mail server.

### 18.3 File Transfer

File transfer services allow users to upload, download, and exchange files over networks.

Examples include:

- FTP.
- SFTP.
- Cloud storage platforms.
- File-sharing applications.

### 18.4 Remote Access

Remote access allows a user to access and manage a computer or network from another location.

Examples include:

- SSH.
- Remote Desktop.
- Secure remote administration tools.

### 18.5 Instant Messaging

Instant messaging allows users to exchange messages in near real time.

Examples include WhatsApp, Telegram, and other messaging applications.

### 18.6 Voice over Internet Protocol (VoIP)

VoIP enables voice communication through Internet Protocol networks.

Examples include Internet-based telephone calls and voice conferencing.

### 18.7 Video Conferencing

Video conferencing enables people in different locations to communicate using live audio and video.

Examples include Zoom, Google Meet, and Microsoft Teams.

### 18.8 Streaming Services

Streaming allows users to access audio or video content while it is being delivered over a network.

Examples include online radio, video streaming, and music streaming.

### 18.9 Online Collaboration

Collaboration services allow users to work together using shared documents, project management tools, and communication platforms.

---

## 19.0 Programs and Utilities Used to Locate and Access Internet Resources

Internet users rely on software applications and utilities to locate information, access websites, communicate, and troubleshoot network connections.

### 19.1 Web Browsers

A web browser is an application used to access and display information available on the World Wide Web.

Examples include:

- Google Chrome.
- Mozilla Firefox.
- Microsoft Edge.
- Apple Safari.
- Opera.

A browser retrieves web resources from servers and presents them to users.

### 19.2 Search Engines

A search engine is an online service that helps users locate information by searching an indexed collection of web content.

Examples include:

- Google Search.
- Microsoft Bing.
- DuckDuckGo.
- Yahoo Search.

Search engines generally perform three major activities:

1. **Crawling:** Discovering webpages and other online resources.
2. **Indexing:** Organising information discovered during crawling.
3. **Ranking and retrieval:** Selecting and ordering results in response to a user's search query.

### 19.3 Email Applications

Email applications allow users to send, receive, organise, and store electronic messages.

Examples include:

- Microsoft Outlook.
- Mozilla Thunderbird.
- Apple Mail.
- Web-based Gmail.

### 19.4 FTP Clients

FTP clients are applications used to transfer files between computers and servers using the File Transfer Protocol.

Examples include FileZilla and command-line FTP clients.

For secure file transfer, users should prefer secure alternatives such as SFTP or FTPS where supported.

### 19.5 Search and Network Utilities

Several utilities help users investigate network connectivity and locate network resources.

| Utility | Purpose |
|---|---|
| `ping` | Tests whether a destination can be reached using ICMP echo requests and measures response time when replies are received. |
| `traceroute` or `tracert` | Helps identify the sequence of network hops towards a destination. |
| `ipconfig` | Displays and manages IP configuration on Windows. |
| `ifconfig` | Displays or configures network interfaces on some Unix-like systems; `ip` is preferred on many modern Linux systems. |
| `nslookup` | Queries DNS information. |
| `dig` | Performs detailed DNS queries. |
| `whois` | Retrieves registration information from applicable domain registration databases. |
| `netstat` | Displays network connections and related statistics on supported systems. |
| `curl` | Transfers data to or from servers using supported protocols. |
| `wget` | Retrieves files and web resources from supported network locations. |

### 19.6 Example: Using Ping

The `ping` command can be used to test connectivity to a destination.

Example:

```bash
ping google.com
```

The command sends ICMP echo requests and reports responses if the destination and network permit them.

A failed response does not always mean the destination is unavailable. Firewalls and network policies may block ICMP traffic.

### 19.7 Example: Using Traceroute

On Linux and macOS:

```bash
traceroute google.com
```

On Windows:

```cmd
tracert google.com
```

The command helps show the network hops between the source device and the destination.

### 19.8 Example: Using NSLookup

```bash
nslookup google.com
```

This command queries DNS to obtain information about the domain.

### 19.9 Example: Using IP Configuration

On Windows:

```cmd
ipconfig
```

For more detailed information:

```cmd
ipconfig /all
```

On many Linux systems:

```bash
ip address
```

These commands help users examine network interface configuration.

---

## 20.0 Discussion Groups and Online Communities

### 20.1 What Are Discussion Groups?

Discussion groups are online platforms or communities where individuals exchange information, ask questions, discuss topics, and share knowledge.

They bring together people with common interests, academic backgrounds, professional goals, or technical challenges.

### 20.2 Types of Discussion Groups

#### A. Mailing Lists

A mailing list allows members to receive and exchange messages through email.

A message sent to the mailing list may be distributed to all subscribed members.

#### B. Internet Forums

Forums are online platforms where users create topics and post responses.

Discussions are often organised into categories.

Examples include technical support forums and academic discussion communities.

#### C. Newsgroups

Newsgroups are discussion forums associated with the Usenet system.

They organise discussions into topic-based groups.

#### D. Social Media Groups

Social media platforms allow users to create groups based on shared interests.

Examples include professional groups, student communities, and technology discussion groups.

#### E. Online Question-and-Answer Communities

These platforms allow users to ask questions and receive answers from other members.

Examples include Stack Overflow for programming questions and other specialist communities.

### 20.3 Benefits of Discussion Groups

Discussion groups can:

- Support collaborative learning.
- Provide technical assistance.
- Encourage professional networking.
- Facilitate the exchange of ideas.
- Help users solve problems.
- Connect individuals with shared interests.

### 20.4 Responsible Participation in Online Discussion Groups

Users should:

- Respect other participants.
- Avoid sharing private information.
- Verify information before relying on it.
- Avoid harassment and abusive language.
- Respect copyright.
- Follow community rules.
- Distinguish personal opinions from verified facts.

---

## 21.0 The World Wide Web

### 21.1 What Is the World Wide Web?

The World Wide Web (WWW), commonly called the Web, is an information system that provides access to interconnected documents and resources over the Internet.

It was developed by Tim Berners-Lee at CERN.

The Web allows users to access resources through hyperlinks, web browsers, and web protocols.

### 21.2 The Internet and the World Wide Web: Differences

The Internet and the World Wide Web are related, but they are not the same thing.

| Internet | World Wide Web |
|---|---|
| A global network of interconnected networks. | An information system that operates over the Internet. |
| Provides the underlying communication infrastructure. | Provides access to interconnected web resources. |
| Supports email, file transfer, streaming, and many other services. | Primarily provides access to webpages and web applications. |
| Uses a wide range of protocols. | Commonly uses HTTP and HTTPS. |

**Example:** Email can operate through Internet protocols without requiring the World Wide Web. However, a user can access webmail through a web browser.

### 21.3 Webpages

A webpage is an individual document or resource available on the Web.

Webpages commonly contain:

- Text.
- Images.
- Audio.
- Video.
- Hyperlinks.
- Forms.
- Interactive components.

Webpages are often developed using technologies such as HTML, CSS, and JavaScript.

### 21.4 Websites

A website is a collection of related webpages and resources made available under a common domain or web presence.

Examples include:

- University websites.
- Government websites.
- E-commerce websites.
- News websites.
- Personal blogs.

### 21.5 Web Servers

A web server is a computer system or software application that stores, processes, and delivers web resources to clients.

When a user requests a webpage, the web server processes the request and returns an appropriate response.

### 21.6 Hyperlinks

A hyperlink is a reference that allows users to navigate from one web resource to another.

Hyperlinks may connect:

- One webpage to another.
- A webpage to a document.
- A webpage to an image.
- A webpage to a specific section of a document.
- A website to an external resource.

### 21.7 Uniform Resource Locator (URL)

A URL is an address used to identify and locate a resource on the Web.

Example:

```text
https://www.example.com/about
```

The major components include:

| Component | Example | Description |
|---|---|---|
| Scheme | `https` | Specifies the access protocol. |
| Hostname | `www.example.com` | Identifies the host or domain. |
| Path | `/about` | Identifies the requested resource path. |

A URL may also contain a port number, query parameters, and a fragment identifier.

---

## 22.0 Web Browsers and Web Technologies

### 22.1 Functions of Web Browsers

Web browsers perform several important functions:

1. Retrieve webpages from web servers.
2. Interpret HTML documents.
3. Apply CSS styling.
4. Execute JavaScript.
5. Display images, audio, and video.
6. Manage browser history and bookmarks.
7. Support secure communication through HTTPS.
8. Manage cookies and other website storage.
9. Provide tools for inspecting webpages and troubleshooting web applications.

### 22.2 Common Web Technologies

**HTML (HyperText Markup Language):** Defines the structure and content of webpages.

**CSS (Cascading Style Sheets):** Controls the presentation and visual appearance of webpages.

**JavaScript:** Adds interactive and dynamic behaviour to webpages.

**HTTP (HyperText Transfer Protocol):** Defines communication between web clients and servers.

**HTTPS:** Uses HTTP over Transport Layer Security (TLS) to protect communication.

### 22.3 HTTP and HTTPS

HTTP is an application-layer protocol used to transfer web resources between clients and servers.

HTTPS is HTTP communication protected using TLS.

HTTPS helps provide:

- Confidentiality through encryption.
- Integrity protection against undetected modification.
- Authentication of the server through digital certificates.

Users should pay attention to browser security warnings and avoid entering sensitive information on untrusted websites.

---

## 23.0 Search Tools and Web Utilities

### 23.1 Search Tools

Search tools help users locate specific information on the Web.

Examples include:

- Google Search.
- Bing.
- DuckDuckGo.
- Google Scholar.
- Semantic Scholar.

### 23.2 Effective Search Techniques

Users can improve search results by applying appropriate search strategies.

**Use specific keywords:** Instead of searching for `computer`, search for `computer network security fundamentals`.

**Use quotation marks:** Searching for `"data communication"` can help locate pages containing that exact phrase.

**Exclude unwanted terms:** A minus sign can exclude a term from many search engines.

Example:

```text
network security -wireless
```

**Search within a website:** The `site:` operator can restrict results to a particular website or domain.

Example:

```text
site:edu computer networking
```

**Search for file types:** The `filetype:` operator can help locate particular document formats.

Example:

```text
OSI model filetype:pdf
```

### 23.3 Academic Search Tools

Academic search tools are useful for finding research publications, books, and scholarly resources.

Examples include:

- Google Scholar.
- Semantic Scholar.
- PubMed.
- IEEE Xplore.
- ACM Digital Library.

Students should evaluate the credibility, relevance, publication date, and quality of sources before using them in academic work.

### 23.4 Web Utilities

Other web utilities help users perform specific Internet-related tasks.

Examples include:

- Online translation services.
- Online maps.
- Cloud storage.
- Web-based document editors.
- Online calculators.
- Domain lookup services.
- Website performance testing tools.
- Online file conversion services.

---

## 24.0 Internet Security and Responsible Internet Use

### 24.1 Common Internet Security Threats

Internet users may encounter several security threats.

**Malware:** Malicious software designed to damage systems, steal information, or disrupt operations.

**Phishing:** Fraudulent communication intended to trick users into revealing sensitive information.

**Identity theft:** Unauthorised use of another person's personal information.

**Password attacks:** Attempts to obtain or guess passwords.

**Ransomware:** Malware that prevents access to files or systems, often by encrypting data and demanding payment.

**Denial-of-Service attacks:** Attacks that overwhelm a system or service and make it unavailable to legitimate users.

### 24.2 Internet Security Practices

Users should:

1. Use strong and unique passwords.
2. Enable multi-factor authentication where available.
3. Keep operating systems and applications updated.
4. Avoid suspicious links and attachments.
5. Use secure websites for sensitive transactions.
6. Avoid sharing confidential information unnecessarily.
7. Back up important files.
8. Use trusted security software.
9. Secure home and institutional Wi-Fi networks.
10. Verify the authenticity of online information and services.

### 24.3 Privacy and Responsible Internet Use

Responsible Internet use involves protecting personal information and respecting the rights of other users.

Students should:

- Respect intellectual property and copyright.
- Avoid cyberbullying.
- Avoid spreading misinformation.
- Respect other people's privacy.
- Use academic sources responsibly.
- Follow acceptable-use policies.
- Think carefully before publishing personal information.

---


## 29.0 eferences

1. Kurose, J. F., and Ross, K. W. *Computer Networking: A Top-Down Approach*. Pearson.
2. Tanenbaum, A. S., and Wetherall, D. J. *Computer Networks*. Pearson.
3. Forouzan, B. A. *Data Communications and Networking*. McGraw-Hill.
4. Stallings, W. *Data and Computer Communications*. Pearson.
5. Internet Engineering Task Force (IETF). [https://www.ietf.org/](https://www.ietf.org/)
6. Internet Society. [https://www.internetsociety.org/](https://www.internetsociety.org/)

