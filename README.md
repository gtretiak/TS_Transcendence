*This project has been created as part of the 42 curriculum by: gtretiak (GitHub: gtretiak), clumertz (GitHub: CLMartello), adpinhei- (GitHub: AdnilsonPinheiro), leoaguia (GitHub: larocquel), and mafonso (GitHub: Mario2211-debug)*

# TS_Transcendence
A full-stack, multi-user web application built from scratch with a modular architecture, containerized with Docker, and designed with real-time capabilities, and secure authentication.

## Temporary section #1 (later goes to Description): Project ideas (options) to build:

### 1) We can build real world infrastructure representing a real business from the suggested by the subject options:

#### a) Tour booking platform:
- Road, moto and quad tours.
- Providers list tours with slots and itineraries.
- Customers book dates, time, rate and give reviews, comments and recommendations. Calendar and notifications are needed.
  
#### b) Marketplace:
- Cars, motocycles, quadrocycles, parts, tires - buy and sell options.
- Listings, search functionality, messaging, user ratings, payment integration.

### 2) We can build CUSTOM real world infrastructure representing a real business:
   
#### a) Rental platform:
- Car, moto, truck and campervan rental.
- Providers list vehicles with slots. Customers book dates.
  
#### b) Logistics and quote platform:
- Transfer, Moving services
- A customer posts a request with time and date slots.
- Providers quote, then a driver is assigned and the status is tracked live.

#### c) Project/Case management as a service:
- Property management / Legal and immigration cases / IT services
- Organizations, clients, tasks, documents, statuses

### 3) We can also simply follow one of the options suggested by the subject:
#### a) games:
pong, chess, cards, battle, quiz
#### b) social:
social network, team workspace, forum platform, event management, studying platform
#### c) creative:
streaming platform, video sharing platform, art gallery, blog, recipe sharing platform
#### d) productivity:
task management, code collaboration, booking system, marketplace, fitness tracker
#### e) specialized:
trading, language learning, pet adoption, travel planning, crowdfunding

## Temporary section #2 (later goes to Team Information): Coordinating roles

#### PO:
- owns the vision, maintains the backlog, and decides what's in or out of scope. A person to be appointed:
- option b) the person who owns frontend (M3, leoaguia) is usually closest to the user experience.
- option b) the person who stands behind business perspective and might feed in the domain knowledge (M1, gtretiak, if we choose to build real business project OR he can write the product vision and the user stories, and leoaguia finish the work)
- option c) ?
  
#### Tech Lead:
- owns architecture, stack choices, and code review standards. A person to be appointed:
- option a) the person who owns the schema and the backend architecture (M1, gtretiak).
- option b) the person who is the most knowledgeable about technical matters (we will be able to determine this during our meeting).
- option c) ?  

#### PM:
- runs meetings, tracks deadlines, and unblocks people. A person to be appointed:
- option a) the person who does DevOps (M5, adpinhei) tends to be process-minded.
- option b) the person who gathered all of us (M4, clumertz).
- option c) ?

#### Developers:
- the rest

## Temporary section #3 (later goes to Team Information): Foundations and division between team members:
### What, who's responsibility, what's included:
#### 1) Backend (M1):
- API, business logic, backend input validation
#### 2) Database	(M1):
- Schema, relations, migrations, seed data
#### 3) Frontend (M3):
- UI, responsive layout, CSS framework, frontend form validation, no console errors, works in Chrome
#### 4) Authentication	(M4 does, M1 integrates):
- Email and password signup/login, hashed and salted passwords, sessions or JWT
#### 5) Secrets and transport (M4 does, M5 sets up the proxy and certs):
- .env ignored by Git, .env.example, HTTPS for all external connections
#### 6) Containerization (M5):
- Docker Compose, single-command start, repo structure, CI
#### 7) Multi-user correctness (M2 does, M1 supports):
- Concurrent users, no race conditions (transactions, locking), live updates reaching all clients
#### 8) Legal pages (M3):
- Privacy Policy and Terms of Service, linked from the footer, with real content
#### 9) Team and docs (M5 assembles, M3 keeps the backlog, M1 writes the architecture and DB sections):
- GitHub board, PR rules, README assembly (everyone writes their own section
#### 10)	QA and demo (M2):
- Test scenarios, seed users and data, evaluation demo script

## Temporary section #4 (later goes to Description and Team Information): Modules as per the suggested options:

### Option A: Tour booking platform

#### Web
- Major: Frameworks for frontend and backend (2): M3 frontend, M1 backend
- Major: User Interaction with other users - chat, profile and friends systems (2): M3 frontend, M1 backend
- Major: Public API - GET, POST, PUT, DELETE (2): M3 frontend, M1 backend
- Minor: ORM (1): M1
- Major: Real-time features with WebSockets (2): M2
- Minor: Notification system (1): M2
- Minor: Custom design system, 10+ components (1): M3
- Minor: Advanced search with filters, sorting and pagination (1): M2
- Minor: Progressive Web App (1): M3
- Minor: File upload for tour photos (1): M5

#### Accessibility and Internationalization
- Minor: Multiple languages, 3+ (1): M3

#### User Management
- Major: Organization system (2): M1 (tour operators are organizations)
- Minor: 2FA (1): M4

#### Artificial Intelligence
- Major: Recommendation system using machine learning (2): M4
- Minor: Sentiment analysis for user-generated content (1): M4

#### Cybersecurity
- Major: WAF/ModSecurity + HashiCorp Vault (2): M4

#### Devops
- Major: Prometheus + Grafana (2): M5
- Minor: Health check, status page, backups (1): M5

##### Features to add:
- tours with slots and itineraries (M1 backend, M3 UI)
- calendar (M3)
- booking flow (M1)
- reviews and comments (M1)
- payment in test mode (M1, optional)

##### Total points to be delivered by each team member:
- M1: 6
- M2: 4
- M3: 6
- M4: 6
- M5: 4
  
### Option B: Marketplace

#### Web
- Major: Frameworks for frontend and backend (2): M3 frontend, M1 backend
- Major: User Interaction with other users - chat, profile and friends systems (2): M3 frontend, M1 backend
- Major: Public API - GET, POST, PUT, DELETE (2): M3 frontend, M1 backend
- Minor: ORM (1): M1
- Major: Real-time features with WebSockets (2): M2
- Minor: Notification system (1): M2
- Minor: Custom design system, 10+ components (1): M3
- Minor: Advanced search functionality with filters, sorting, and pagination (1): M1
- Minor: File upload for listing photos (1): M5
- Minor: Progressive Web App (1): M3

#### Accessibility and Internationalization
- Minor: Multiple languages, 3+ (1): M3

#### User Management
- Major: Advanced permissions system (2): M1
- Minor: 2FA (1): M4

#### Artificial Intelligence
- Major: Recommendation system using machine learning (2): M4
- Minor: Content moderation AI for listings and messages (1): M4

#### Cybersecurity
- Major: WAF/ModSecurity + HashiCorp Vault (2): M4

#### Devops
- Major: Prometheus + Grafana (2): M5
- Minor: Health check, status page, backups (1): M5

##### Features to add:
- listings (M1)
- messaging (M2)
- user ratings (M1)
- payment integration in sandbox mode (M1, heavy)
- listing and search UI (M3)

##### Total points to be delivered by each team member:
- M1: 7
- M2: 3
- M3: 6
- M4: 6
- M5: 4
  
### Option C: Rental platform

#### Web
- Major: Frameworks for frontend and backend (2): M3 frontend, M1 backend
- Major: User Interaction with other users - chat, profile and friends systems (2): M3 frontend, M1 backend
- Major: Public API - GET, POST, PUT, DELETE (2): M3 frontend, M1 backend
- Minor: ORM (1): M1
- Major: Real-time features with WebSockets (2): M2
- Minor: Notification system (1): M2
- Minor: Custom design system, 10+ components (1): M3
- Minor: Advanced search, e.g. by date, type and price (1): M2
- Minor: File upload and management for vehicle photos and documents (1): M5
- Minor: Progressive Web App (1): M3

#### Accessibility and Internationalization
- Minor: Multiple languages, 3+ (1): M3

#### User Management
- Major: Organization system for rental companies and fleets (2): M1
- Minor: 2FA (1): M4

#### Cybersecurity
- Major: WAF/ModSecurity + HashiCorp Vault (2): M4

#### Devops
- Major: Prometheus + Grafana (2): M5
- Minor: Health check, status page, backups (1): M5

#### Data and Analytics
- Major: Advanced analytics dashboard with data visualization (2): M5
- Minor: Data export and import functionality (1): M1
 
##### Features to add:
- vehicle listings with availability (M1)
- date-range booking with conflict checks (M1, M2)
- booking calendar (M3)
- vehicle photos, reviews (M1)

##### Total points to be delivered by each team member:
- M1: 7
- M2: 4
- M3: 6
- M4: 3
- M5: 6
  
### Option D: Logistics and quote platform

#### Web
- Major: Frameworks for frontend and backend (2): M3 frontend, M1 backend
- Minor: ORM (1): M1
- Major: Real-time features with WebSockets (2): M2
- Minor: Notification system (1): M2
- Minor: Custom design system, 10+ components (1): M3
- Minor: Advanced search with filtering requests (1): M2
- Minor: Progressive Web App, so drivers update status from a phone (1): M3
- Minor: File upload and management for proof-of-delivery photos (1): M5

#### Accessibility and Internationalization
- Minor: Multiple languages, 3+ (1): M3

#### User Management
- Major: Advanced permissions system for roles: customer, provider, driver, admin (2): M1
- Minor: 2FA (1): M4

#### Cybersecurity
- Major: WAF/ModSecurity + HashiCorp Vault (2): M4

#### Devops
- Major: Prometheus + Grafana (2): M5
- Minor: Health check, status page, backups (1): M5

#### Data and Analytics
- Major: Advanced analytics dashboard with data visualization (2): M5
- Minor: Data export and import functionality (1): M1

##### Features to add:
- request with date and time slots (M1)
- provider quotes (M1)
- driver assignment (M1, M2)
- live status tracking (M2, M3)
- tracking UI (M3)

##### Total points to be delivered by each team member:
- M1: 5
- M2: 4
- M3: 4
- M4: 3
- M5: 6
  
### Option E: Project/case management

#### Web
- Major: Frameworks for frontend and backend (2): M3 frontend, M1 backend
- Minor: ORM (1): M1
- Major: Real-time features with WebSockets (2): M2
- Minor: Notification system (1): M2
- Minor: Custom design system, 10+ components (1): M3
- Minor: File upload and management for documents (1): M5

#### Accessibility and Internationalization
- Minor: Multiple languages, 3+ (1): M3

#### User Management
- Major: Organization system (2): M1
- Major: Advanced permissions system for confidential cases (2): M4
- Minor: 2FA (1): M4

#### Artificial Intelligence
- Major: RAG (Retrieval-Augmented Generation) system over a knowledge base (2): M2

#### Cybersecurity
- Major: WAF/ModSecurity + HashiCorp Vault (2): M4

#### Devops
- Major: Prometheus + Grafana (2): M5
- Minor: Health check, status page, backups (1): M5

#### Data and Analytics
- Minor: GDPR compliance features for legal and immigration (1):  M2
 
##### Features to add:
- clients and cases (M1)
- tasks and statuses (M1)
- document handling (M5)
- role-based views (M3, M4)

##### Total points to be delivered by each team member:
- M1: 4
- M2: 6
- M3: 3
- M4: 5
- M5: 4

## Description
The section to be done later:
- presents the project, its goal and a brief overview.

### Feature list
The section to be done later:
- Complete list of implemented features.
- Which team member(s) worked on each feature.
- Brief description of each feature’s functionality.

### Usage examples
The section to be done later

### Technical Stack
The section to be done later:
- Frontend technologies and frameworks used.
- Backend technologies and frameworks used.
- Database system and why it was chosen.
- Any other significant technologies or libraries.
- Justification for major technical choices.

### Database Schema
The section to be done later:
- Visual representation or description of the database structure.
- Tables/collections and their relationships.
- Key fields and data types.

### Modules
The section to be done later:
- List of all chosen modules (Major and Minor).
- Point calculation (Major = 2pts, Minor = 1pt).
- Justification for each module choice, especially for custom "Modules of choice".
- How each module was implemented.
- Which team member(s) worked on each module.

## Instructions
The section to be done later:
- contains information about compilation, installation, and/or execution.
- It should mention all the needed prerequisites (software, tools, versions, configuration like .env setup, etc.), and step-by-step instructions to run the project

## Resources
The section to be done during development:
lists references (documentation, articles, tutorials, etc.)

### AI usage
The section to be done during development:
- specifies for which tasks and which parts of the project AI was used


## Team information

### Team members:
##### George (gtretiak) - preliminary assigned as M1
- Assigned role: 
- Responsibilities (briefly):
##### Mário (GitHub: ...) - preliminary assigned as M2
- Assigned role: 
- Responsibilities (briefly):
##### Leonardo (larocquel) - preliminary assigned as M3
- Assigned role: 
- Responsibilities (briefly):
##### Carolina (GitHub: ...) - preliminary assigned as M4
- Assigned role: 
- Responsibilities (briefly):
##### Adnilson (GitHub: ...) - preliminary assigned as M5
- Assigned role: 
- Responsibilities (briefly):

### Project Management
The section to be done later:
- How the team organized the work (task distribution, meetings, etc.).
- Tools used for project management (GitHub Issues, Trello, etc.).
- Communication channels used (Discord, Slack, etc.).

### Individual Contributions
The section to be done later:
- Detailed breakdown of what each team member contributed.
- Specific features, modules, or components implemented by each person.
- Any challenges faced and how they were overcome

