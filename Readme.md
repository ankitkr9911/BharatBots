# BharatBots - Voice-Based AI Public Service Assistant
## Requirements Documentation

### 1. Project Overview

**Project Name:** BharatBots - Voice-Based AI Public Service Assistant

**Team:**
- Ankit Kumar (Team Leader)
- Dhruv Rao
- Aditya Narayan Tripathi

**Problem Statement:** AI for Communities, Access & Public Impact

**Vision:** Enable voice-first access to public services for India’s large population of feature phone users who lack smartphones, internet connectivity, or digital literacy.

---

### 2. Functional Requirements

#### 2.1 Voice Interaction System

**FR-01: Real-Time Voice Call Handling**
- System shall accept incoming calls from any phone type (feature phones, smartphones, landlines)
- System shall provide toll-free calling capability
- System shall support concurrent call handling

**FR-02: Natural Language Understanding**
- System shall understand natural Hindi and English phrases
- System shall support Hinglish (Hindi-English code-mixing)
- System shall recognize queries like:
  - "Doctor chahiye"
  - "Pension mil sakti hai kya?"
  - "Ration card kaise banaye?"

**FR-03: Conversational Dialogue Management**
- System shall ask clarifying questions when user input is unclear
- System shall maintain conversation context within a call
- System shall support multi-turn conversations
- System shall enable natural back-and-forth dialogue

**FR-04: Voice Response Generation**
- System shall respond in natural-sounding voice
- System shall provide step-by-step guidance
- System shall communicate in user's preferred language (Hindi/English)

#### 2.2 Service Discovery Features

**FR-05: Location-Aware Service Finder**
- System shall collect location information from user during conversation
- System shall accept location inputs like city, village, or landmarks
- System shall find relevant nearby services based on user location
- System shall prioritize services by proximity

**FR-06: Healthcare Services**
- System shall provide information on nearest hospitals
- System shall provide information on government health centers (PHC)
- System shall distinguish between emergency and routine healthcare needs
- System shall provide facility addresses, timings, and contact numbers

**FR-07: Government Services**
- System shall provide information on pension schemes and eligibility
- System shall provide information on ration card application process
- System shall provide information on government office locations
- System shall provide required document lists for various services

**FR-08: Emergency Services**
- System shall detect emergency situations from user queries
- System shall prioritize emergency facility information
- System shall provide immediate contact numbers for emergencies

#### 2.3 Information Delivery

**FR-09: Voice Information Delivery**
- System shall provide service addresses verbally during call
- System shall provide office timings
- System shall provide required documents list
- System shall explain step-by-step processes

**FR-10: SMS Summary**
- System shall send SMS summary after call completion (optional)
- SMS shall include addresses and phone numbers
- SMS shall be formatted for easy reference and sharing

#### 2.4 Database Requirements

**FR-11: Services Database**
- System shall maintain database of hospitals and clinics
- System shall maintain database of government offices
- System shall maintain database of ration shops
- System shall store facility addresses, timings, and contact information

**FR-12: Government Schemes Database**
- System shall store information on government welfare schemes
- System shall store eligibility criteria
- System shall store application procedures
- System shall store required documentation lists

---

### 3. Non-Functional Requirements

#### 3.1 Performance Requirements

**NFR-01: Response Time**
- System shall respond to user queries with low conversational latency 
- Voice recognition shall process speech in real-time with streaming
- System shall maintain low latency during conversation

**NFR-02: Availability**
- System shall be available 24/7
- System shall handle concurrent calls without degradation
- System shall provide reliable service uptime

**NFR-03: Scalability**
- System shall support scaling for increasing call volumes
- Architecture shall support horizontal scaling
- System shall handle prototype load of 1,000 test calls

#### 3.2 Usability Requirements

**NFR-04: Accessibility**
- System shall require zero digital literacy from users
- System shall work without internet on user's device
- System shall require no app installation

**NFR-05: Language Support**
- System shall support Hindi language
- System shall support English language
- System shall handle code-mixed Hinglish conversations

#### 3.3 Reliability Requirements

**NFR-06: Conversation Quality**
- System shall maintain conversation context throughout call
- System shall handle interruptions gracefully
- System shall support natural turn-taking

**NFR-07: Data Accuracy**
- System shall provide accurate service location information
- System shall provide up-to-date facility timings
- System shall provide correct contact numbers

---

### 4. System Constraints

**C-01: Technology Stack Constraints**
- System must use Vapi or LiveKit for voice agent platform
- Backend must be built with FastAPI (Python)
- Database must be PostgreSQL
- Cache layer must use Redis

**C-02: Budget Constraints**
- MVP implementation cost: ₹50,000 - ₹1,00,000
- Per-call cost target: ₹5-8
- Infrastructure cost: ₹20,000/month

**C-03: MVP Scope Constraints**
- Initial deployment: Single city/region
- Test user base: 1,000 users
- Service categories: Healthcare, government schemes, emergency services
- Language support: Hindi and English only

---

### 5. Target Users

**Primary User Groups:**
- Rural community members
- Elderly citizens (60+ years)
- Low-literacy populations
- Feature phone users (300M+ in India)
- Migrant workers in unfamiliar locations

**User Characteristics:**
- May not own smartphones
- May have limited or no internet access
- May have limited reading/writing ability
- Comfortable with voice calling
- Need guidance on accessing public services

---

### 6. Use Cases

#### UC-01: Healthcare Access
**Actor:** Elderly citizen with health concern  
**Precondition:** User has access to any phone  
**Flow:**
1. User calls the service number
2. AI greets and asks how to help
3. User states: "Pet dard hai" (stomach pain)
4. AI asks: "Emergency hai ya normal checkup?"
5. User responds with preference
6. AI provides nearest relevant healthcare facilities
7. AI provides addresses, timings, contact numbers
8. SMS summary sent with details

#### UC-02: Government Scheme Information
**Actor:** Senior citizen seeking pension information  
**Precondition:** User has access to any phone  
**Flow:**
1. User calls the service
2. User asks: "Mujhe pension milti hai ya nahi?"
3. AI asks clarifying questions about age, income
4. AI explains eligible pension schemes
5. AI provides nearest office location for application
6. AI explains required documents
7. SMS sent with office address and document list

#### UC-03: Emergency Situation
**Actor:** Person at accident site  
**Precondition:** User has access to phone  
**Flow:**
1. User calls and states: "Accident ho gaya, hospital kahan hai?"
2. AI detects emergency from keywords
3. AI immediately provides nearest emergency facility
4. AI provides emergency contact numbers
5. SMS sent with hospital address and emergency numbers

#### UC-04: Administrative Service Query
**Actor:** Rural farmer  
**Precondition:** User has access to phone  
**Flow:**
1. User calls and asks: "Ration card kaise banaye?"
2. AI explains step-by-step application process
3. AI provides nearest ration office location
4. AI lists required documents
5. AI explains office timings
6. SMS sent with complete information

---

### 7. Success Criteria

**MVP Success Metrics:**
- Successfully handle 1,000 test calls
- Achieve >80% call completion rate (no mid-call drops)
- Achieve >85% query understanding accuracy
- Maintain <3 second average response latency
- Receive positive feedback from 75%+ test users
- Successfully provide service information in 90%+ cases

**Impact Metrics:**
- Serve users who cannot access smartphone-based solutions
- Reduce time to find service information from hours to minutes
- Enable access for users with zero digital literacy
- Provide 24/7 service availability

---

### 8. Out of Scope (for MVP)

The following are explicitly OUT OF SCOPE for the initial prototype:
- Nationwide deployment
- Multiple regional languages beyond Hindi/English
- Direct appointment booking systems
- Integration with government databases via APIs
- Voice biometrics or authentication
- Automated ambulance dispatch
- Teleconsultation capabilities
- Advanced AI features (sentiment analysis, predictive recommendations)
- Mobile app development
- Blockchain or IoT integration

---

### 9. Assumptions

- Users have access to basic calling capability
- Users can speak Hindi or English
- Mobile network coverage exists in service areas
- Government service data is available through public sources
- SMS delivery is reliable for summary messages
- Initial database can be populated through manual data collection and web sources

---

### 10. Dependencies

- Vapi/LiveKit platform availability and pricing
- Deepgram API for speech-to-text
- SMS gateway service availability
- Cloud hosting infrastructure
- Public data sources for facility information

- Government scheme information availability online
