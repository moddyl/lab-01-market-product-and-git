## Product Choice

Product name: Telegram
Link to the product's website: <https://web.telegram.org/k/>
Short description of the product (1-2 sentences): Telegram is a popular messenger with an emphasis on speed and security. It is also known for features for large groups and channels.

## Main components

![Telegram Component Diagram](./out/telegram/component-diagram/Component%20Diagram.svg)
[Telegram Component Diagram code](./src/telegram/component-diagram.puml)

1) Mobile App(IOS Anroid):The main smartphone application through which most users get access to the messenger, its secret chats and functions.
2) Desktop App: A cross-platform application for Windows, macOS and Linux that synchronizes all chats with a mobile device in real time.
3) Media&File Service:Telegram's specialized cloud storage, which allows you to download and share files up to 2 GB each without compression.
4) Notification/Updates Service:An instant push notification system that also delivers updates to channels and large group chats to millions of subscribers simultaneously.
5) Massage Handling Service:End-to-end encryption for secret chats, which ensures that messages can only be read on the sender's and recipient's devices.

## Data flow

![Telegram Sequence Diagram](./out/telegram/sequence-diagram/Sequence%20Diagram.svg)
[Telegram Sequence Diagram code](./src/telegram/sequence-diagram.puml)
Media Upload (Encrypted Parts):
what's happen: Before sending a message, the media itself (photo, video, file) is uploaded to the Telegram cloud in parts. User Alice selects a photo and clicks "Send". The application does not wait for the entire file to be downloaded to show the sending interface, but begins background downloading of encrypted pieces (chunks) of the file to the server via the saveFilePart call. Each part is checked (checksum), and its metadata (file ID, owner) is saved. This process is repeated until the entire file is uploaded.

Which components interact and which data is transmitted:
Interacting components:
Mobile App (Alice) and MTProto Gateway
MTProto Gateway and  Media Service
Media Service and  Distributed DFS (File Storage)

Data exchange:
Mobile App to MTProto Gateway: An RPC saveFilePart request containing:
file_id_A is the unique identifier of the file for this download session.
bytes is an encrypted chunk of file data.
Part number and checksum.
MTProto Gateway to Media Service: Sends a request to save part of the file.
Media Service to Distributed DFS: Writes the received chunk (bytes) to the distributed file storage using the file_id_A identifier.
Media Service: Saves metadata about the part (owner=Alice, checksum) in the cache or database.
Media Service to MTProto Gateway → Mobile App: Returns an ACK (Part Saved) confirmation that the part has been successfully received and saved.

The result of the group: The file is prepared in the system. Now, when sending a message, only the file_id_A link will be inserted into it, and not the file itself, which makes the sending process instant.

## Deployment

![Telegram Deployment Diagram](./out/telegram/deployment-diagram/Deployment%20Diagram.svg)
[Telegram Deployment Diagram code](./src/telegram/deployment-diagram.puml)

The components of Telegram are deployed across a multi-layered, globally distributed infrastructure. On the client side, the Telegram Mobile App runs directly on users' iOS or Android smartphones, while the Telegram Desktop App is installed on their computers, and the web client executes within the user's browser. The first point of contact for these clients is the Edge or Connection Layer, which consists of globally distributed MTProto Gateway servers that manage encrypted connections and a dedicated Bot API Frontend to handle HTTP/HTTPS requests from third-party bots. Behind this gateway layer, the core business logic operates within a Compute Cluster (likely based on a container orchestration system like Kubernetes), where services such as Auth Service, Message Service, Media Service, and Push Notification Service run in scalable pods. Data and state are managed in a separate tier: an In-Memory Cluster (using Redis) handles real-time session caching, a sharded, custom-built database stores chat and message data, a Distributed File System stores media files, and an Event Bus Cluster (using Kafka) facilitates asynchronous communication between internal services. Finally, the system integrates with the External Ecosystem, relying on third-party push notification services (Apple's APNs and Google's FCM) for delivery alerts, SMS providers (like Twilio) for authentication codes, and it also connects to external servers where third-party bot logic is hosted. This architecture allows Telegram to decouple client connections, business logic, data persistence, and external integrations into independent, scalable tiers.

## Assumptions

I assume the "Media Service" implements lazy propagation and CDN caching. When user Alice sends a photo to Bob, the media is first fully uploaded and saved to the Distributed DFS with a unique file_id. The system does not proactively push the full file to all recipients. Instead, when Bob's client fetches updates, it receives a message containing only the file_id reference and metadata. Bob's client then retrieves the actual file data from the nearest CDN edge cache via the Media Service, optimizing bandwidth and reducing latency for globally distributed users.

Assumption on Event-Driven Fan-out: I assume the Kafka Event Bus is used for asynchronous, reliable fan-out of message delivery events. When a message is persisted (step 13, "Persist Message"), the Message Service publishes a "message_created" event to Kafka. Services like the State Cache (for online users' session updates), the Push Service (for offline notifications), and internal monitoring systems act as subscribers to this event. This decouples the core message persistence logic from the various downstream delivery and synchronization tasks, ensuring scalability and fault tolerance.

# Open questions

1) How does Telegram's Sharded Chat DB specifically handle cross-shard queries and data consistency for group chats with thousands of participants spread across different database shards?
2) What is the exact failure-handling and retry logic within the MTProto Gateway when a client’s connection drops mid-operation, such as during a multi-part file upload (saveFilePart)?
