# Sprint 3: from business model to architectural decision

## 1. Why transform?
Automation reduces work in an existing process. Digitalization makes digital records and workflows integral to operating it. Transformation changes how a business creates or captures value. Replacing a clerk’s calculator with Excel is automation; enabling a bank to acquire and serve customers without a branch visit can change the business model. An online form followed by the same queue is not yet the final outcome.

Work backwards from a business goal: compare current and target business models, compare current and target architecture, then plan the changes. Business Model Canvas connects customers, value, channels and relationships with partners, resources, activities, revenue and costs. Adding a channel without considering costs or partner obligations is an incomplete strategy.

## 2. Current and target business
A capability is **what** the organization can do (price a deposit). A process is **how** it currently does it (obtain a risk estimate, calculate in Excel, email the branch). An organizational chart shows **who** does it. A value stream follows the customer outcome across teams, from discovering an offer through funding a deposit. Map capabilities to stages before deciding that a missing tool or a department deserves investment. TOGAF provides an enterprise architecture framework; SAFe uses value streams to align delivery work.

## 3. Current and target IT
Business architecture sets direction; information architecture defines data meaning and ownership; application architecture describes system responsibilities and interfaces; technology architecture supplies the runtime. An IT landscape matrix crosses organizational units with capabilities and records supporting applications. It exposes duplication and manual work. An integration diagram instead traces who exchanges what, in which direction and by what mechanism. An email and spreadsheet can be a critical integration even though neither is an API.

ERP integrates internal resources and operations; CRM supports customer relationships and sales; BPM models or executes processes; MDM governs shared authoritative data; BI analyzes data for decisions. Classify by responsibility rather than vendor: a bank can use only the call-center features of a CRM platform.

## 4. Planning strategic change
A roadmap orders milestones, dependencies and time horizons. A project has a bounded result, budget and finish; a product has an owner who improves outcomes throughout its life. The bank can deliver a six-month project while treating deposits as an ongoing product. Customer development investigates the need; a customer journey map locates friction; an MVP tests whether the proposed value is real. For this bank, keep a human approval step in the MVP and measure abandonment before investing in full automation.

Distinguish investment measures (return, payback, discounted value), business outcomes (conversion, operating cost), and product behavior (DAU/WAU/MAU, revenue per user or paying user, customer lifetime value). Use comparable cohorts and periods. A rise in applications may just lengthen the manual queue: compare funded deposits and time to open as well.

## 5. Requirements and use cases
A stakeholder matrix distinguishes influence from interest; a vendor may seldom attend meetings yet still control a critical release. Use interviews and walkthroughs to surface constraints and reconcile expectations. Separate functional behavior from quality attributes and platform or organizational restrictions. FURPS+ groups functionality, usability, reliability, performance, supportability and constraints. A requirement is architecturally significant when changing it would materially change the solution: the bank’s overloaded Oracle database matters more than a button label. Replace vague targets with testable scenarios and distinguish proposed thresholds from commitments.

A use case identifies actor, goal, trigger, main success flow and meaningful exceptions. Trace an expired SMS code, a changed rate or a repeat delivery, not just the successful path. Process diagrams such as BPMN can complement these scenarios when responsibilities cross teams.

## 6. Decisions and change control
An architecture vision describes direction; an ADR records context, a decision, alternatives and consequences. A decision log preserves that history as constraints change. A Y-statement summarizes: in this context, facing this concern, we choose X rather than Y to achieve this quality, accepting this cost. C4 context, container and component diagrams answer different questions: who interacts with the system, what runs separately, and how one container is organized internally.

Design thinking uses empathy, synthesis, ideation, prototypes, testing and storytelling to refine an idea with stakeholders. A persuasive presentation is not a test: walk a scenario through the design. Manage change by identifying it, documenting it, assessing impact, obtaining authorization and monitoring delivery. Predictive planning anticipates changes, reactive planning responds to surprises, and a repeatable change process prevents a stakeholder request from silently expanding the MVP. For example, partner file delivery needs an owner, a stale-data policy and acceptance criteria before adding it to the roadmap.
