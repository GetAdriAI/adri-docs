# Adri AI Communication Architecture With SAP systems

## Adri's platform

It has four components: Interactive Agents, Autonomous Pipelines, Mining Pipelines, Project Management, and the Context Engine. See the attached image "Adri-Platform-Components.png".
"Interactive Agents" and "Pipelines" have different communication architecture with SAP system
"Project Management" integrates with ITSM tools like ServiceNow and Freshworks
The "Context Engine" contains business process flows but does not contain transaction data or personal information
The BASIS team installs transports on SAP systems and expose an API for our agents.

<embed diagram /Users/shyamswaroop/Downloads/Adri-Platform-Components.png>

## Details on Adri interactive agents

Architecture overview illustrating the architecture and communication flow between the Adri platform and customer's SAP systems are in the attached file "Adri-Interact-Agents-Architecture.png".
Security and Communication Protocols
Adri AI establishes connectivity to customer's SAP sandbox only upon explicit user initiation through the Connect action in the Adri AI interface.
All communication between Adri AI and user is conducted over encrypted channels using HTTPS (TLS) and Secure WebSockets (WSS).
If customer's SAP environment uses certificates issued by its internal Certificate Authority (CA), Adri AI can be configured to trust the customer-provided CA certificate chain to establish secure connections to customer's SAP endpoints.
During TLS connection establishment, the server certificate is validated against the configured trusted CA certificates. This enables authenticated, encrypted communication and protects data in transit against eavesdropping, tampering, and man-in-the-middle (MITM) attacks.
This approach ensures that SAP connectivity is explicitly user-initiated and that data exchanged over these connections is protected using industry-standard transport-layer security protocols.

<embed diagram /Users/shyamswaroop/Downloads/Adri-Interactive-Agents-Architecture.png>

## Details on pipelines
Architecture overview illustrating the architecture and communication flow between the Adri platform and customer's SAP systems are in the attached file "Adri-Pipelines-Architecture.png".
Security and Communication Protocols
Adri communicates over the same secure protocols as the interactive agents
The difference is that Adri pipelines connects with the SAP systems directly using SAP communication/service accounts.

<embed diagram /Users/shyamswaroop/Downloads/Adri-Pipelines-Architecture.png>

## Common details
Data Storage on Adri Servers: An outline what information is stored on Adri servers is below:
SAP S/4HANA Connection Configuration: Connection details required to establish communication with customer's SAP sandbox, such as system endpoint URLs and connection parameters, are stored in Adri AI's application database. Authentication credentials are stored separately in a secure secrets vault rather than in the application database.
User Information: Basic user profile information, limited to the user's name and the customer's corporate email address, is stored for user identification and account management.
Chat and Agent Interaction History: Messages exchanged between users and Adri AI agents are stored to maintain conversation history, provide contextual continuity, and support agent interactions. These records may include SAP-related technical information shared during conversations or returned by the connected SAP system.
Conversation Data Retention
Conversations and interactions between users and Adri AI agents are stored in Adri AI's application database. This includes user messages, agent responses, and the associated conversation history required to maintain context and continuity across interactions.
Regarding the customer's business program code, Adri AI accesses SAP source code through secure connections to the customer's SAP environment as required for agent operations.
Adri AI does not maintain a persistent repository or independent copy of the customer's SAP business program source code. However, source code excerpts may be retained as part of conversation histories or agent execution records.
Logging, Retention, and Deletion Policies
Sensitive Data Protection: Logs do not contain sensitive information, authentication credentials, or the customer's proprietary intellectual property, including SAP business program source code.
Retention Policy: Logs are retained for a maximum of 30 days and are routinely purged as part of Adri AI's log management practices.
Archival Policy: Logs are not archived beyond the defined 30-day retention period.
Deletion Practices: Logs are periodically deleted, ensuring that no log records are retained beyond 30 days.