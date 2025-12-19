# Software Requirements Specification

## 1. Introduction

### 1.1 Purpose
This document specifies the functional and non-functional requirements for **The Hive**, a community platform where neighbors help neighbors by creating **Offers** and **Needs**, coordinating via **post-specific chat**, confirming via a **handshake workflow**, and exchanging value through an internal time credit system called **Honey**.

### 1.2 Scope
The Hive enables users to:
- Sign up / log in ✅
- Create and browse Offers and Needs ✅
- Open a **dedicated chat** tied to one Offer/Need post ✅
- Send messages to show interest ✅
- Initiate a **Handshake** (request + accept) for that post ✅
- Complete a **Handshake** ❌
- Track and settle **Honey** (time credits) transactions with **provisioned balance** ❌
- Leave ratings and reviews after completion ❌
- Use a map view to discover posts ✅
- View a static FAQ page ❌
- Use an admin panel for basic moderation and management ✅

---

### 1.3 Definitions and Terms
- **Offer**: A post representing a service a user provides, with a defined duration (hours). 
- **Need**: A post representing a service a user requests, with a defined duration (hours).
- **Post Owner**: The creator of an Offer or Need.
- **Chat (Post Chat)**: A conversation tied to exactly one Offer or Need and between two users.
- **Handshake**: A mutual agreement for a specific post (request → accept).
- **Honey**: Time credits (hours). Users start with 3 Honey at signup.
- **Usable Honey**: Spendable balance (Total Honey − provisioned Honey).
- **Provisioned Honey**: Temporarily reserved Honey during an active handshake.
- **Transaction**: A finalized Honey transfer after both parties confirm completion.

---

## 2. User Roles
1. **Authenticated User**
   - Can create Offers and Needs
   - Can chat, handshake, confirm completion, and rate
   - Has Honey balances
2. **Admin**
   - Manages users, posts, and platform activity
3. **UnAuthenticated User**
   - Can see the landing page
   - Needs to login to view or use any functionality.

---


## 3. System Features and Functional Requirements

### 3.1 Authentication and User Session

**FR-1** Users shall be able to register with required credentials.  ✅   
**FR-2** Users shall be able to log in and log out.  ✅  
**FR-3** The system shall provide an authenticated user endpoint (`GET /api/auth/user/`). ✅  
**FR-4** Expired sessions shall be handled gracefully on the frontend. ✅  

---

### 3.2 Profiles

**FR-5** Each user shall have a profile containing: ✅ 
- Username 
- Optional bio and avatar
- Rank Badge
- Honey balances (total and usable)

**FR-6** Users shall be able to view other users’ profiles. ✅ 

---

### 3.3 Offer and Need Posts

**FR-7** Users shall be able to create an Offer with title, description, duration (hours), tags, and location. ✅  
**FR-8** Users shall be able to create a Need with the with title, description, duration (hours), tags, and location. ✅  
**FR-9** Users shall be able to browse and filter posts. ✅  
**FR-10** Each post shall have a detail page displaying descriptions, owner info, duration, and a message button. ✅  

---

### 3.4 Post-Specific Chat

**FR-11** Each chat shall be associated with exactly one Offer or Need. ✅  
**FR-12** Clicking the message button shall open a chat with the post owner. ✅  
**FR-13** Sending a message shall indicate interest in the post. ✅  
**FR-14** Only one chat thread may exist per post and user pair. ✅  
 
---

### 3.5 Handshake Workflow

**FR-15** Users shall be able to send a handshake request from the post chat. ✅  
**FR-16** The recipient shall be able to accept the request. ✅  
**FR-17** Only one active handshake may exist per chat. ✅  
**FR-18** Accepted handshakes shall transition to an “Accepted” state. ✅  
**FR-19** Both users shall be able to confirm completion. ❌  
**FR-20** Completion shall require confirmation from both parties. ❌  

**Handshake States**
- None
- Requested
- Declined
- Accepted
- Completed

---

### 3.6 Honey (Hours) System

**FR-21** New users shall start with **3 Honey**. ✅ 
**FR-22** The system shall track: ✅ 
- Total Honey
- Usable Honey

**FR-23** Honey shall be provisioned upon handshake acceptance.  ✅  
**FR-24** Transactions shall finalize only after both confirmations. ❌  

#### Honey Transfer Logic
Let **D = post duration (hours)**.

**Offer**
- Accepter spends D Honey
- Offer owner gains D Honey

**Need**
- Need owner spends D Honey
- Responder gains D Honey

**FR-25** The spender must have sufficient usable Honey. ✅  
**FR-26** Insufficient Honey shall block handshake acceptance. ✅  

#### Provisioning Rules
**FR-27** Provisioned Honey shall be reserved from usable balance. ✅  
**FR-28** Declined or canceled handshakes shall release provisioned Honey. ✅  
**FR-29** Completion shall finalize the transfer and clear provisions. ❌  
**FR-30** All transfers shall be recorded in an immutable ledger. ❌  

---

### 3.7 Ratings and Reviews

**FR-31** Users shall be able to rate each other after completion. ❌  
**FR-32** Ratings shall not be allowed before completion. ❌  
**FR-33** Profiles shall display aggregated ratings. ❌  
**FR-34** Multiple ratings per handshake shall be prevented. ❌  

---

### 3.8 Map View

**FR-35** Posts shall be displayed on a map based on location.  ✅  
**FR-36** Map pins shall link to post detail pages.  ✅  
**FR-37** Users shall be able to filter map results. ✅  

---

### 3.9 FAQ Page

**FR-38** The system shall include a static FAQ page explaining: ❌  
- Platform purpose
- Offers and Needs
- Chat and Handshake flow
- Honey system

---

### 3.10 Admin Panel

**FR-39** Admins shall be able to view users, posts, and transactions.  ✅  
**FR-40** Admins shall be able to deactivate users or posts. ✅  

---

## 5. Non-Functional Requirements

### Security
**NFR-1** Authenticated endpoints shall require authorization.  ✅  
**NFR-2** Users may access only their own chats and handshakes.  ✅  
**NFR-3** Honey transactions shall be atomic. ✅  

### Reliability
**NFR-4** Provisioning and completion shall be idempotent.  ✅  
**NFR-5** Race conditions shall be prevented in handshake flow. ✅  

### Maintainability
**NFR-6** Unit tests shall cover handshake and Honey logic.  ✅  
**NFR-7** CI pipelines shall validate builds before deployment. ✅  

### Usability
**NFR-8** Chat UI shall always display post context. ✅  
**NFR-9** Honey balances shall be clearly visible. ✅  

---

## 6. Business Rules Summary

1. One chat per Offer or Need.
2. Sending a message indicates interest.
3. Handshakes are post-specific.
4. Users start with 3 Honey.
5. Offer: accepter pays, owner earns.
6. Need: owner pays, responder earns.
7. Honey is provisioned after handshake acceptance.
8. Transactions finalize only after both users confirm completion.
9. Ratings are allowed only after completion.
