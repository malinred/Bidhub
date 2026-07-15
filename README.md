# BidHub: A Flask-MongoDB Based Real-Time Auction Platform

BidHub is a robust, full-stack web-based auction site built using Flask and MongoDB. It supports secure, authenticated real-time bidding between buyers and sellers, automated auction management, dynamic time-tracking, and automatic winner determination. 

This repository supports three operational configurations reflecting the application's evolutionary design:
1. **Standard Mode (`app.py`)**: A basic Flask-MongoDB setup with filesystem session storage.
2. **Crash-Safe Single-Instance Mode (`app_with_wal.py`)**: Integrates an application-level write-ahead logging (WAL) system implementing ARIES-style recovery to guarantee auction consistency across system crashes.
3. **Distributed Mode (`app_distributed_mongodb_transactions.py`)**: A cloud-ready configuration using Redis-based shared session storage and native MongoDB ACID transactions.

---

## Table of Contents
- [Objectives](#objectives)
- [System Architecture](#system-architecture)
- [Database Design](#database-design)
- [Session Management & Security](#session-management--security)
- [Crash Recovery Mechanism (WAL)](#crash-recovery-mechanism-wal)
- [Distributed Deployment Considerations](#distributed-deployment-considerations)
- [Setup & Installation](#setup--installation)
- [Running the Application](#running-the-application)

---

## Objectives
- **Secure Bidding**: Facilitate real-time, low-latency bidding between buyers and sellers with role-based dashboard redirection.
- **Automated Finalization**: Track active listings dynamically, process bids, and transition expired auctions automatically to compute the winner (highest bidder) and adjust user records.
- **Server-Side Session Security**: Implement robust server-side session management to mitigate common session attacks.
- **High Reliability & Crash Safety**: Build resilience against arbitrary server failures using custom write-ahead logging (WAL) or database transactions.

---

## System Architecture

BidHub utilizes a role-based **three-tier architecture**:

```
+-----------------------------------------------------------------+
|                        Presentation Layer                       |
|               (HTML5, CSS3 - Server-Rendered Views)             |
|   Buyer Dashboard  |  Seller Dashboard  |  Admin Panel  | Modals |
+-------------------------------+---------------------------------+
                                | HTTP Requests / Forms
                                v
+-----------------------------------------------------------------+
|                      Application Logic Layer                    |
|                (Flask, Flask-Session, WAL Manager)              |
|   Auth Logic  | Bidding Logic  | WAL Recovery  | Expiry Worker  |
+-------------------------------+---------------------------------+
                                | PyMongo Driver / TCP
                                v
+-----------------------------------------------------------------+
|                           Data Layer                            |
|                       (MongoDB Database)                        |
|              Users Collection  |  Products Collection           |
+-----------------------------------------------------------------+
```

1. **Presentation Layer**: A responsive browser interface consisting of server-side-rendered HTML templates. The dashboard transitions seamlessly based on the user's role (Buyers, Sellers, and Administrators).
2. **Application Logic Layer**: A lightweight Flask backend executing registration verification, bidding logic, session state tracking, and recovery workers.
3. **Data Layer**: A schema-flexible NoSQL document database (MongoDB) storing user records, product listings, bid histories, and base64-encoded image payloads.

---

## Database Design

BidHub persists data in MongoDB across two core collections:

### 1. Users Collection (`Users`)
Stores user profiles, activity metrics, and transactional states:
- `id` (integer, auto-incremented)
- `name` (string)
- `email` (string, indexed uniquely to prevent duplicate registrations)
- `password` (string)
- `phone` (string)
- `address` (string)
- `joined_on` (datetime)
- `listings` (integer, count of listed items)
- `num_of_bids` (integer)
- `total_spent` (number)
- `owned_products` (array of embedded product documents won by the user)

*Indexes*: 
- Unique index on `email` to accelerate authentication.
- Compound index on `(email, password)` to optimize login queries.

### 2. Products Collection (`Products`)
Stores listing metadata, active auction windows, and historical bids:
- `product_id` (integer, unique)
- `title` (string)
- `description` (string)
- `category` (string)
- `condition` (string)
- `starting_price` (number)
- `price` (number, current highest bid)
- `seller_id` (integer)
- `user_id` (integer, current highest bidder)
- `start_time` (datetime)
- `end_time` (datetime)
- `status` (string: e.g., active, expired)
- `image` (BSON binary, up to 16MB)
- `history` (array of embedded bid records: `[ { user_id, name, amount, timestamp } ]`)

*Data Relationships*: BidHub uses a hybrid architecture. It stores manual reference IDs (such as `seller_id` and `user_id` in products) while embedding logs like `history` directly inside the product document, avoiding expensive database joins. Images are stored inside the database document as BSON Binary data and base64-encoded during rendering.

---

## Session Management & Security

Secure user sessions are established using **Flask-Session** configured with server-side storage.

### Security Configurations
- **Server-Side File/Redis Storage**: Sensitive session keys (like `user_id`) remain strictly on the server and are never transmitted to the client, preventing cookie-limit constraints and token theft.
- **Cryptographic Signing**: By setting `SESSION_USE_SIGNER = True`, all session cookies are signed using the application's `SECRET_KEY`. Any client-side cookie modification invalidates the signature verification, causing the server to reject the session.
- **HttpOnly Attribute**: Cookies containing session identifiers are sent with the `HttpOnly` flag enabled, blocking access from malicious client-side JavaScript and mitigating Cross-Site Scripting (XSS) risks.
- **Non-Persistent Sessions**: `SESSION_PERMANENT` is set to `False` by default, meaning sessions expire automatically when the user closes their browser.

### Session Attack Mitigations
1. **Session Fixation**: Upon successful database authentication, the application writes `session['user_id'] = user['id']`. Flask-Session automatically invalidates the old session ID, regenerates a cryptographically secure new session ID, and issues a fresh signed cookie to the browser.
2. **Session Hijacking**: Protected routes enforce strict authorization checks using `session.get('user_id')`. For production environments, it is recommended to set `SESSION_COOKIE_SECURE = True` to mandate HTTPS transmission.

---

## Crash Recovery Mechanism (WAL)

To ensure that server failures, power outages, or application crashes do not leave auctions in corrupted or half-modified states, `app_with_wal.py` implements a custom **Write-Ahead Logging (WAL)** manager.

```
                  WAL Transaction Lifecycle
                  
   [User Action] ---> 1. Begin Transaction
                            |
                            v
                      2. Write BEGIN & EXECUTING logs to Disk
                            |
                            v
                      3. Apply state changes to MongoDB
                            |
                            v
                      4. Write COMMIT to Disk
                            |
                            v
                      [Operation Complete]
```

### Operation Types
The recovery manager tracks state changes using `OperationType` enumerations:
- `BID`: Placing competitive bids.
- `CREATE_PRODUCT`: Adding a new listing.
- `END_AUCTION`: Automatically settling expired listings.

### Transaction Lifecycle
1. **Begin**: The server creates a unique transaction ID (`TXN_<counter>_<timestamp>`) and writes a `BEGIN` log record indicating the operation type.
2. **Executing**: Prior to database updates, the `WALManager` calculates pre- and post-images of the documents (e.g., current price, bid history arrays, bidder counters) and commits them to the append-only log file on stable disk storage using `os.fsync()`.
3. **Commit/Abort**: Once MongoDB writes succeed, a `COMMIT` record is appended. If an exception occurs, an `ABORT` record is written instead, triggering rollback.

### ARIES-style Startup Recovery
During startup, before serving web traffic, the application automatically runs `wal_manager.recover(db)`:
1. **Analysis Phase**: Scans WAL files to classify transactions into **committed**, **aborted**, or **in-flight** (incomplete).
2. **Redo Phase**: authorized committed transactions are checked against the database to guarantee that their modifications are fully written.
3. **Undo Phase**: The recovery module traverses incomplete and aborted transactions in reverse-chronological order, restoring database documents to their original state (pre-images) to ensure transactional atomicity.

---

## Distributed Deployment Considerations

For high-throughput, multi-instance setups (`app_distributed_mongodb_transactions.py`), file-based sessions and local logging introduce state fragmentation:

1. **Shared Session Backend**: Filesystem session storage is replaced with centralized **Redis** storage (`SESSION_TYPE = "redis"`). A load-balancer can route requests to any application instance, which accesses the shared session state in Redis using the signed cookie identifier.
2. **Distributed Transactions**: Local WAL logs are replaced with **MongoDB native ACID transactions** (requiring a replica set deployment). Under concurrent bid races (e.g., Bob and Alice bidding simultaneously on separate Flask nodes), MongoDB coordinates locks and rolls back conflicting operations, guaranteeing consistency across nodes.

---

## Setup & Installation

### Prerequisites
- **Python**: version 3.8 or higher.
- **MongoDB**: standard instance running locally on port `27017` (requires Replica Set `rs0` setup for the distributed transactions file).
- **Redis** (optional): running locally on port `6379` (only for the distributed transactions mode).

### Installation Steps
1. Clone the repository and navigate into it:
   ```bash
   cd Bidhub
   ```

2. Install python dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Ensure MongoDB is running:
   ```bash
   sudo systemctl start mongod
   ```

---

## Running the Application

Choose from the three operational modes depending on your environment:

### 1. Run Standard Mode
A basic, standard Flask implementation:
```bash
python app.py
```
The application will start on `http://127.0.0.1:5000/`.

### 2. Run Crash-Safe Single-Instance Mode
Enables the custom Write-Ahead Logging recovery layer:
```bash
python app_with_wal.py
```
On start, it scans `wal_logs/` to replay or roll back any interrupted transactions before opening the server port.

### 3. Run Distributed Mode
Enables Redis session sharing and MongoDB replica set transactions:
```bash
# Ensure Redis is running:
redis-server

# Run the app with an instance identifier:
INSTANCE_ID=instance-1 python app_distributed_mongodb_transactions.py
```

