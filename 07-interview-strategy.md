# Section 7 — Interview Strategy

An LLD interview is a high-stakes negotiation between you and an interviewer about what "good design" means. Your job is not just to build a system, but to **demonstrate senior-level thinking**: decomposition, tradeoff analysis, pragmatism, and the ability to defend your decisions.

---

## 7.1 How to Approach LLD Interviews — The Framework

### The RADIO Framework

Successful LLD interviews follow a predictable structure. Use **RADIO**:

1. **Requirements Clarification** — Understand what we're building
2. **API/Actions** — Define public methods and operations
3. **Data Model** — Entity relationships and internal state
4. **Interface Design** — Class hierarchy, inheritance, composition
5. **Optimization** — Scalability, edge cases, extensibility

This isn't rigid—it's a mental checklist. You don't present it verbatim to the interviewer; you execute it naturally.

### Time Allocation for 45-Minute Interview

```
Requirements Clarification:      5-7 minutes
High-level entity identification: 5 minutes
Core class design:               12-15 minutes
Deep dive on key components:     10 minutes
Extensibility & tradeoffs:       5-8 minutes
Edge cases & discussion:          3-5 minutes
```

Why this structure?
- **Early requirements** prevent building the wrong thing
- **Mid-interview depth** shows you can code under pressure
- **Late extensibility** signals senior thinking
- **Final discussion** lets you recover from mistakes

### What to Do in the First 2 Minutes

**Minute 1: Active Listening**
- Listen to the full requirements without interrupting
- Write down key nouns (entities) and verbs (operations)
- Jot down any constraints mentioned

**Minute 2: Clarifying Questions**
Ask 2-3 specific questions:
- "What's the scale we're optimizing for? How many [users/requests/items]?"
- "Do we need to handle [specific edge case]?"
- "Should this be strongly consistent or eventually consistent?"

**What NOT to do:**
- ❌ Start coding before understanding requirements
- ❌ Ask "will we need to scale?" (every system scales)
- ❌ Assume all requirements are obvious

### How to Use the Whiteboard/Editor Effectively

**Whiteboard Strategy:**
- Draw boxes (classes) and arrows (relationships) first
- Don't erase—annotate changes as you evolve the design
- Use color to highlight critical paths or potential issues
- Leave space for notes about tradeoffs

**Code Editor Strategy:**
- Start with class signatures, not implementations
- Use clear, obvious data structures first (dict, list)
- Add type hints immediately
- Leave TODOs for complex logic you'll discuss verbally

**Physical Flow:**
- High-level design (5 min): boxes and arrows
- API design (3 min): method signatures
- Single concrete implementation (8 min): one critical class
- Then discuss, don't complete everything

---

## 7.2 Communication Strategy

### How to Think Out Loud Effectively

Senior candidates do NOT think silently then present solutions. They narrate their reasoning.

**Pattern to follow:**

> "I'm thinking about this problem. I see we need to [action]. The key question is: how should we [design decision]? Let me think out loud..."

**What this signals:**
- ✅ Transparency in process (interviewers want to follow your logic)
- ✅ Confidence balanced with humility (you're open to feedback)
- ✅ Senior-level decomposition (you break problems into steps)

**Weak inner monologue:**
> "Umm, I think we need a class... maybe called Manager? That handles... uh... things?"

**Strong inner monologue:**
> "I notice three core responsibilities here: [1], [2], and [3]. I could put all of them in one class, but that violates single responsibility. Instead, I'll create [ClassA] to handle [1], [ClassB] to handle [2]. They'll communicate via [interface]. This buys us flexibility later if requirements change."

### How to Present Design Decisions as Tradeoff Discussions

Don't present solutions as gospel. Present them as reasoned choices.

**Template:**
> "I'm considering **[Option A]** versus **[Option B]**. Option A gives us [benefit A], but at the cost of [tradeoff A]. Option B gives us [benefit B], but requires [tradeoff B]. Given [context/constraint], I'll go with **[Option A]** because [reason]."

**Example:**
> "I could use a simple dictionary to store user preferences, or I could implement the Strategy pattern to make preference logic pluggable. The dict is simpler and faster for our current scope. The Strategy pattern buys us extensibility but adds complexity we don't need yet. I'll start with the dict because YAGNI, and we can refactor if we see patterns emerging."

### How to Handle Disagreement with the Interviewer

Disagreement is an opportunity to show the "Have Backbone; Disagree and Commit" principle.

**Scenario:** Interviewer suggests a design you disagree with.

**Weak response:**
> "Oh, yeah, that could work too. Let me try that instead."

**Strong response:**
> "I hear you. Let me make sure I understand the tradeoff: your approach would [consequence], whereas my approach [consequence]. Both are valid, but I'm concerned about [specific issue] with your approach. Can I stick with my design, and we can revisit if issues emerge?"

If the interviewer pushes back again, be gracious:
> "I appreciate the feedback. You might be seeing something I'm not. Let me implement your approach and we'll see where it takes us."

**Key:** You're not arguing; you're reasoning transparently. Interviewers respect candidates who defend decisions without being defensive.

### When to Ask Questions vs When to Make Assumptions

**Ask questions when:**
- The requirement is genuinely ambiguous
- The answer significantly affects architecture (e.g., scale, consistency, user count)
- You're unsure about existing systems (e.g., "is there a payment service already?")

**Make assumptions when:**
- The interviewer seems to expect you to move forward
- The detail doesn't affect the core design
- You've asked related questions already

**Signal your assumptions:**
> "I'm assuming we need to notify users in real-time. If we only need eventual consistency, my approach changes. Is real-time delivery a hard requirement?"

### How to Explain Your Design to a Non-Expert

This skill separates senior candidates from juniors.

**The 60-second elevator pitch:**
> "We need to store three types of entities: Users, Orders, and Payments. Users create Orders. Each Order tracks its Payment status. We use a relational database for consistency and a cache layer for hot data. The main flow is: user submits order → validate inventory → process payment → transition order status."

Notice:
- ✅ Nouns then verbs
- ✅ Data relationships
- ✅ Technology justification
- ✅ Happy path in one sentence

### Template Phrases

Copy these into your mental toolkit:

**For design decisions:**
- "I'm considering X vs Y. X gives us..., Y gives us... I'll go with X because..."
- "This component needs to handle [concern]. One approach is [A], another is [B]. I prefer [A] because..."

**For starting design:**
- "Let me start with the core entities and then we can extend..."
- "The happy path is [flow]. Now let me handle [edge case]..."

**For uncertainty:**
- "One concern here is... we could address it by..."
- "I'm not 100% sure about [aspect]. Let me note it and come back if we have time."

**For handling objections:**
- "That's a great point. Let me think through the implications..."
- "I hadn't considered [consequence]. Let me adjust the design to account for that."

**For signaling depth:**
- "This component is critical. Let me spend a minute on the implementation details..."
- "We could handle this at the database level or in the application. I prefer the application because..."

### How to Recover When You Realize Your Design Has a Flaw

This happens to everyone. How you handle it is what matters.

**Step 1: Name it immediately**
> "Wait, I see a flaw in my approach. If we [scenario], then [problem]."

Why? You get credit for catching it, not points deducted for having made it.

**Step 2: Propose a fix**
> "We could fix this by [solution]. That changes [consequence]."

**Step 3: Decide whether to refactor or continue**
> "Should I redesign this piece, or keep moving and come back to it?"

**Example dialogue:**
> **You:** "So the Order class tracks status transitions... Oh wait. If we have concurrent requests, we could have a race condition in the transition logic."
> 
> **Interviewer:** "Right, how would you handle that?"
> 
> **You:** "We could use a lock on the Order aggregate, but that limits concurrency. Or we could make the state transition idempotent, so duplicate requests are safe. I prefer idempotency because it scales better. Let me update the design..."

Notice: you didn't hide the flaw, you showed problem-solving.

---

## 7.3 Identifying Entities Quickly

### The "Nouns and Verbs" Technique

**Core idea:** The nouns in the requirement are your objects; the verbs are your methods.

**Process:**

1. Read the requirement slowly
2. Underline or note every noun (person, place, thing, entity)
3. Note every verb (action, operation, state change)
4. Ignore adjectives and modifiers initially

**Example: Parking Lot System**

**Requirement:**
> "Design a parking lot system. Customers enter through an entrance gate, park their vehicle in an available spot, and exit through an exit gate. The system tracks vehicle locations and charges based on duration parked."

**Nouns identified:**
- Parking lot
- Entrance gate / Exit gate
- Customer / Vehicle
- Spot
- Duration
- Charge

**Verbs identified:**
- Enter (action on gate)
- Park (action on spot)
- Exit (action on gate)
- Track (action on system)
- Charge (action on system)

**Initial entities:**
- `ParkingLot` (main facade)
- `Gate` (entrance/exit)
- `Spot` (parking space)
- `Vehicle`
- `Ticket` (entry record)
- `Rate` (pricing logic)

### Start with Actors → Actions → Objects

**Actors:** Who interacts with the system?
- Customer (a human user)
- System (backend processes)

**Actions:** What do they do?
- Customer enters, parks, exits
- System validates, charges, tracks

**Objects:** What things are involved?
- Vehicle, Spot, Gate, Ticket, Bill

This sequence prevents you from creating abstract cruft.

### Template for Entity Extraction

```
REQUIREMENT → ACTORS, ACTIONS, OBJECTS → CLASS SKETCH

Actors:
  - [Actor 1]: Can [actions]
  - [Actor 2]: Can [actions]

Objects:
  - [Object 1]: Has [attributes], can [methods]
  - [Object 2]: Has [attributes], can [methods]

Relationships:
  - [Object 1] ----(verb)----> [Object 2]

Excluded (out of scope):
  - [What we're NOT building]
```

### Walk-Through Example: Parking Lot

**Actors:**
- Customer (parks vehicle, pays)
- Admin (manages rates, handles issues)

**Objects:**
- Vehicle: has license plate, parking level, spot number
- Spot: has level, row, spot number, size (compact/regular/large), availability
- ParkingLot: has levels, spots, entry gate, exit gate
- Ticket: has vehicle, entry time, spot
- Rate: computes charge based on duration and vehicle type

**Relationships:**
- Customer --enters--> ParkingLot --via--> Gate
- Vehicle --parks-in--> Spot
- Spot --belongs-to--> Level
- Garage --contains--> Level
- Ticket --represents--> Parking Session

**Excluded (based on typical requirement scope):**
- Credit card processing (assume external service)
- Traffic management
- Vehicle maintenance

### Common Entity Identification Mistakes

| Mistake | Example | How to Catch It |
|---------|---------|-----------------|
| Creating a "Manager" for everything | `ParkingManager`, `VehicleManager`, `TicketManager` | Red flag: if your class name ends in "Manager", rethink it. Start with single responsibility. |
| Forcing inheritance when composition fits | Making `Car` and `Bike` inherit from `Vehicle` when the only shared property is license plate | Ask: would you ever need a Vehicle base class in code? If only for type annotations, use composition. |
| Forgetting actors | Designing for only happy path, ignoring edge cases like "lot is full" or "admin revokes ticket" | Always ask: who interacts with each object? What can go wrong for each actor? |
| Creating objects that are just data bags | `VehicleData`, `TicketInfo` | If an object has no methods and only stores data, move it to a dataclass or dict. |
| Over-normalizing relationships | Creating a `ParkingSession` entity separate from `Ticket` when they're the same | Unify if they have identical state and lifecycle. Split only if they diverge. |

---

## 7.4 Avoiding Overengineering

Overengineering is the #1 rejection reason for mid-level candidates trying to seem senior. Senior candidates do the opposite: they start simple and justify complexity.

### Signs You're Overengineering in an Interview

- You use design patterns you haven't implemented yet
- You're creating abstractions for "future extensibility" not mentioned in requirements
- You have more class files than core features
- You can't explain your design in 30 seconds
- You've implemented 3+ design patterns in one solution
- You're debating Framework X vs Framework Y before the core design works
- You created a "Manager" or "Handler" class that does nothing yet

### The "YAGNI Test" — 3 Questions to Ask Before Adding Complexity

**YAGNI = "You Ain't Gonna Need It"**

Before adding a feature, pattern, or abstraction:

1. **Does the requirement or a follow-up question suggest this?**
   - If no: skip it.
   - If "maybe": skip it and prepare to add it if asked.

2. **Would two different implementations reveal the same pattern?**
   - If you only have one use case now: not a pattern, no abstraction needed.
   - If the interviewer hints at a second use case: now you can generalize.

3. **Does simplicity prevent me from answering the question?**
   - If the simple version answers the core question: stick with it.
   - If the simple version breaks under scrutiny: now add structure.

**Example: Notification System**

**Simple approach:**
```python
class NotificationService:
    def send(self, user_id, message):
        # Send via email or SMS
        if user.preferred_channel == "email":
            self.email_service.send_email(user.email, message)
        else:
            self.sms_service.send_sms(user.phone, message)
```

**Over-engineered approach:**
```python
from abc import ABC, abstractmethod

class NotificationChannel(ABC):
    @abstractmethod
    def send(self, user, message): pass

class EmailChannel(NotificationChannel):
    def send(self, user, message): ...

class SMSChannel(NotificationChannel):
    def send(self, user, message): ...

class SlackChannel(NotificationChannel):
    def send(self, user, message): ...

class NotificationService:
    def __init__(self, channels: Dict[str, NotificationChannel]):
        self.channels = channels
    def send(self, user_id, channel_type, message): ...
```

**When is the complex version justified?**
- **Interviewer:** "Now we need to support Slack, Discord, and Telegram."
- **You:** "Good, now a pattern emerges. Let me refactor to a Strategy pattern."

**In an interview:** Start simple. If asked to extend to 3+ channels, then bring out the abstractions. That's what "insist on highest standards" means: build what's needed, not what *might* be needed.

### How Many Design Patterns is "Too Many" in One Answer?

- 1 pattern: ✅ Perfect. Shows focused thinking.
- 2 patterns: ✅ OK if they're different concerns (e.g., Factory for creation, Strategy for behavior).
- 3+ patterns: ⚠️ Rarely justified. Signals overthinking.

### When Simplicity Beats Elegance

**Scenario: Notification rate limiting**

**Elegant solution:**
```python
class RateLimiter(ABC):
    @abstractmethod
    def is_allowed(self, key): pass

class TokenBucketLimiter(RateLimiter): ...
class SlidingWindowLimiter(RateLimiter): ...

class NotificationService:
    def __init__(self, limiter: RateLimiter): ...
```

**Simple solution that works just as well:**
```python
class NotificationService:
    def __init__(self):
        self.last_send_time = {}
    
    def can_send(self, user_id):
        if user_id not in self.last_send_time:
            return True
        return time.time() - self.last_send_time[user_id] > MIN_INTERVAL
```

**In an interview, the simple solution is better** because:
- It answers the question: "show me rate limiting"
- It's bug-free (less code = fewer bugs)
- You have time to handle edge cases
- It signals confidence, not insecurity

Only refactor to the elegant solution if:
- The interviewer asks for different rate-limiting algorithms
- The simple solution obviously scales poorly
- You have time and the interviewer seems to want depth

---

## 7.5 Time Management Strategy

### Detailed Minute-by-Minute Breakdown

```
00:00-02:00  Requirement Gathering
             - Listen actively
             - Ask 2 clarifying questions
             - Write down entities and constraints

02:00-07:00  High-Level Design
             - Sketch boxes on whiteboard (5 main entities)
             - Draw relationships (arrows, labels)
             - Name classes, don't implement yet
             - Agree with interviewer: "Does this capture the design?"

07:00-12:00  API Definition
             - Write method signatures on main classes
             - Start with happy path operations
             - Get agreement: "Are these the core operations?"
             
12:00-25:00  Core Implementation Deep Dive
             - Pick 1-2 most complex classes
             - Write complete implementation (with bugs if necessary)
             - Handle edge cases for those classes
             - Don't implement everything, just show depth

25:00-35:00  Extensibility & Tradeoffs
             - Walk through a follow-up scenario
             - Show how your design adapts
             - Discuss one alternative you considered
             - Highlight design decisions defending your choice

35:00-42:00  Edge Cases & Hardening
             - Concurrency (if relevant)
             - Failures (network, database)
             - Constraints (scale, performance)
             - Don't implement, just discuss

42:00-45:00  Q&A / Wrap-up
             - Answer clarifying questions
             - Recap your key decisions
             - Discuss what you'd do with more time
```

### What to Prioritize If Running Short

**If short on time (at 25-minute mark with 20 minutes left):**

**Keep:**
- Core entity interactions (the core loop that makes the system work)
- Main class implementations
- One complex edge case handled well

**Mention but skip:**
- Secondary features
- Optimizations you could add
- Test infrastructure
- Logging / monitoring (mention it, don't implement)

**Don't start:**
- Refactoring code you've already written
- Adding design patterns you haven't implemented
- Premature optimization

### What to Mention But Skip Implementing

Phrase things strategically:

> "For error handling, I'd wrap this call in a try-catch and retry with exponential backoff. For now, let me keep it simple to focus on the core logic."

> "We'd obviously want to cache this at the persistence layer, but let me show you the logic first and we can discuss caching strategies if needed."

> "In production, I'd use a message queue here, but for this design, let me show the synchronous happy path."

This signals:
- ✅ You know what production code needs
- ✅ You can prioritize what matters in an interview
- ✅ You're being pragmatic, not just coding whatever comes to mind

### How to Signal Depth Without Getting Lost in Details

**Don't do this:**
```python
def find_available_spot(self):
    # Spend 5 minutes writing complex search algorithm
    # Interviewer loses track of main design
```

**Do this:**
```python
def find_available_spot(self):
    # Simple implementation
    for spot in self.spots:
        if spot.is_available:
            return spot
    
# Mention depth:
# "In production, I'd index this by size and level for O(1) lookup,
#  But for now, the linear scan shows the concept. Should I drill into the indexing?"
```

The interviewer appreciates you're capable of thinking deeply AND can stay focused on the main problem.

### The "Breadth vs Depth" Balance

**Breadth** = How much of the system you cover
**Depth** = How complete your implementation is

**The tradeoff:**

| Approach | Coverage | Implementation | Best When |
|----------|----------|-----------------|-----------|
| Broad & shallow | All core entities | Signatures only | Interviewer wants to see big picture |
| Deep & narrow | 2-3 key components | Full working code | Interviewer asks "show me the code" |
| Balanced | All entities + detailed flow | 1-2 classes fully implemented | Standard interview |

**Strategy:** Start balanced. Adjust based on feedback:
- If interviewer asks "how would you implement X?": go deeper
- If interviewer says "that's good, now let's talk about Y": broaden

---

## 7.6 How Amazon Interviewers Think

Amazon hires on Leadership Principles, not just technical skill. Your LLD interview is evaluated through this lens:

### Ownership
**What they look for:** Does the candidate think about edge cases and production concerns?

- ✅ Mentions error handling, logging, monitoring
- ✅ Thinks through "what if this fails?"
- ✅ Asks about scale and constraints
- ❌ Builds the happy path and stops
- ❌ Says "we'd handle that in production"

**In your interview:**
- Proactively mention failure scenarios: "If the database is down, we'd retry with a circuit breaker"
- Think about operations: "We'd want to monitor queue depth here"
- Ask about constraints: "What's our SLA for notification latency?"

### Dive Deep
**What they look for:** Can the candidate go deep on any component when asked?

- ✅ Implements a complex class fully and correctly
- ✅ Explains why they chose X over Y for a component
- ✅ Handles edge cases in their implementation
- ❌ Stays surface-level on everything
- ❌ Can't explain their own code when asked

**In your interview:**
- See a follow-up coming? Go deep on that component before asked
- When implementing, handle edge cases (not just happy path)
- Be ready with alternative approaches for your choices

### Bias for Action
**What they look for:** Do they make decisions or waffle?

- ✅ Makes a choice and justifies it: "I'll use Redis for this because..."
- ✅ Moves forward even with incomplete information
- ✅ Uses pragmatism: "I'll simplify this for the interview scope"
- ❌ Says "it depends" without elaborating
- ❌ Endlessly debates options without deciding
- ❌ Waits for permission to move forward

**In your interview:**
- Make decisions quickly: "I'll use a hash map for O(1) lookup"
- Say why: "...because reads are frequent and we need low latency"
- Move on: "Shall I implement this class next?"

### Insist on Highest Standards
**What they look for:** Is the design clean and well-structured?

- ✅ Classes have single responsibility
- ✅ Code is readable and follows conventions
- ✅ Design is extensible with minimal changes
- ✅ Tradeoffs are acknowledged (not hidden)
- ❌ Spaghetti code mixing concerns
- ❌ Magic numbers and unclear variable names
- ❌ "We'll refactor this later"

**In your interview:**
- Name classes and methods clearly
- Keep classes focused
- Acknowledge shortcuts: "I'm using a dict for simplicity here, but in production we'd validate inputs"

### Have Backbone; Disagree and Commit
**What they look for:** Can they defend design decisions?

- ✅ Explains why they chose their approach
- ✅ Listens to feedback and adapts if convinced
- ✅ Stands by reasonable decisions when challenged
- ❌ Changes approach on minor pushback
- ❌ Says "I don't know" too often
- ❌ Defensive when disagreed with

**In your interview:**
- Be confident: "I chose composition over inheritance because..."
- Be open: "That's a valid concern. Here's how I'd address it..."
- Be decisive: Don't ask permission to move forward

### Bar Raiser Perspective

Amazon bar raiser interviewers (more experienced, setting hiring standards) look for:
- Ability to identify what matters vs what doesn't
- Clean code that signals experience
- Thoughtful tradeoff discussions
- Production mindset even in interviews
- Communication clarity

**Tell-tale signs of bar raiser evaluation:**
- They ask "why" even after you explain
- They push back on your design choices
- They explore edge cases you didn't mention
- They ask about operational concerns (monitoring, failure modes)

If you sense a bar raiser, show:
- Thoughtful decisions with explicit tradeoffs
- Production experience (mention patterns you've used)
- Operational thinking
- Confidence balanced with openness to feedback

### What "Senior" Means in Amazon LLD Context

**SDE II (Mid-level):**
- Designs that work
- Can implement core features
- Handles basic edge cases
- Needs guidance on tradeoffs

**SDE III (Senior):**
- Designs that work AND are maintainable
- Implements with production rigor
- Proactively identifies edge cases and failure modes
- Explains tradeoffs clearly
- Thinks about operational concerns (monitoring, failure recovery)
- Asks insightful follow-up questions
- Communicates constraints and assumptions

**In your interview, signal SDE III by:**
- Mentioning scale and performance early
- Implementing one component completely and correctly
- Discussing failure modes
- Asking about SLA/requirements specificity
- Being pragmatic about scope

### How LLD Interviews Differ Across Levels

| Aspect | SDE II | SDE III |
|--------|--------|--------|
| **Scope** | Can handle 1 follow-up question | Can handle 2-3 follow-up questions comfortably |
| **Code** | Functional, basic structure | Clean, production-ready patterns |
| **Tradeoffs** | Lists options | Explains implications of each |
| **Failures** | Might not mention them | Proactively designs for graceful degradation |
| **Communication** | Explains what they're doing | Explains why and invites feedback |
| **Depth** | Can implement 1 class fully | Can implement 2-3 classes fully |

---

## 7.7 Common Rejection Reasons

### 15+ Specific Rejection Reasons with Explanations

#### 1. Could not decompose the problem into classes

**What the interviewer saw:**
- One giant God class doing everything
- No separation of concerns
- Methods that do 5 different things

**Example:**
```python
class NotificationSystem:
    def send_notification(self, user_id, message):
        # Validates user
        # Fetches preferences
        # Decides channel
        # Sends message
        # Logs
        # Updates stats
```

**What should have happened:**
- User class for user data
- Preference class for user preferences
- NotificationChannel for each type
- NotificationService for orchestration
- Logger for logging

**How to avoid it:** Start with the nouns in the requirement. Each noun → likely a class.

---

#### 2. Design was not extensible

**What the interviewer saw:**
- Follow-up question asked to add a feature
- Your design required major refactoring
- Hardcoding of types or logic

**Example:**
```python
class NotificationService:
    def send_notification(self, user_id, message, channel_type):
        if channel_type == "email":
            send_via_email(...)
        elif channel_type == "sms":
            send_via_sms(...)
        elif channel_type == "slack":
            send_via_slack(...)
        # Adding a 10th channel means 10th if statement
```

**What should have happened:**
Anticipate extensibility even without being asked:
```python
class NotificationService:
    def __init__(self, channels: Dict[str, NotificationChannel]):
        self.channels = channels
    def send(self, user_id, channel_type, message):
        self.channels[channel_type].send(user_id, message)
```

**How to avoid it:** Ask: "What if we add X feature later?" and design for it proactively.

---

#### 3. Could not discuss tradeoffs

**What the interviewer saw:**
- Made design choices without explaining them
- Said "it depends" and stopped there
- Didn't acknowledge downsides of their choices

**Example:**
**Interviewer:** "Why did you choose a hash map to store users?"
**You:** "Because it's fast."
**Interviewer:** "But what about [concern]?"
**You:** "Um... I didn't think about that."

**What should have happened:**
> "I chose a hash map for O(1) lookup because read are frequent. The tradeoff is we need to rebuild it if we restart, so I'd also persist backups to disk. Given our scale, this tradeoff is acceptable."

**How to avoid it:** For every architectural choice, know the alternative and why you chose yours.

---

#### 4. Over-engineered the solution

**What the interviewer saw:**
- Used 3 design patterns when 1 would do
- Created abstractions for hypothetical features
- Spent time on infrastructure not asked for

**Example:**
- Created a Factory, Observer, and Singleton for a simple task
- Built a plugin system when only one implementation existed
- Spent 10 minutes on dependency injection when a simple constructor call worked

**What should have happened:**
Start simple, refactor if asked for extensibility.

**How to avoid it:** Ask yourself: "Is this required by the spec or asked by the interviewer?" If no, skip it.

---

#### 5. Code did not compile / had significant bugs

**What the interviewer saw:**
- Syntax errors that would fail immediately
- Logic errors in core flow
- Type mismatches

**Example:**
```python
def find_user(self, user_id):
    for user in self.users:
        if user.id == user_id:
            return user
    # Missing return statement; could return None implicitly
```

**What should have happened:**
- Test code mentally before writing
- Handle all code paths explicitly
- Use type hints to catch errors

**How to avoid it:** Write slowly and deliberately. Pause before submitting code and read it once.

---

#### 6. Could not handle follow-up questions

**What the interviewer saw:**
- Paused for long time when asked variant
- Had to redesign significantly
- Contradicted earlier statements

**Example:**
**Interviewer:** "Now notification needs to support batching. How does your design change?"
**You:** "Um... I'd need to redesign the whole thing..."

**What should have happened:**
Design with extensibility in mind. Have answer ready: "I'd add a Batch class that groups notifications, and NotificationService would check if batching is enabled..."

**How to avoid it:** Anticipate 1-2 follow-up questions and design for them. You don't mention them unless asked, but you're ready.

---

#### 7. Spent too much time on unimportant details

**What the interviewer saw:**
- 10 minutes spent on database schema when core logic not yet discussed
- Perfecting a simple utility function while critical components unimplemented
- Debating minor naming conventions instead of moving forward

**What should have happened:**
Prioritize ruthlessly. Core logic first, details second.

**How to avoid it:** Timebox each phase. At 10-minute mark, high-level design should be done.

---

#### 8. Did not ask enough clarifying questions

**What the interviewer saw:**
- Made assumptions that contradicted hidden requirements
- Designed for single user when system needed millions
- Assumed real-time when batch processing would have worked

**What should have happened:**
Ask 2-3 specific questions:
- Scale?
- Latency requirements?
- Consistency guarantees?

**How to avoid it:** Always clarify. It shows senior thinking.

---

#### 9. Kept changing design mid-interview

**What the interviewer saw:**
- Started with one approach, abandoned it
- Introduced concepts not in original design
- Seemed indecisive

**What should have happened:**
Once you agree on high-level design, stick with it. If you must change, explain why: "I realized [issue], so I'm changing [component]."

**How to avoid it:** Get interviewer buy-in on high-level design before coding. Changes are now improvements, not reversals.

---

#### 10. Did not separate concerns properly

**What the interviewer saw:**
- Business logic mixed with persistence logic
- Presentation concerns in domain objects
- UI code tied to domain classes

**Example:**
```python
class Order:
    def validate_and_print_receipt(self):
        # Business logic mixed with printing
```

**What should have happened:**
```python
class Order:
    def validate(self): ...  # Pure business logic

class ReceiptPrinter:
    def print_receipt(self, order): ...  # Printing concern
```

**How to avoid it:** Single Responsibility Principle. Ask: what would change if [aspect] changed? If that answer spans multiple classes, you've mixed concerns.

---

#### 11. Used wrong data structure

**What the interviewer saw:**
- Used a list where O(n) lookups happened frequently
- Used a single number where a dictionary with counts was needed
- Didn't think about performance implications

**Example:**
```python
# Wrong: lookup is O(n)
def find_spot(self, lot_id, spot_number):
    for spot in all_spots:
        if spot.lot_id == lot_id and spot.number == spot_number:
            return spot

# Right: lookup is O(1)
def find_spot(self, lot_id, spot_number):
    return self.spots_by_lot[lot_id][spot_number]
```

**What should have happened:**
Think about access patterns. If you search by X frequently, index by X.

**How to avoid it:** For each class, list the access patterns and choose data structures accordingly.

---

#### 12. Forgot about concurrency

**What the interviewer saw:**
- Thread-unsafe operations
- Race conditions not addressed
- Didn't mention synchronization

**Example:**
```python
# Not thread-safe
if spot.is_available:  # Another thread might have reserved it
    spot.reserve()
```

**What should have happened:**
```python
# Thread-safe
if spot.reserve():  # Atomic operation
    # Successfully reserved
else:
    # Spot was taken
```

**How to avoid it:** Ask about concurrency upfront. If multi-threaded, design with locks or atomic operations in mind.

---

#### 13. Designed without knowing constraints

**What the interviewer saw:**
- Designed for millions of users but never asked scale
- Designed for real-time when requirements allowed eventual consistency
- Designed for redundancy when single-threaded was sufficient

**What should have happened:**
Clarify constraints:
- How many users/requests per second?
- Latency requirements?
- Consistency guarantees needed?

**How to avoid it:** Always ask. Constraints shape design.

---

#### 14. Could not explain their own code

**What the interviewer saw:**
- Asked about method they wrote
- Couldn't justify the approach
- Showed lack of understanding

**Example:**
**Interviewer:** "Why did you use a Comparator here instead of Comparable?"
**You:** "Um... I thought that was the pattern?"

**What should have happened:**
> "I chose Comparator because it allows multiple sort orders without changing the Order class. Comparable would couple the Order to one sort order."

**How to avoid it:** Before writing code, understand why you're writing it that way.

---

#### 15. Missed obvious edge cases

**What the interviewer saw:**
- Design fell apart under edge cases
- Classic problems like "what if count reaches max" not considered
- No mention of error paths

**Examples:**
- What if the user doesn't exist?
- What if we're out of parking spots?
- What if the payment fails?

**What should have happened:**
Proactively mention edge cases or at least be ready when asked.

**How to avoid it:** For each operation, ask: "What can go wrong?"

---

## 7.8 Strong vs Weak Answer Examples

Let's examine one complex problem: **A real-time notification system** answering to all requirements.

### The Problem

> "Design a real-time notification system for a social media platform. Users can receive notifications for likes, comments, shares, and follows. Notifications should be delivered within 1 second. Users can mark notifications as read. The system should handle millions of users and requests per second."

---

### WEAK Answer Approach

**Opening (Weak):**
> "I'll create a Notification class, a User class, and a Device class. Then I'll handle sending. Let me start coding."

**High-level design (Weak):**
```
Notification -----> User
     ^
     |
Device
```

**Implementation (Weak):**
```python
class Notification:
    def __init__(self, notification_id, content):
        self.id = notification_id
        self.content = content
        self.is_read = False

class User:
    def __init__(self, user_id):
        self.id = user_id
        self.notifications = []
    
    def add_notification(self, notification):
        self.notifications.append(notification)

class NotificationService:
    def send_notification(self, user_id, content, event_type):
        notification = Notification(uuid.uuid4(), content)
        user = self.get_user(user_id)  # Assume exists
        user.add_notification(notification)
        # Direct async send
        self.send_to_device(user, notification)
    
    def send_to_device(self, user, notification):
        # Send to all devices
        for device in user.devices:
            requests.post(f"https://device/notify", data=notification)
```

**Why it's weak:**
- ❌ No consideration of scale (millions of users → need queuing)
- ❌ No error handling (device requests fail, what happens?)
- ❌ No persistence (if process dies, notifications are lost)
- ❌ No acknowledgment of constraints (1-second latency requires architecture, not just simple code)
- ❌ Treats devices as always-on (doesn't handle offline users)
- ❌ No separation of concerns (notification storage mixed with delivery)
- ❌ Synchronous in a real-time system (blocks on network I/O)

**When asked about scale:**
> "Oh, we'd need to add caching and a queue. Let me refactor..."

(Too late—the entire design needs rethinking.)

---

### STRONG Answer Approach

**Opening (Strong):**
> "I hear we need a real-time notification system for millions of users with sub-second latency. Let me clarify three things: Is real-time push required, or can we batch notifications? Should we handle offline users? What's our consistency model—is it OK if a user misses a notification?"

(After clarifications, assuming: real-time push, offline queuing, eventual consistency)

> "Given those constraints, here's my approach: notifications will be generated at the event source (like-service), pushed to a pub/sub system (Kafka), consumed by delivery workers, and stored for retrieval by clients."

**High-level design (Strong):**
```
Event Source (Like Service)
    ↓
Event Publisher (Topic: notifications.{user_id})
    ↓
Notification Consumer Workers
    ├→ Notification Store (for retrieval by clients)
    ├→ Message Queue (per user, for ordering)
    └→ Push Service (real-time delivery to devices)

Client
    ├→ Pulls from Message Queue (for offline catch-up)
    └→ Receives push (real-time updates)
```

**Key architectural choices:**
> "I'm using Kafka for event distribution because it gives us parallel consumption, replay capability for debugging, and natural sharding by user_id for scale. Kafka handles millions of events per second."

> "I'm queueing notifications per user (in Redis or Memcached) so clients can catch up when offline without scanning a huge database."

> "I'm separating storage (for history) from delivery (for real-time) because their access patterns are different."

**Implementation (Strong):**

**1. Event Source:**
```python
class NotificationEvent:
    """Immutable event emitted by services like LikeService"""
    def __init__(self, event_id, user_id, event_type, actor_id, timestamp):
        self.event_id = event_id  # Idempotency
        self.user_id = user_id
        self.event_type = event_type  # "like", "comment", etc.
        self.actor_id = actor_id  # Who triggered the event
        self.timestamp = timestamp
        self.metadata = {}
```

**2. Notification Aggregation:**
```python
class Notification:
    """User-facing notification (may aggregate multiple events)"""
    def __init__(self, notification_id, user_id, content, event_ids):
        self.id = notification_id
        self.user_id = user_id
        self.content = content
        self.event_ids = event_ids  # For deduplication
        self.created_at = time.time()
        self.is_read = False

class ReadService:
    """Manages notification read state"""
    def __init__(self, redis_client):
        self.redis = redis_client
    
    def mark_as_read(self, user_id, notification_ids):
        key = f"read_notifications:{user_id}"
        self.redis.sadd(key, *notification_ids)
    
    def is_read(self, user_id, notification_id):
        key = f"read_notifications:{user_id}"
        return self.redis.sismember(key, notification_id)
```

**3. Delivery Pipeline:**
```python
class NotificationConsumer:
    """Consumes from Kafka, acknowledges idempotency"""
    def __init__(self, kafka_consumer, storage, push_service):
        self.kafka = kafka_consumer
        self.storage = storage
        self.push = push_service
    
    def process_event(self, event: NotificationEvent):
        # Deduplication: check if event_id already processed
        if self.storage.event_exists(event.event_id):
            return  # Idempotent
        
        # Create notification
        notification = self._create_notification(event)
        
        # Dual write: storage and queue
        self.storage.save_notification(notification)
        self._enqueue_for_user(event.user_id, notification)
        
        # Real-time push attempt
        self.push.send_async(event.user_id, notification)
        
        # Mark event processed
        self.storage.mark_event_processed(event.event_id)
    
    def _enqueue_for_user(self, user_id, notification):
        queue_key = f"notifications:{user_id}"
        # Using sorted set for ordering
        self.redis.zadd(queue_key, {notification.id: notification.created_at})
    
    def _create_notification(self, event):
        # Format event into user-facing notification
        content = self._format_content(event)
        return Notification(uuid.uuid4(), event.user_id, content, [event.event_id])

class PushService:
    """Handles real-time push to devices"""
    def __init__(self, device_registry):
        self.devices = device_registry
    
    def send_async(self, user_id, notification):
        devices = self.devices.get_active_devices(user_id)
        for device in devices:
            # Fail gracefully; don't block consumer
            try:
                self.push_to_device_async(device, notification)
            except Exception as e:
                logger.error(f"Failed to push to device {device.id}: {e}")
```

**4. Client Retrieval:**
```python
class NotificationService:
    def __init__(self, storage, redis_queue):
        self.storage = storage
        self.queue = redis_queue
    
    def get_recent_notifications(self, user_id, limit=50, since_timestamp=None):
        """
        Get both stored notifications and queued ones for offline catch-up.
        Returns ordered list with read status.
        """
        # Option 1: If user is catching up (long offline), fetch from storage
        if since_timestamp:
            notifications = self.storage.get_notifications_since(user_id, since_timestamp, limit)
        else:
            # Option 2: If just refreshing, fetch from queue (more recent)
            queue_key = f"notifications:{user_id}"
            notification_ids = self.queue.zrevrange(queue_key, 0, limit - 1)
            notifications = [self.storage.get_notification(n_id) for n_id in notification_ids]
        
        # Enrich with read status
        for notif in notifications:
            notif.is_read = self.is_read(user_id, notif.id)
        
        return notifications
    
    def mark_as_read(self, user_id, notification_ids):
        read_service.mark_as_read(user_id, notification_ids)
```

**When asked about failure modes (Strong):**
> "If Kafka is down, the event source would retry with exponential backoff. If the push to a device times out, we don't block—we just log it and the user will see it in their queue next time they open the app. If the notification service crashes, we've already written to Kafka, so restarting resumes processing from where we left off."

**When asked about latency (Strong):**
> "Real-time push to connected clients happens in < 100ms (Kafka → consumer → push service). Offline users get notifications from the queue when they reconnect. This satisfies the 1-second requirement: either they get it in real-time, or they'll see it when they check."

**When asked about scale (Strong):**
> "Each consumer process can handle thousands of events per second. We shard by user_id, so notifications for user_1 always go to the same partition. Adding more consumer instances scales linearly. Redis queue uses O(1) operations per user. Storage uses a database with notification_id as primary key, so lookups are fast."

---

### Side-by-Side Comparison

| Aspect | Weak | Strong |
|--------|------|--------|
| **Clarifications** | None; jumped to design | Asked about scale, consistency, offline behavior |
| **Architecture** | Monolithic, no queuing | Distributed: event → pub/sub → consumer → storage + delivery |
| **Scaling** | Falls apart at scale | Designed for millions/second |
| **Failure modes** | Unaddressed | Discussed gracefully degradation |
| **Real-time** | Synchronous; blocks | Asynchronous; fire-and-forget |
| **Offline** | No handling | Queue provides catch-up |
| **Deduplication** | Missing | Event ID prevents duplicates |
| **Code depth** | Shallow | Deep on critical paths |
| **Tradeoff discussion** | Missing | Explained each architectural choice |

**If weak candidate is asked for follow-up:**
> "Now we need to batch notifications. How does your system change?"
> 
> "Um... (long pause) I'd need to add a batcher layer..."

**If strong candidate is asked for follow-up:**
> "Good question. I'd add a Notification Aggregator that groups events by type for the same user. Instead of 'You got 50 likes', we'd send 'You got 50 likes on this post'. The aggregator runs on a background job every 5 minutes, or immediately if hitting a threshold. It still uses the same pipeline, just with aggregation logic in the consumer."

---

## 7.9 How to Recover If Stuck

Interviewers expect you to get stuck. What matters is how you recover with maturity and problem-solving.

### Pattern Recognition Triggers

When you feel stuck, recognize these patterns:

**Pattern 1: Too many special cases**
- If your code has 5+ if-else branches for different scenarios
- **Trigger:** "This suggests a pattern I might be missing"
- **Recovery:** "Let me step back. These cases seem to share an interface. Could I use Strategy pattern here?"

**Pattern 2: Circular dependencies**
- Class A needs B, Class B needs A
- **Trigger:** "This won't work; I have a circular dependency"
- **Recovery:** Introduce a mediator or decouple via messaging

**Pattern 3: God object (does everything)**
- Class is huge, does 5+ things
- **Trigger:** "This class has too many responsibilities"
- **Recovery:** Extract concerns into separate classes

**Pattern 4: No clear contract between objects**
- Objects access each other's internals
- **Trigger:** "This is fragile; too much coupling"
- **Recovery:** Define clean interfaces, hide implementation

### "When in Doubt, Strategy Pattern" and Other Heuristics

**When designed shows multiple algorithms/behaviors for the same concept:**
```python
# Strategy pattern (when doubt arises)
class PricingStrategy(ABC):
    @abstractmethod
    def compute_price(self, base_price): pass

class RegularPricing(PricingStrategy): ...
class BulkPricing(PricingStrategy): ...
class SeasonalPricing(PricingStrategy): ...
```

**When objects have state that needs different behavior:**
```python
# State pattern
class OrderState(ABC):
    @abstractmethod
    def process(self, order): pass

class PendingState(OrderState): ...
class ShippedState(OrderState): ...
```

**When you need to avoid hard-coding dependencies:**
```python
# Dependency injection
class OrderService:
    def __init__(self, payment_service, shipping_service):
        self.payment = payment_service  # Injected, not hardcoded
        self.shipping = shipping_service
```

### How to Buy Time Constructively

When stuck:

**Option 1: Acknowledge and pivot**
> "I see an issue with concurrency here that I want to think through. Let me skip this for now and focus on the happy path. Once the core logic is solid, I can layer in thread-safety."

**Option 2: Simplify to clarify**
> "Let me implement the simplest version first to make sure I understand the requirements. Then I'll add error handling and optimization."

**Option 3: Ask the interviewer**
> "I'm debating between two approaches here: [A] and [B]. What's more important to you in this design—[property of A] or [property of B]?"

These aren't signs of weakness; they signal strategic thinking.

### When to Pivot Your Design

**Red flags that mean you should pivot:**
- Your implementation has fundamental conflicts (e.g., can't satisfy two requirements simultaneously)
- A follow-up question reveals your entire approach is wrong
- The interviewer says "that won't work because..." 

**How to pivot gracefully:**
> "I see the issue. That approach conflicts with [constraint]. Let me start over with [new approach] that addresses this."

**Don't pivot when:**
- You're just feeling uncertain (push through)
- The interviewer makes a minor suggestion (acknowledge, move on)
- You're not sure if it's right (clarify first)

### How to Acknowledge Limitations Gracefully

> "Given the 45-minute timeframe, I'm prioritizing core logic. In a production implementation, I'd add [list of concerns]: error handling, caching, metrics, graceful degradation. Right now, I want to show you the core design is sound."

This signals:
- ✅ You know what's important
- ✅ You're pragmatic about tradeoffs
- ✅ You have production experience

### Recovery Phrases That Show Maturity

**When you realize a flaw:**
> "Wait, I see an issue. If [scenario], then [problem]. Let me adjust."

**When the interviewer pushes back:**
> "That's a fair point. I didn't consider [concern]. Let me think how to address it."

**When you're unsure:**
> "I'm not immediately certain about [aspect]. Let me think out loud and see where it takes me."

**When you need clarification:**
> "Before I go further, I want to make sure I'm solving the right problem. [Question]?"

**When you've hit a wall:**
> "I'm stuck on [specific concern]. Rather than spin my wheels, let me note it and move forward. I can revisit if we have time."

---

## 7.10 Discussing Tradeoffs Properly

Tradeoff discussion is where interviewers differentiate senior from mid-level candidates.

### Framework for Presenting Tradeoffs

**Template:**
> "Given [constraint / requirement], I chose [approach] because [benefit], accepting [downside]. The alternative [other approach] would give us [benefit] but at the cost of [downside]. Both are valid, but I prioritize [value] in this context."

**Example:**
> "Given our need for sub-second latency, I chose an in-memory cache (Redis) because it provides O(1) lookups. The downside is we only cache hot data and lose data on restarts. The alternative is a key-value store like DynamoDB, which is persistent and scalable, but slightly slower (~10ms). For our latency requirement, Redis is the better choice."

### Real Tradeoff Examples in LLD Context

#### Consistency vs Availability

**Scenario:** User marks notification as read.

> "Option A: Synchronous update. We update the database immediately, ensuring strong consistency. If the database is slow, the user waits. Option B: Asynchronous update. We return success immediately, queue the update, and eventually update the database. The user has fast feedback, but briefly sees stale read state.
>
> I'll choose Option B (asynchronous) with a local optimistic update. We assume the backend update succeeds, and roll back if needed. This gives users fast feedback (better UX) while maintaining consistency eventually. The tradeoff is we need rollback logic for rare failures."

#### Simplicity vs Flexibility

**Scenario:** Event delivery.

> "Option A: In-process queue. Events are stored in a Python list in memory. Simple to implement, but no persistence if the service crashes. Option B: Kafka. Events are persisted, replicated across brokers, supports replay. But it's heavyweight and adds operational complexity.
>
> I choose Option B (Kafka) because notifications are critical—losing them is worse than operational complexity. We have the scale to justify it (millions of users). This is a case where complexity is worth paying for reliability."

#### Time to Market vs Architectural Purity

**Scenario:** User authentication in a new microservice.

> "Option A: Build our own auth service with custom token handling. More control, aligned with our architecture. Takes 3 weeks. Option B: Use OAuth2 provider (e.g., Auth0). Less control, introduces external dependency, but takes 2 days and is battle-tested.
>
> For a new product in a fast-moving environment, I choose Option B (external provider). We de-risk the critical path (user auth) by relying on proven infrastructure. Once the product is stable and we see scaling issues, we can invest in a custom solution if the ROI is there. This is biased for action."

### How to Avoid "It Depends" Without Substance

**Weak:**
> **Interviewer:** "Would you use a relational database or NoSQL?"
> **You:** "It depends on the use case."
> **Interviewer:** "Okay... [pause, no value provided]"

**Strong:**
> "I'd start with a relational database (PostgreSQL) because our data has structure (users, orders, transactions) and relationships are central. Relations provide ACID guarantees and strong consistency, which matter for financial transactions. If we scaled to billions of rows or had highly unstructured data, I'd reconsider NoSQL. But for most systems at most scales, relations are the safe default."

**The difference:** You're providing reasoning, not deferring.

### The Depth Interviewers Expect When You Say "Tradeoff"

Weak: "It's a tradeoff between X and Y."
Better: "It's a tradeoff between X and Y. X is better in [scenario], Y is better in [scenario]."
Best: "It's a tradeoff between X and Y. X gives [benefit] at [cost]. Y gives [benefit] at [cost]. Given [constraint], I chose X. Here's how I'd measure if the choice was right [metric]. If that metric changes, I'd revisit."

### Template for Tradeoff Discussion

Use this in interviews:

> **Given [constraint],**
> **I chose [approach]**
> because [reason specific to constraint],
> **accepting [downside]**
> as the cost.
> 
> **The alternative [approach2]**
> would give us [benefit of approach2],
> but requires [downside of approach2].
> 
> **I'd revisit this decision if [condition]:**
> [situation that would make alternative better]

**Example:**
> Given our need to handle 10k requests/second with <100ms latency, I chose to cache user preferences in Redis because relational database round trips take ~10-15ms, and we need speed. Accepting that we lose the cache on restarts and live with eventual consistency if preferences change.
>
> The alternative is to query the database each time, which is consistent but slower (50-100ms latency). It would give us strong consistency.
>
> I'd revisit if: (1) our latency requirement became < 50ms (cache becomes mandatory), or (2) preference changes became more frequent than 1/minute (consistency became critical). Right now, neither is true, so cache is the right choice.

---

## Section 7 Summary Blocks

### ELI10 Summary — Simple explanation of interview strategy

Think of an LLD interview like designing a city:

1. **Get Requirements:** Before building, understand what matters (population, traffic patterns, industries)
2. **Start Simple:** Sketch basic zones (residential, commercial, industrial)
3. **Design with Care:** Detail critical areas (city center, transport network)
4. **Plan for Growth:** Ensure adding new districts doesn't require tearing down what exists
5. **Talk Your Thinking:** Explain why you chose each design, not just what you built
6. **Handle Mistakes:** If you realize a flaw, fix it and move on
7. **Know Your Constraints:** If you're building for 1 million people vs 10 million, everything changes

That's an LLD interview: understand, simplify, detail, extend, communicate, adapt, and respect constraints.

### Interview Perspective — What Interviewers Actually Evaluate

Interviewers are not grading on:
- Whether your code compiles on the first try
- Whether you remembered the exact name of a design pattern
- Whether you solved it the way they would

They ARE grading on:
- **Problem decomposition:** Can you break a complex system into manageable pieces?
- **Decision-making:** Do you make choices or waffle? Can you defend them?
- **Communication:** Can you explain your thinking? Do you stay interruptible?
- **Pragmatism:** Do you over-engineer or under-engineer?
- **Handling challenges:** When something doesn't work, do you panic or problem-solve?
- **Production thinking:** Do you think about failures, scale, operations?
- **AWS/Amazon thinking:** Do you align with Leadership Principles?

The best signal is an interviewer saying, "I could work with this person." That means your design is sound, your thinking is clear, and you're adaptable.

### Common Mistakes — 10+ Interview Strategy Mistakes

1. **Starting to code before understanding requirements**
   - You code fast, but build the wrong thing. Ask first.

2. **Creating a God class that does everything**
   - Shows inability to decompose. One class should do one job.

3. **Overusing design patterns**
   - Singleton + Factory + Strategy + Observer all in one system suggests overthinking.

4. **Not asking about scale or constraints**
   - Same design works for 100 users vs 1 million. Constraints matter.

5. **Defending your design instead of explaining it**
   - You're not right; the system needs to be right. Listen to feedback.

6. **Spending 20 minutes perfecting syntax**
   - You're wasting time. Get design across, bugs are secondary.

7. **Changing your mind at every interviewer suggestion**
   - Shows no conviction. You can disagree respectfully.

8. **Not thinking about concurrency/failures**
   - Real systems crash and are accessed by multiple threads.

9. **Staying silent when stuck**
   - Your interviewer can't help if they don't know what's wrong. Talk out loud.

10. **Finishing the design and then going silent**
    - You're done with your part. Invite feedback: "Does this make sense? Should I detail anything deeper?"

11. **Treating every question as a gotcha**
    - "Is the system real-time?" isn't a trap; it's a clarification. Answer and move on.

12. **Not mentioning operational concerns**
    - Monitoring, logging, failure recovery matter. Mention them, even if you don't implement.

13. **Designing the same way regardless of scale**
    - A system for 1k users is fundamentally different from 1M users. Adjust.

14. **Not leaving time for follow-ups**
    - Good interviews have 2-3 follow-up questions. If you're done at minute 35, you went deep but narrow.

15. **Assuming the interviewer knows what you're thinking**
    - Communicate explicitly. What seems obvious to you might be foggy to them.

### Mental Model — A Framework for Any LLD Interview

Use this before every interview:

**RADIO-COMM Framework:**

- **R (Requirements):** What are we building? What's in scope? What constraints exist?
- **A (API/Actions):** What operations does the system support? What can users do?
- **D (Data Model):** What entities exist? How do they relate?
- **I (Interface/Implementation):** What classes exist? How do they interact?
- **O (Optimization):** How do we scale, handle failures, extend?
- **C (Communication):** Am I explaining my thinking clearly?
- **O (Openness):** Am I listening to feedback and adapting?
- **M (Mistakes):** When something breaks, do I fix it maturely?
- **M (Metrics):** Do I know what "good" looks like for this system?

Before answering a follow-up:
1. Clarify what's being asked
2. Explain your approach
3. Acknowledge tradeoffs
4. Invite feedback

### Revision Checklist — 15-20 Self-Test Questions

Use these before big interviews:

**Design & Architecture**
- [ ] Can I decompose any problem into 5+ classes without a "Manager" class?
- [ ] Can I name each class and explain its single responsibility in one sentence?
- [ ] Do I know what tradeoffs I'm making for each major choice?
- [ ] Am I over-engineering, or just right?

**Communication**
- [ ] Can I explain my design to someone unfamiliar with the problem in 2 minutes?
- [ ] When I say "it's a tradeoff," can I explain both sides with substance?
- [ ] Can I gracefully acknowledge when an interviewer points out a flaw?
- [ ] Am I asking clarifying questions early, or assuming?

**Code & Implementation**
- [ ] If I write code, is it clean, readable, and works correctly?
- [ ] Do I mention edge cases, or wait to be asked?
- [ ] Can I explain any piece of code I wrote when asked?

**Pragmatism & Scope**
- [ ] Do I know what to prioritize in 45 minutes?
- [ ] Can I articulate what I'd do with more time?
- [ ] Am I biased for action (make decisions) or indecisive (waffle)?

**Production Thinking**
- [ ] Have I mentioned failures, monitoring, or scale challenges?
- [ ] Would my design work when things break?
- [ ] Does my design scale to the requirements?

**Handling Adversity**
- [ ] What do I do if my entire design is wrong mid-interview?
- [ ] How do I respond if the interviewer disagrees?
- [ ] What do I do if I'm stuck on a technical detail?

**Amazon-Specific**
- [ ] Do I show Ownership (think about edge cases)?
- [ ] Do I Dive Deep (implement a component fully)?
- [ ] Do I have Bias for Action (make decisions)?
- [ ] Do I Insist on Highest Standards (clean design)?
- [ ] Do I Have Backbone; Disagree and Commit (defend decisions respectfully)?

Before each mock interview, score yourself on each. Weak areas become practice points.

---

← [LLD Problems Overview](06-lld-problems/00-overview.md) | Next: Appendix →
