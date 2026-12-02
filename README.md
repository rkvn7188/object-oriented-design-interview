# Object Oriented Design Interview: How the 45–60 Minute Round Works, How It's Scored, and Which Problems to Practice (With a Study Plan and a Prep Platform Comparison)

The object oriented design interview, usually called the low-level design (LLD) round, hands you a short prompt like "design a parking lot" and gives you 45–60 minutes to model it as classes. Where a system design round covers servers, databases, and scale, this round covers the code inside one service: which classes exist, what each one is responsible for, how they interact, and how easily the design absorbs change. It's common at Amazon, Microsoft, Uber, and Bloomberg, plus many mid-size companies, and it increasingly appears in senior loops alongside the system design round.

This guide walks through how the round is structured, how interviewers actually score it, the SOLID and design-pattern knowledge they expect, the problems worth practicing, the mistakes that fail otherwise strong candidates, and how the main prep platforms compare.

> **Quick verdict:** most engineers prepping for a specific loop want one subscription that covers an LLD course plus everything else in their loop. AlgoMonster's Pro plan includes a dedicated **Low-Level Design** course alongside its algorithm pattern courses, company question banks, and AI coding interviews, billed monthly, quarterly, or yearly with a lifetime option on the same page. A free $0 tier lets you sample the teaching style first. 👉 [See all Pro content and billing options on AlgoMonster's plans page](https://algo.monster/subscribe?fpr=li69)

## AlgoMonster plans at a glance

Checked against AlgoMonster's own subscribe page (last verified November 2026). Prices in dollars are shown on the page itself and can change, so confirm the current figure before checkout.

| Plan | What's included | Billing | Best for | Link |
| --- | --- | --- | --- | --- |
| Free | Free lessons, limited AI Assistant usage, community support | $0 | Sampling the pattern-first teaching style before paying | [Start with the free tier](https://algo.monster/subscribe?fpr=li69) |
| Pro | Core algorithm patterns, **Low-Level Design**, Company Question Banks, AI Coding Interviews, Foundation, LLM Fundamentals, Agentic Workflows, plus free updates to that content | Monthly, quarterly, or yearly | Interview prep on a deadline, one subscription for the whole loop | [View Pro subscription options](https://algo.monster/subscribe?fpr=li69) |
| Lifetime | Same Pro content, one-time payment | One-time | Engineers expecting multiple loops or job changes over years | [Check the lifetime option](https://algo.monster/subscribe?fpr=li69) |

One verified limitation worth knowing before you buy: specialized courses developed with external partners, such as Quant SWE Interview Prep, are sold separately from Pro. If you're interviewing for quant roles, factor that into the total cost.

## How the round works: a 45–60 minute breakdown

A typical OOD round runs 45 to 60 minutes. You get a short prompt and are expected to clarify scope, identify the main objects, define their relationships, write class definitions and method signatures (sometimes working code for the core flow), and explain how the design handles change such as a new vehicle type or pricing rule.

A widely used time allocation, from Codemia's OOD interview guide:

| Step | Time | What to produce |
| --- | --- | --- |
| Requirements | 5 min | Core use cases, plus what's explicitly out of scope |
| Core objects | 5 min | Candidate classes drawn from the nouns in the requirements |
| Responsibilities & relationships | 10 min | What each class owns and does; a simple class diagram |
| Key flows | 10 min | The main use cases walked through as method calls between objects |
| Code | 15 min | Interfaces, classes, and core methods in your language |
| Extension | 5 min | How the design handles one or two likely changes |

The fastest way to get your first class list is the noun/verb method. Take the prompt sentence "a driver parks a vehicle in a spot and receives a ticket; on exit, they pay a fee based on duration." The nouns (driver, vehicle, spot, ticket, fee) are your candidate classes; the verbs (park, pay, exit) point to the methods. A community template credited with a Google offer adds a relationship pass on top: mark is-a and has-a links, and note cardinalities like one-to-one, one-to-many, and many-to-many (a Customer has one ShoppingCart; the cart holds many Items).

One ambiguity to resolve in the first five minutes: the same problem name can belong to two different rounds. "Design a parking lot" in a system design round is about services, storage, and scale; in an OOD round it's about the ParkingLot, Level, Spot, Ticket, and pricing strategy classes. Ask the interviewer which one they want before you sketch anything.

Older prep material (a 2021 GeeksforGeeks walkthrough, for example) emphasizes use case diagrams and activity diagrams before the class diagram. That flow still works, but modern rounds weight code more heavily, so keep the diagramming light and save time for the implementation step.

## How interviewers score it (and what changes at senior level)

ByteByteGo's OOD interview course lists six scoring dimensions: **Product Sense** (translating a real-world need into software with user-centered decisions), **Systems Thinking** (breaking the system into components and defining how they collaborate), **Decision Making** (anticipating future needs without over-engineering), **Code Quality**, **OOP Knowledge** (SOLID and design patterns), and **Communication**. Note their comment on code quality: modern OOD questions emphasize writing code, not just drawing diagrams.

The round also feeds into level calibration. OOD interviews, together with system design and behavioral rounds, help companies decide a candidate's level, and doing well here often sets intermediate and senior engineers apart.

The senior bar shifts in three specific directions:

- **Concurrency and state management.** Senior clarification questions almost always include "are we concerned about latency or concurrency?" and "does state need to be persisted?" A booking problem where two users can grab the last seat at once is a senior-level trap, and ignoring it reads as a mid-level answer.
- **Extensibility under unknown requirements.** One engineer writing about his Apple loop described being asked to design a distributed, multi-vendor rate limiter, and said his design collapsed about six minutes in because he couldn't explain how to add a new rule or swap the storage layer without rewriting large chunks of the system. His framing of the mindset gap: a junior asks how to make the feature work; a senior asks how to design a system that handles requirements he hasn't thought of yet.
- **Testability.** As one senior-level prep guide puts it, senior engineers are expected to design for testability. A class that depends on a concrete database client is harder to unit test than one that depends on an interface you can mock.

## OOD vs algorithm interviews: four differences that change how you answer

Algorithm rounds and OOD rounds reward different behavior, per ByteByteGo's breakdown:

1. **Quality over speed.** Algorithm rounds want the fastest correct solution with tight time and space bounds. OOD rounds value clean, maintainable software, and taking a bit longer is fine. Write intuitive names and well-organized code so your ideas explain themselves.
2. **Objects, not steps.** Algorithm rounds push you to pile logic into one function. OOD rounds ask what each object is, what it does, and how objects interact.
3. **Demonstrate OOP skill, not just the answer.** Encapsulation, inheritance, design patterns, and SOLID are part of what's being scored. Interviewers weigh your thinking process, not only the result.
4. **Design for extension, not short-term patches.** The pacing leaves room to discuss how the solution scales to future requirements. A good design adapts to updates with minimal rework.

## SOLID and the four pillars, with the examples interviewers expect

SOLID, the principle set from Robert C. Martin ("Uncle Bob"), shows up in every serious OOD rubric. Here's each principle with the concrete example interviewers tend to probe:

- **Single responsibility:** each class has one reason to change. A `ParkingLot` should not calculate fees. Similarly, an `OrderService` shouldn't also handle payments, emails, and inventory; split out `PaymentProcessor` and `NotificationService`.
- **Open/closed:** add new behavior by adding classes, not editing existing ones. A new pricing rule is a new `PricingStrategy`, not another `if` branch. Self-check: if adding an Electric Scooter vehicle type or Bitcoin payment forces you to modify the `ParkingLot` or `PaymentService` core, the design fails OCP.
- **Liskov substitution:** subclasses must work anywhere the parent does. If `Penguin extends Bird` breaks `fly()`, the hierarchy is wrong. Put positively: any function that accepts `Vehicle` must work fine when handed a `Car`.
- **Interface segregation:** small, focused interfaces beat one large one. The classic anti-pattern is an `IAdvancedVehicle` with `fly()`, `drive()`, and `swim()` that forces a `Car` to implement flying and swimming. The positive example is splitting a fat cache interface into `ICacheReader`, `ICacheWriter`, and `IAdministrativeCacheMonitor`.
- **Dependency inversion:** `BillingService` should depend on an `IBillingRepository` interface, with `PostgreSqlBillingRepository` as an interchangeable detail. In a unit test you mock the interface instead of touching a real database.
- **Composition over inheritance:** prefer "has a" to "is a" when behavior varies independently. A `Deck` should contain a collection of `Card`s rather than inherit from `CardCollection`.

The four pillars translate into specific tactics:

- **Encapsulation:** make attributes private or protected, and change state only through behavior-driven methods like `bookSpot()` or `processPayment()`. In a parking lot, `OccupiedSpotCount` stays private; you expose `getOccupiedCount()` and let `assignVehicle()` and `removeVehicle()` handle the increments. Marking `+` / `-` / `#` for public, private, and protected on your UML sketch is a cheap way to show this awareness.
- **Abstraction:** when designing a rate limiter, talk about an `ICacheStorage` interface with `get()` and `set()` rather than naming `RedisClient`. Swapping Redis for Memcached later touches nothing above the interface.
- **Polymorphism:** an `IRateCalculator` interface with `CarRateCalculator`, `TruckRateCalculator`, and `MotorcycleRateCalculator` implementations lets the payment flow ignore which concrete calculator it holds.

## The eight patterns that cover most OOD prompts

You don't need all 23 GoF patterns memorized. Codemia's guide identifies a shortlist that covers the common prompts:

| Pattern | Typical use in interviews |
| --- | --- |
| Strategy | Pricing rules, payment methods, move validation |
| State | Vending machines, elevators, order lifecycles, traffic lights |
| Observer | Notifications, event subscriptions, UI updates |
| Factory | Creating vehicles, pieces, or accounts by type |
| Singleton | A single parking lot or logger instance (use sparingly, and say why) |
| Command | Undo/redo in a text editor; queued operations |
| Decorator | Adding toppings to a coffee order; layering features |
| Composite | File systems, nested menus, shape groups |

Factory, Strategy, and Observer are essentially formal expressions of SOLID and the four pillars, which makes them good conversation anchors in senior rounds. One discipline rule: use a pattern when it solves a problem you can name. Naming patterns without a reason reads as memorized.

If you want to see how a structured course sequences this material, 👉 [the Low-Level Design course inside AlgoMonster Pro](https://algo.monster/subscribe?fpr=li69) covers design principles and patterns before moving into interview problems, following the same pattern-first format the platform uses for its algorithm content.

## Problems to practice, by difficulty

Codemia's OOD problem bank sorts the canon into three tiers:

- **Easy** (one or two central ideas): **Parking Lot** (spot types, tickets, a pricing strategy; the classic first problem) and **Logger** (levels, sinks, chain of responsibility).
- **Medium:** **ATM** (state machine, card authentication, cash dispensing).
- **Advanced:** **LRU Cache** (hash table plus doubly linked list, often with a requirement for runnable code).

Beyond that tier list, the problems most often named across prep guides are **Vending Machine**, **Elevator System** (good for practicing complex logic), **Tic-Tac-Toe** and **Online Chess** (good for abstraction), **Unix/Linux File Search**, and a **Trello/Kanban board** as a constraint exercise. Each prompt stresses a different muscle: Parking Lot models a real-world system, Elevator tests intricate state logic, File Search tests abstraction.

## Five mistakes that fail otherwise strong candidates

Codemia's list of the most common failures:

- Starting to code before the requirements are agreed.
- God classes: one `System` or `Manager` class that does everything.
- Inheritance everywhere, building deep hierarchies where composition would be simpler.
- Patterns applied for their own sake.
- Ignoring concurrency in booking problems, such as two users booking the last seat at the same time.

Two self-checks go beyond that list and catch problems the list doesn't. First, after finishing any problem, write down the two most likely requirement changes and verify your design absorbs them without edits to existing classes. Second, for every class you drew, ask how you would write its unit test. If a class is hard to test, you've almost certainly violated dependency inversion or single responsibility somewhere, and finding that in practice beats finding it in the interview.

## A four-step study plan

A schedule that fits the format of the round:

1. **Review principles and patterns in a day or two.** Handwrite a tiny Strategy, State, and Observer example in your interview language.
2. **Do the easy problems at one per day under a 45-minute timer,** focusing on clean responsibilities rather than volume.
3. **Move to medium and hard problems,** applying the two-change self-check above to each one.
4. **Write real code for the core flow on at least half the problems.** Many OOD rounds expect compilable code, not just a diagram. This is the single biggest gap between people who read about OOD and people who pass it.

Round out the plan with communication practice: OOD rounds score how you explain decisions, so talk through your design out loud while coding, with a friend in a mock interview or by recording yourself. If you want the timer drills and problem bank set up for you, 👉 [compare AlgoMonster's monthly and yearly Pro plans](https://algo.monster/subscribe?fpr=li69) to see which billing period matches your interview timeline.

## How the main prep platforms compare

Four platforms get named repeatedly for this round. Verified facts only, since none of the competitor pricing was confirmable at time of writing:

- **AlgoMonster** takes a pattern-first approach with written, notebook-style lessons (its homepage FAQ explains the team considers videos suboptimal for learning algorithms). Verified as of November 2026: 500+ lessons across 6 courses with 1,000+ illustrations, an inline IDE with AI assistance for practicing on the lesson page, a company-specific question bank under Pro, a free $0 tier, and a Pro subscription (monthly, quarterly, or yearly) plus a lifetime option. The Low-Level Design course ships inside Pro, so one subscription covers both an algorithm-heavy loop and the OOD round.
- **ByteByteGo** publishes a dedicated OOD Interview course structured as a book: a framework chapter, a complete end-to-end walkthrough, SOLID and pattern coverage, then case study problems including Parking Lot and Vending Machine. All included code is executable.
- **Codemia** runs an OOD problem bank where you submit designs and get scored against checkpoints, organized into the easy/medium/advanced tiers above.
- **Educative** offers "Grokking the Low Level Design Interview using OOD principles," and Hello Interview hosts community discussion pages for prompts like Online Chess Platform.

The practical distinction: ByteByteGo and Educative are read-first resources, Codemia is a scoring-driven practice bank, and AlgoMonster bundles the LLD material into a broader pattern-based prep platform with interactive practice built in.

## FAQ

**Is a class diagram enough, or do I need working code?**
Increasingly, working code. Modern OOD rounds emphasize code quality as a scored dimension, and multiple current guides report that many rounds expect compilable code for the core flow, which is why the study plan above puts real code on at least half your practice problems.

**Is this round only for senior candidates?**
No. It's common at Amazon, Microsoft, Uber, Bloomberg, and many mid-size companies at mid-level too, but it increasingly appears in senior loops alongside system design, and senior expectations are higher: concurrency, state persistence, and testability come up almost automatically.

**How is the OOD round different from the system design round?**
System design covers servers, databases, and scale across services. OOD covers the classes inside one service. The same prompt ("design a parking lot") can appear in either, so confirm which round you're in during the first minute.

## Which prep path fits you

- If your loop has both algorithm and OOD rounds and you want one subscription covering patterns, an LLD course, company question banks, and AI practice, AlgoMonster Pro's subscription (monthly, quarterly, or yearly) is the direct fit; sample the free tier first if you're unsure, and pick lifetime only if you expect to prep across multiple loops or job changes over the years.
- If you want a deep, book-style treatment of OOD specifically, with executable code to study, ByteByteGo's OOD Interview course is the closest match.
- If you want many problems with scored feedback on your submitted designs, Codemia's bank is built for that.

Before clicking buy on any of them, confirm two things: which companies are on your loop (their OOD weighting varies), and how many weeks you actually have, since that decides whether a monthly subscription or a longer billing period costs less overall. 👉 [Open AlgoMonster's plans page to check current Pro and lifetime pricing](https://algo.monster/subscribe?fpr=li69)
