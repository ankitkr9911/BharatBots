# BharatBots - Voice-Based AI Public Service Assistant
## Design Documentation

### 1. System Architecture Overview

The BharatBots Voice-Based AI Public Service Assistant is designed as a real-time conversational voice agent that enables users to access public services through natural voice interaction over phone calls.

**Core Design Principle:** Make public service information accessible through the most universal interface—voice calling—requiring no smartphone, internet, or literacy.

---

### 2. High-Level Architecture

![High-Level Architecture](img.png)

---

### 3. Component Design

#### 3.1 Voice Call Interface Layer

**Purpose:** Handle incoming phone calls from any device type

**Components:**
- Toll-free number registration
- Call routing mechanism
- Audio streaming setup
- Connection management

**Technology:**
- Telephony gateway integration
- SIP trunking support
- Multi-carrier compatibility

**Design Decisions:**
- Toll-free to eliminate cost barrier
- Support for feature phones (2G networks)
- No authentication required for public information access

#### 3.2 Real-Time Voice Agent Platform

**Purpose:** Provide continuous conversational AI capabilities

**Core Capabilities:**
1. **Continuous Listening**
   - Real-time audio streaming from user
   - Voice activity detection
   - Turn-taking management

2. **Speech Understanding (STT)**
   - Streaming speech-to-text conversion
   - Hindi and English language support
   - Hinglish (code-mixed) recognition
   - Accent and dialect tolerance

3. **Conversational Reasoning**
   - Intent classification from user queries
   - Context maintenance within conversation
   - Multi-turn dialogue management
   - Clarification question generation

4. **Natural Voice Response (TTS)**
   - Text-to-speech in natural voice
   - Language-appropriate responses
   - Tone and pace adjustment

**Platform Choice:** Vapi or LiveKit
- Provides pre-built voice agent infrastructure
- Handles real-time audio streaming
- Manages conversation state
- Reduces development complexity

**Integration Points:**
- Deepgram API for STT (Hindi support, low latency)
- LLM for conversational intelligence
- Agent-controlled voice synthesis for natural speech output


#### 3.3 AI Conversation Brain

**Purpose:** Understand user intent and orchestrate appropriate responses

**Capabilities:**
- Natural language understanding
- Intent classification (healthcare, schemes, emergency, administrative)
- Entity extraction (location, service type, urgency level)
- Context tracking
- Response generation

**Design Pattern:**
```
User Query → Intent Classification → Entity Extraction →
Context Enrichment → Backend Query → Response Generation →
Voice Output
```

**Context Management:**
- Store conversation state in Redis cache
- Track user's location information
- Remember previous questions/answers in same call
- Enable references like "haan wahi" (yes, that one)

**Intent Categories:**
1. Healthcare queries
2. Government scheme information
3. Emergency situations
4. Administrative services
5. Resource location requests

#### 3.4 Backend Services (FastAPI)

**Purpose:** Business logic and data retrieval

**Modules:**

**Service Finder Module:**
- Receives service type and location from AI
- Queries PostgreSQL database
- Filters by proximity
- Returns ranked results

**Location Engine:**
- Processes user-provided location (city, village, landmark)
- Maps to coordinates or regions
- Enables proximity-based search

**Response Formatter:**
- Structures data for voice delivery
- Creates SMS summary format
- Prioritizes information by relevance

**API Endpoints:**
```
POST /find-services
POST /get-scheme-info
POST /emergency-lookup
POST /send-sms-summary
```

**Design Considerations:**
- Asynchronous processing for low latency
- Caching for frequently requested information
- Error handling and fallback responses

#### 3.5 Database Design (PostgreSQL)

**Purpose:** Store public service and scheme information

**Core Tables:**

**facilities**
```sql
- id
- name
- type (hospital, PHC, government office, ration shop)
- address
- city / district
- latitude / longitude (approximate)
- phone_number
- timings
- services_offered
- last_updated
```

**government_schemes**
```sql
- id
- scheme_name
- category (pension, health, education, etc.)
- eligibility_criteria
- benefits
- application_process
- required_documents
- office_location_ids (foreign key)
```

**documents_required**
```sql
- id
- service_type
- document_name
- mandatory (boolean)
```

**Indexing Strategy:**
- Geographic indices for location-based queries
- Full-text search on facility names
- Category indices for service type filtering

**Data Population:**
- Manual data entry for MVP (pilot city)
- Web scraping from government portals
- Crowdsourced updates (future)

#### 3.6 Cache Layer (Redis)

**Purpose:** Fast access to conversation state and frequently accessed data

**Cached Data:**
- Active conversation contexts (key: call_id, TTL: call duration + 5 min)
- User location information
- Frequently requested facilities
- Common query responses

**Cache Structure:**
```
conversation:{call_id} → {
  user_location: "Delhi",
  intent_history: ["healthcare", "hospital"],
  previous_results: [...],
  language: "hindi"
}
```

#### 3.7 SMS Gateway Integration

**Purpose:** Send optional text summary after call

**Components:**
- SMS API integration (provider TBD)
- Message template system
- Delivery confirmation

**SMS Format:**
```
BharatBots Summary:

[Query Type]
Top Results:
1. [Name] - [Distance]
   Ph: [Number]
   Address: [Address]
2. [Name] - [Distance]
   ...

Call back anytime: [Toll-free number]
```

---

### 4. Conversation Flow Design

#### 4.1 Standard Conversation Pattern
```
1. GREETING PHASE
   AI: "Namaste, aapko kya chahiye?"
   
2. INTENT CAPTURE PHASE
   User: States need in natural language
   AI: Classifies intent (healthcare/scheme/emergency/etc.)
   
3. CLARIFICATION PHASE (if needed)
   AI: Asks follow-up questions
   User: Provides additional details
   
4. INFORMATION RETRIEVAL PHASE
   AI: Queries backend services
   Backend: Returns relevant data
   
5. RESPONSE DELIVERY PHASE
   AI: Presents options clearly in voice
   User: May ask for more details
   
6. CONFIRMATION PHASE
   AI: "Aur kuch chahiye?"
   User: Continues or ends call
   
7. CLOSING PHASE
   AI: "SMS bhej raha hun. Dhanyavaad!"
   System: Sends SMS, ends call
```

#### 4.2 Emergency Detection Flow
```
IF user query contains keywords: ["accident", "emergency", "urgent", 
                                   "heart attack", "blood"]
THEN:
   1. Override normal flow
   2. Immediately provide nearest emergency facility
   3. Provide emergency contact numbers
   4. Skip lengthy clarifications
   5. Prioritize speed over comprehensiveness
```

#### 4.3 Multi-Turn Conversation Example
```
User: "Doctor chahiye"
AI: "Kya emergency hai ya normal checkup?"

User: "Checkup"
AI: "Kaunsi problem ke liye?"

User: "Diabetes"
AI: "Theek hai. Aap kahan hain?"

User: "Osmanabad"
AI: "Osmanabad mein aapke paas teen diabetes specialists hain.
     Sabse nazdeek Dr. Sharma Clinic hai, 500 meter door..."
```

---

### 5. Technology Stack Details

#### 5.1 Voice Layer

**Voice Agent Platform:**
- **Primary:** Vapi
- **Alternative:** LiveKit
- **Rationale:** Pre-built infrastructure, faster MVP development

**Speech-to-Text:**
- **Service:** Deepgram
- **Features:** Real-time streaming, Hindi support, low latency
- **Configuration:** Hindi + English models, punctuation enabled

**Text-to-Speech:**
- **Service:** Agent-controlled voice synthesis (integrated with voice agent platform)
- **Voice:** Natural-sounding Hindi/English voices
- **Configuration:** Moderate pace, clear pronunciation

#### 5.2 Backend Layer

**Framework:** FastAPI (Python)
- Asynchronous request handling
- Fast performance
- Built-in API documentation
- WebSocket support for real-time communication

**Database:** PostgreSQL
- Relational structure for service data
- Geographic query support (if using PostGIS extension)
- ACID compliance for data integrity

**Cache:** Redis
- In-memory data store
- Fast conversation state retrieval
- TTL support for automatic cleanup

#### 5.3 Integration Layer

**SMS Gateway:**
- Provider: MSG91 or similar India-focused service
- Delivery tracking
- Template-based messaging

**Cloud Hosting:**
- Platform: AWS / GCP / Azure
- Services: Compute instances, managed databases, load balancing
- Region: India for low latency

---

### 6. Data Flow

#### 6.1 Healthcare Query Flow
```
1. User speaks: "Pet dard hai"
2. STT converts to text
3. AI analyzes: Intent=healthcare, Symptom=stomach pain, Urgency=medium
4. AI asks: "Emergency hai ya normal?"
5. User: "Normal checkup"
6. AI asks: "Aap kahan hain?"
7. User: "Osmanabad"
8. AI calls Backend API: find_services(type=doctor, location=Osmanabad, 
                                       specialty=general)
9. Backend queries PostgreSQL
10. Returns: [Dr. Sharma Clinic, PHC Osmanabad, City Hospital]
11. AI ranks by proximity
12. TTS generates voice response with top 3 options
13. User receives information
14. SMS gateway sends text summary
```

#### 6.2 Scheme Eligibility Flow
```
1. User: "Mujhe pension milti hai kya?"
2. AI: Intent=scheme_inquiry, Type=pension
3. AI: "Aapki umra kya hai?"
4. User: "70 saal"
5. AI queries schemes database with age filter
6. Returns: [Old Age Pension, State Pension]
7. AI explains eligibility verbally
8. AI: "Kya aapke paas BPL card hai?"
9. User responds
10. AI refines eligibility
11. Provides nearest office location from facilities table
12. SMS with office address and required documents
```

---

### 7. User Interface Design

**Note:** This is a voice-only interface with no visual UI for end users.

**Voice UI Principles:**
- Clear, simple language
- Short sentences
- Confirmation before proceeding
- Options presented in numbered format
- Patience with user pauses

**Sample Dialogue Scripts:**

**Opening:**
```
"Namaste! Main BharatBots. Aapko kya chahiye?
Aap mujhe bata sakte hain:
- Doctor ya hospital ke baare mein
- Sarkari yojana ke baare mein
- Kisi bhi sarkari office ke baare mein"
```

**Clarification:**
```
"Mujhe samajh nahi aaya. Kya aap phir se bol sakte hain?"
```

**Option Presentation:**
```
"Aapke paas teen options hain:
Pehla - [Name], [Distance] door
Doosra - [Name], [Distance] door  
Teesra - [Name], [Distance] door
Kaunsa jaanna chahenge?"
```

**Closing:**
```
"Theek hai. Main aapko ek SMS bhej raha hun jisme poori jaankari hai.
Koi aur madad chahiye?
... Dhanyavaad! Kabhi bhi call kar sakte hain."
```

---

### 8. Error Handling & Edge Cases

#### 8.1 Speech Recognition Errors

**Issue:** AI doesn't understand user speech
**Handling:**
- Request repetition: "Mujhe samajh nahi aaya, phir se boliye"
- Offer alternatives: "Kya aapko doctor chahiye ya hospital?"
- After 3 failures: "Main aapko ek number de raha hun SMS mein, aap wahan call kar sakte hain"

#### 8.2 No Results Found

**Issue:** Location has no relevant facilities
**Handling:**
- Expand search radius
- Provide nearest district/city option
- Suggest alternative service types

#### 8.3 Ambiguous Location

**Issue:** User says common village/city name
**Handling:**
- Ask for clarification: "Kaunse district ka Osmanabad?"
- Request landmark: "Koi nazdeeki landmark batayiye"

#### 8.4 Call Quality Issues

**Issue:** Poor network, audio breaking
**Handling:**
- Slower speech pace
- Confirm understanding: "Kya mera awaaz theek se aa raha hai?"
- Offer SMS-based information: "Main aapko SMS bhej deta hun"

#### 8.5 Out-of-Scope Questions

**Issue:** User asks medical advice, legal consultation
**Handling:**
- Clear boundary: "Main sirf jaankari de sakta hun, dawai nahi bata sakta"
- Redirect: "Aapko doctor se milna chahiye"
- Refer to professional: "Nearest clinic ka address bhej raha hun"

---

### 9. Security & Privacy Design

#### 9.1 Data Privacy

- No personal data collection required
- Phone numbers stored temporarily only for SMS delivery
- Call recordings NOT stored (unless explicit opt-in for quality)
- Anonymized usage analytics only

#### 9.2 Service Boundaries

- Explicitly disclaim: "Yeh jaankari seva hai, medical ya legal advice nahi"
- No diagnosis or prescription capability
- No financial transactions
- No authentication/login required

#### 9.3 Fraud Prevention

- Rate limiting on repeated calls from same number
- Monitor for abuse patterns
- No sensitive government data (Aadhaar, bank details) requested

---

### 10. Scalability Design

#### 10.1 Horizontal Scaling

**Stateless Architecture:**
- Any server instance can handle any call
- Conversation state in Redis (shared across instances)
- Load balancer distributes calls

**Scaling Strategy:**
```
Single Instance (Pilot) → 
Multiple Instances (Growth) → 
Auto-scaling Groups (Scale)
```

#### 10.2 Database Scaling

- Read replicas for service queries
- Write master for updates
- Geographic sharding (future): Maharashtra DB, Delhi DB, etc.

#### 10.3 Caching Strategy

- Hot data: Recent 24 hours in Redis
- Warm data: Database with indices
- CDN for static content (future)

---

### 11. Testing Strategy

#### 11.1 Unit Testing

- Backend API endpoints
- Location matching logic
- Intent classification accuracy
- Database queries

#### 11.2 Integration Testing

- Voice agent to backend communication
- Database connectivity
- SMS delivery confirmation
- End-to-end call flow

#### 11.3 User Acceptance Testing

- Test with actual feature phone users
- Test in low-connectivity areas
- Test with elderly users (target demographic)
- Test with Hindi-only speakers
- Collect feedback on naturalness and helpfulness

#### 11.4 Performance Testing

- Concurrent call handling
- Response time under load
- Database query performance
- Cache hit rates

---

### 12. MVP Scope & Limitations

#### 12.1 Included in MVP

✅ Single city/region deployment  
✅ Hindi and English language support  
✅ Healthcare facility search  
✅ Government scheme information  
✅ Emergency contact provision  
✅ SMS summary feature  
✅ 1,000 test call capacity  

#### 12.2 Explicitly NOT in MVP

❌ Nationwide deployment  
❌ Additional regional languages  
❌ Direct appointment booking  
❌ Government API integrations  
❌ Voice authentication  
❌ Ambulance dispatch  
❌ Teleconsultation  
❌ Mobile app version  

---

### 13. Success Metrics

**Technical Metrics:**
- Call completion rate: >80%
- Average response latency: <10 seconds
- Speech recognition accuracy: >85%
- System uptime: >95%

**User Metrics:**
- Query resolution rate: >90%
- User satisfaction: 4+/5 rating
- Repeat usage: >50%
- SMS delivery success: >95%

**Business Metrics:**
- Cost per call: ₹5-8
- Total MVP cost: ₹50,000-₹1,00,000
- Test user reach: 1,000 unique callers

---

### 14. Future Enhancement Pathways

**Phase 2 (Post-MVP):**
- Expand to 3-5 cities
- Add 2 regional languages
- Government office partnerships
- Real-time facility availability

**Phase 3 (Scale):**
- State-wide deployments
- 5+ regional languages

---

### 15. Conclusion

The BharatBots Voice-Based AI Public Service Assistant is designed with a singular focus: **making public service access universal through voice**. 

The architecture prioritizes:
- **Simplicity** - No user complexity, just call and speak
- **Accessibility** - Works on any phone, any network
- **Scalability** - MVP-ready now, scales to millions later
- **Reliability** - Real-time, low-latency, always available

This design ensures that if someone can speak, they can access public services—regardless of their literacy, device, or connectivity.

---
**Team:** BharatBots (Ankit Kumar, Dhruv Rao, Aditya Tripathi)  
**Date:** February 2026