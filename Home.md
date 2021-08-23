# Cybersecurity Project

## Introduction 

The main of this application is to develop a secure online messaging app. Secure messaging can involve a lot of elements, so we have chosen the most important factors to be a secure messaging app.

### Basic Idea of communication
 
![Base Idea](https://github.com/MarshaGomez/Security-Message-Cybersecurity/blob/main/Documentation/img/Base_Idea.png)


#### Main actors:
* Clients: He/She can use the secure chat application.
* Server: Communicates the public key of the client A (_Alice_), the receiving client B (_Bob_) trust that the server has given it the Alice's public key, accept connection, reply and forward messages.

#### Functional Requirements
* Clients:
     * Can see all other connected clients and send a chat request.
     * Can see if he/she has a pending request and accept or reject it.
     * Can chat with the other clients. (Just one chat per time)

* Server:
     * Accept a connection by a client
     * Submit the clients’ requests
     * Guarantee safety
     * Send both clients the public key.

#### No-functional Requirements
* Communications must be confidential, authenticated and protected against replay
* Communications must use sessions key
* The negotiation of session key must provide Perfect Forward Secrecy
* All session messages must be encrypted with authenticated encryption mode
* Client must authenticate with a public key and the corresponding private key must be protected with a password
* Server must authenticate with a public key certificated by a certification authority
* Manage malformed messages

### Server assumptions
* The server is **“honest-but-curious”**:
     * It will not communicate false public keys on purpose. (When the server communicates the public key of the user “Alice”, the receiving client trusts that the server has given it the Alice’s public key).
     * It would try to understand the content of the communications between clients.

### Client assumptions

* Users are already registered on the server through public keys. Users authenticate themselves through said public key.
* After the log-in, a user can see other available users logged to the server.
* An user can send a **“request to talk”** message to another user.
* The user who receives the **“request to talk”** can either accept or refuse.
* If the request is accepted, the users proceed to chat through the server using an end-to-end encrypted and authenticated communication.
* When the client application starts, Server and Client authenticate:
     * _Server_ authenticate with a public key certified by a certification authority.
     * _Client_ authenticate with a public key (pre-installed on server). The corresponding private key is protected with a password on each client.
* After authentication, a symmetric session key is negotiated.
     * The negotiation provide Perfect Forward Secrecy.
     * All session messages be encrypted and authenticated.
     * Every message in the session be protected against replay attacks.
* After a **«request to talk»** is accepted, the server sends to both clients the public key of the other client.
* Before starting the chat, a symmetric session key be negotiated.
     * The negotiation must provide Perfect Forward Secrecy.
     * All session messages must be encrypted and authenticated, and they must be protected against a replay attack.
* When a chat starts, the clients cannot start another chat (1 chat active at a time).
* When a client wants to stop chatting, it shall log off from the server.

## General Guideline

* Use C or C++ language, and OpenSSL library for crypto algorithms.
* Key establishment protocol establish one (or more) symmetric session key(s) with public-key crypto.
* Then, session protocol use session key(s) to communicate.
* Communication must be confidential, authenticated, and protected against replay.
     * No coding vulnerabilities (Secure coding principles)
* Manage malformed messages



-------------------- Complete -----------------------
## Project specifications 

## Design choices

## Format of all the exchanged messages


CA: Certification Authority



