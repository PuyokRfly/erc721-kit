# 🤖 Complete AI Prompts Collection

**50+ Prompt siap pakai untuk semua fase PUYOK + AI Collaboration Methods**

---

## 🎯 How to Use This Collection

### AI Role Assignments
- **ChatGPT**: Idea capture, implementation, debugging, explanations
- **Gemini**: Strategic planning, architecture, user experience, optimization  
- **DeepSeek**: Technical analysis, security, performance, gap analysis

### Prompt Structure
```
[CONTEXT] + [SPECIFIC REQUEST] + [DESIRED FORMAT] + [SUCCESS CRITERIA]
```

---

## 📋 FASE 1: PLAN - Idea to Blueprint

### 🧠 Idea Capture (ChatGPT)

#### P1.1: Initial Idea Clarification
```
Saya punya ide bisnis: [DESKRIPSI IDE DALAM 1-2 KALIMAT]

Bantu saya develop ide ini dengan:
1. Rewrite ide dengan lebih jelas dan compelling
2. Identifikasi core problem yang diselesaikan
3. Define target audience yang spesifik
4. Suggest 3-5 core features untuk MVP
5. Estimasi market size dan opportunity
6. Potential monetization strategies

Format: Bullet points dengan reasoning untuk setiap point.
```

#### P1.2: Problem-Solution Fit Analysis
```
Problem: [DESKRIPSI MASALAH]
Proposed Solution: [DESKRIPSI SOLUSI]

Analisis problem-solution fit:
1. Apakah problem ini real dan painful enough?
2. Seberapa sering target user mengalami problem ini?
3. How are they currently solving this problem?
4. Mengapa existing solutions tidak memuaskan?
5. Apakah solution kita significantly better?
6. Evidence apa yang perlu kita kumpulkan untuk validate?

Berikan honest assessment dengan pros/cons.
```

### 🎯 Strategic Planning (Gemini)

#### P1.3: Market Opportunity Analysis
```
Industry: [INDUSTRY YANG DITARGET]
Product Concept: [KONSEP PRODUK]
Target Market: [TARGET MARKET]

Lakukan comprehensive market analysis:

**MARKET SIZE:**
- TAM (Total Addressable Market)
- SAM (Serviceable Addressable Market)  
- SOM (Serviceable Obtainable Market)

**MARKET TRENDS:**
- 5 trend yang mendukung growth
- 3 trend yang bisa jadi challenge
- Market growth projections 3-5 tahun

**COMPETITIVE LANDSCAPE:**
- Direct competitors dengan market share
- Indirect competitors dan substitutes
- Competitive gaps dan opportunities
- Barriers to entry

**GO-TO-MARKET STRATEGY:**
- Primary channels untuk reach customers
- Customer acquisition strategies
- Pricing positioning vs competitors

Format: Executive summary dengan data sources.
```

#### P1.4: User Persona Deep Dive
```
Product: [DESKRIPSI PRODUK]
Initial Target: [TARGET USER AWAL]

Create detailed user personas:

**PRIMARY PERSONA:**
- Demographics (age, location, job, income)
- Psychographics (goals, values, lifestyle)  
- Behavioral patterns (online habits, decision making)
- Pain points (ranked by severity)
- Current solutions dan workarounds
- Jobs-to-be-done framework
- Buying process dan influence factors

**SECONDARY PERSONA:**
[Sama seperti di atas]

**USER JOURNEY MAPPING:**
- Awareness → Consideration → Decision → Onboarding → Success
- Touchpoints di setiap stage
- Emotions dan motivations
- Friction points dan opportunities

Format: Persona cards + journey visualization.
```

### 🔍 Blueprint Optimization (ChatGPT + Gemini)

#### P1.5: Feature Prioritization Matrix
```
Product Vision: [VISION STATEMENT]
User Personas: [SUMMARY OF PERSONAS]

Feature Ideas:
1. [FEATURE 1]
2. [FEATURE 2]  
3. [FEATURE 3]
[... LIST ALL FEATURE IDEAS]

Create prioritization matrix dengan criteria:
- User Impact (1-5): How much does this solve user pain?
- Business Value (1-5): Revenue/growth potential
- Technical Effort (1-5): Development complexity
- Risk Level (1-5): Technical and market risk

Formula: Priority Score = (User Impact × Business Value) / (Technical Effort × Risk Level)

Output:
- Top 3 features untuk MVP
- Features untuk V2  
- Features to avoid/deprioritize
- Reasoning untuk each decision

Format: Table dengan calculations dan recommendations.
```

---

## 🔍 FASE 2: UNDERSTAND - Deep Analysis

### 📊 Technical Requirements (DeepSeek)

#### P2.1: Tech Stack Decision Matrix
```
Project Requirements:
- Product Type: [Web App/Mobile/Desktop/etc]
- Expected Users: [Scale estimation]
- Team Size: [Number dan skill levels]
- Timeline: [Development timeline]
- Budget: [Budget constraints]
- Performance Needs: [Speed, availability requirements]

Evaluate tech stack options:

**FRONTEND:**
Compare: React vs Vue vs Angular vs Vanilla
Criteria: Learning curve, performance, ecosystem, team fit

**BACKEND:**  
Compare: Node.js vs Python vs Go vs PHP
Criteria: Performance, scalability, team expertise, cost

**DATABASE:**
Compare: PostgreSQL vs MongoDB vs Firebase vs Supabase
Criteria: Data structure fit, scaling, cost, complexity

**INFRASTRUCTURE:**
Compare: Vercel vs AWS vs Heroku vs DigitalOcean
Criteria: Cost, scaling, ease of use, features

Output recommendations dengan detailed reasoning dan trade-offs.
```

#### P2.2: Architecture Planning
```
Product: [PRODUCT DESCRIPTION]
Expected Scale: [USER/TRAFFIC PROJECTIONS]
Key Features: [LIST CORE FEATURES]

Design system architecture:

**HIGH-LEVEL ARCHITECTURE:**
- Client-server communication patterns
- Data flow architecture
- Third-party integrations needed
- Security considerations

**DATABASE DESIGN:**
- Entity relationship diagram
- Key tables dan relationships
- Indexing strategy
- Data consistency requirements

**API DESIGN:**
- RESTful endpoints structure
- Authentication/authorization flow
- Rate limiting strategy
- Error handling patterns

**SCALABILITY PLANNING:**
- Bottleneck identification
- Scaling strategies (horizontal vs vertical)
- Caching strategies
- Performance monitoring plan

Format: Technical specification document.
```

### ⚠️ Risk Assessment (DeepSeek)

#### P2.3: Comprehensive Risk Analysis
```
Project: [PROJECT DESCRIPTION]
Timeline: [TARGET TIMELINE]
Team: [TEAM COMPOSITION]
Budget: [BUDGET RANGE]

Comprehensive risk assessment:

**TECHNICAL RISKS:**
- Development complexity risks
- Technology choice risks  
- Performance/scalability risks
- Security vulnerability risks
- Integration failure risks

**BUSINESS RISKS:**
- Market acceptance risks
- Competitive response risks
- Monetization model risks
- User acquisition risks
- Partnership dependency risks

**OPERATIONAL RISKS:**
- Team/resource risks
- Timeline/scope creep risks
- Quality assurance risks
- Deployment/infrastructure risks

**EXTERNAL RISKS:**
- Regulatory changes
- Economic conditions
- Technology shifts
- Force majeure events

Format: Risk matrix dengan:
- Probability (1-5)
- Impact (1-5)  
- Risk Score (Probability × Impact)
- Mitigation strategies
- Contingency plans
- Early warning indicators
```

---

## 🚀 FASE 3: YIELD - Development & Implementation

### 💻 Development Planning (ChatGPT)

#### P3.1: MVP Scope Definition
```
Full Feature List: [COMPREHENSIVE FEATURE LIST]
Target Launch: [LAUNCH DATE]
Team Capacity: [AVAILABLE RESOURCES]

Define MVP scope:

**MVP CORE (Must Have):**
- Features essential untuk basic value delivery
- Minimum user journey yang complete
- Features yang validate core hypothesis

**MVP ENHANCED (Should Have):**
- Features yang significantly improve UX
- Features yang improve conversion
- Features yang necessary untuk launch

**POST-MVP (Could Have):**
- Nice-to-have features
- Features yang require extensive validation
- Features dengan high development cost

**WON'T HAVE (This Version):**
- Features untuk future versions
- Features dengan unclear ROI
- Features yang add complexity tanpa value

Kriteria untuk inclusion: User value vs Development effort vs Risk level.
```

#### P3.2: Development Sprint Planning
```
MVP Scope: [FINALIZED FEATURE LIST]
Timeline: [AVAILABLE WEEKS]
Team: [TEAM COMPOSITION DAN CAPACITIES]

Create detailed sprint plan:

**SPRINT BREAKDOWN:**
Week 1: [Focus area dan deliverables]
Week 2: [Focus area dan deliverables]
Week 3: [Focus area dan deliverables]
Week 4: [Focus area dan deliverables]

**DAILY BREAKDOWN:**
For each week, specify:
- Daily objectives dan tasks
- Dependencies between tasks
- Testing milestones
- Review checkpoints

**RISK MITIGATION:**
- Buffer time allocation
- Parallel work opportunities
- Critical path identification
- Contingency plans untuk delays

Format: Gantt chart style dengan dependencies.
```

### 🎨 UI/UX Design (Gemini)

#### P3.3: User Experience Flow Design
```
User Personas: [PERSONA SUMMARIES]
Core Features: [MVP FEATURES]
Business Goals: [CONVERSION OBJECTIVES]

Design optimal user experience:

**USER JOURNEY MAPPING:**
- Entry points (how users discover product)
- Onboarding flow (first-time user experience)
- Core usage patterns (repeated interactions)
- Success moments (value delivery points)
- Exit/retention strategies

**INFORMATION ARCHITECTURE:**
- Site map dan navigation structure
- Content hierarchy
- User flow diagrams
- Decision trees untuk complex flows

**INTERACTION DESIGN:**
- Key user actions dan triggers
- Feedback mechanisms
- Error prevention strategies
- Progressive disclosure patterns

**CONVERSION OPTIMIZATION:**
- Funnel analysis dan optimization points
- A/B testing opportunities
- Trust building elements
- Call-to-action optimization

Output: User flow diagrams dengan annotations.
```

### 🔧 Implementation Guidance (DeepSeek + ChatGPT)

#### P3.4: Code Architecture & Best Practices
```
Tech Stack: [CHOSEN TECHNOLOGIES]
Team Experience: [SKILL LEVELS]
Project Scale: [COMPLEXITY ASSESSMENT]

Design code architecture:

**PROJECT STRUCTURE:**
- Directory organization
- File naming conventions
- Module separation strategies
- Component architecture patterns

**CODING STANDARDS:**
- Style guides dan linting rules
- Documentation requirements
- Testing strategies dan coverage targets
- Code review processes

**DEVELOPMENT WORKFLOW:**
- Git branching strategy
- CI/CD pipeline design
- Environment management
- Deployment procedures

**PERFORMANCE CONSIDERATIONS:**
- Optimization strategies
- Monitoring dan alerting
- Error tracking dan logging
- Security implementation

Provide boilerplate code examples dan configuration files.
```

---

## 🔧 FASE 4: OPTIMIZE - Launch & Growth

### 📊 Analytics & Monitoring (Gemini)

#### P4.1: Analytics Strategy Design
```
Product: [PRODUCT DESCRIPTION]
Business Goals: [SUCCESS METRICS]
User Journey: [KEY USER FLOWS]

Design comprehensive analytics strategy:

**KEY PERFORMANCE INDICATORS:**
- Business KPIs (revenue, growth, retention)
- Product KPIs (engagement, conversion, satisfaction)
- Technical KPIs (performance, reliability, security)

**TRACKING IMPLEMENTATION:**
- Event tracking strategy
- User property definitions  
- Custom dimensions dan metrics
- Goal dan conversion setup

**DASHBOARD DESIGN:**
- Executive dashboard (high-level metrics)
- Product dashboard (feature usage, flows)
- Technical dashboard (performance, errors)
- Marketing dashboard (acquisition, campaigns)

**ANALYSIS FRAMEWORK:**
- Weekly review processes
- Monthly deep dives
- Quarterly strategic analysis
- Annual planning cycles

Output: Analytics implementation guide dengan tracking plan.
```

#### P4.2: User Feedback Collection System
```
Product Stage: [MVP/GROWTH/MATURE]
User Base: [SIZE DAN CHARACTERISTICS]
Feedback Goals: [WHAT YOU WANT TO LEARN]

Design feedback collection system:

**FEEDBACK CHANNELS:**
- In-app feedback widgets
- User interview programs
- Survey campaigns
- Support ticket analysis
- Social media monitoring
- Review platforms tracking

**FEEDBACK CATEGORIZATION:**
- Bug reports dan technical issues
- Feature requests dan enhancements
- Usability problems
- Business model feedback
- Competitive intelligence

**ANALYSIS PROCESSES:**
- Feedback prioritization frameworks
- Sentiment analysis methods
- Trend identification processes
- Action item generation

**FEEDBACK LOOP:**
- Response/acknowledgment procedures
- Implementation communication
- Impact measurement
- Continuous improvement processes

Format: Feedback management playbook.
```

### 🚀 Growth & Marketing (ChatGPT + Gemini)

#### P4.3: Launch Strategy Optimization
```
Product: [PRODUCT DESCRIPTION]
Target Audience: [AUDIENCE DETAILS]
Budget: [MARKETING BUDGET]
Timeline: [LAUNCH TIMELINE]

Design comprehensive launch strategy:

**PRE-LAUNCH (4 weeks before):**
- Community building activities
- Content marketing calendar
- Influencer outreach strategy
- Press kit preparation
- Beta user recruitment

**LAUNCH WEEK:**
- Platform prioritization (Product Hunt, social media)
- Media outreach coordination
- Community engagement activities
- Real-time monitoring dan response

**POST-LAUNCH (4 weeks after):**
- Performance analysis dan optimization
- User onboarding improvement
- Growth acceleration tactics
- Partnership development

**GROWTH CHANNELS:**
- Content marketing strategy
- Social media optimization
- SEO dan organic discovery
- Paid advertising approach
- Referral program design

Output: Launch playbook dengan daily action items.
```

---

## 🤝 AI COLLABORATION METHODS

### 🎭 AI Debate Technique

#### M1: Smart Contract Security (Multi-AI Debate)
```
**SCENARIO SETUP:**
Project: [PROJECT WITH SMART CONTRACT NEEDS]
Initial Contract: [BASIC CONTRACT CODE]

**DEBATE PARTICIPANTS:**
- ChatGPT: Contract Developer (optimistic, focused on functionality)
- Gemini: Business Analyst (strategic, user-focused)  
- DeepSeek: Security Auditor (pessimistic, security-focused)

**ROUND 1 - INITIAL POSITIONS:**

ChatGPT Prompt:
"As contract developer, defend this implementation dan explain why it meets business requirements efficiently."

Gemini Prompt:  
"As business analyst, review contract from user experience dan business model perspective. Identify gaps atau improvements."

DeepSeek Prompt:
"As security auditor, conduct thorough security review. Identify vulnerabilities, attack vectors, dan recommend hardening measures."

**ROUND 2 - RESPONSES:**
Each AI responds to others' critiques dan defends/modifies their position.

**ROUND 3 - CONSENSUS:**
Synthesize best ideas dari all perspectives into improved solution.
```

#### M2: Feature Prioritization Debate
```
**PARTICIPANTS:**
- ChatGPT: User Advocate (focus user value)
- Gemini: Business Strategist (focus ROI dan growth)
- DeepSeek: Technical Lead (focus feasibility dan risk)

**DEBATE TOPIC:** 
Feature prioritization untuk next sprint

**PROCESS:**
1. Each AI ranks features dengan their perspective
2. Explain reasoning behind rankings
3. Challenge others' priorities dengan counter-arguments
4. Find compromise solution yang balance all concerns
5. Create final priority list dengan consensus

**OUTPUT:** 
Prioritized backlog dengan multi-perspective validation.
```

### 🔄 Sequential AI Processing

#### M3: Idea Refinement Pipeline
```
**STAGE 1 - ChatGPT (Expansion):**
Input: Raw idea
Task: Expand, clarify, add possibilities
Output: Detailed concept dengan multiple angles

**STAGE 2 - Gemini (Structure):**  
Input: ChatGPT expanded concept
Task: Structure, organize, make strategic
Output: Strategic framework dengan priorities

**STAGE 3 - DeepSeek (Analysis):**
Input: Gemini structured plan  
Task: Find gaps, risks, optimizations
Output: Risk-assessed plan dengan mitigation

**STAGE 4 - ChatGPT (Implementation):**
Input: DeepSeek analyzed plan
Task: Create actionable implementation steps
Output: Detailed execution roadmap
```

### 🎯 Specialized AI Assignments

#### M4: Role-Based Prompting
```
**ChatGPT as Product Manager:**
"Acting as experienced PM, prioritize features based on user research dan business goals. Consider implementation complexity dan market timing."

**Gemini as UX Designer:**  
"Acting as senior UX designer, optimize user flows untuk conversion dan engagement. Focus on accessibility dan mobile experience."

**DeepSeek as Tech Lead:**
"Acting as senior engineer, review architecture untuk scalability, performance, dan maintainability. Identify technical debt dan optimization opportunities."
```

---

## 💡 PROMPT OPTIMIZATION TIPS

### ✅ Best Practices
- **Be Specific:** Include context, constraints, success criteria
- **Set Role:** Tell AI what perspective to take
- **Request Format:** Specify output format (table, bullet points, etc.)
- **Include Examples:** Show desired output style
- **Iterate:** Build on previous responses untuk refinement

### 🎯 Prompt Structure Template
```
ROLE: [Who the AI should act as]
CONTEXT: [Background information]
TASK: [Specific request]
CONSTRAINTS: [Limitations atau requirements]
FORMAT: [Desired output format]  
SUCCESS: [How to measure good response]
```

### 🔄 Iteration Strategies
- Start broad, then narrow down
- Ask for alternatives dan compare
- Request pros/cons analysis
- Challenge assumptions
- Seek contradictory perspectives

---

**🚀 Ready to implement? Use these prompts dengan confidence dan adapt sesuai kebutuhan specific project Anda!**
