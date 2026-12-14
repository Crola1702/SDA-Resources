# Diagrams: study guide


The guide follows the arc of the video: a teammate's five questions and a cost model, two ways that fail, the rule "one diagram, one question", the five diagram types drawn element by element, diagram guidelines, and diagrams as code with Mermaid.

## 1. The problem and the cost model

A new teammate joins and asks five questions about our account system:

1. What things exist, and how are they related?
2. Who calls whom during a password reset?
3. What states can an account be in?
4. How is the data stored?
5. What happens step by step at login?

> **cost = how much the reader must scan to answer one question.**

**Idea one: a wall of text.** It answers every question, slowly: to find who calls whom, the reader must read every sentence and draw the picture in their head.

**Idea two: one diagram with everything.** Classes, calls, states, tables and steps on one canvas: **49 elements**. Whatever the question, the reader scans all 49.

![One diagram with everything: 49 elements to scan](images/01-everything.png)

## 2. One diagram, one question

| Question | Diagram |
|---|---|
| What exists, how is it related? | Class diagram (object diagram for one snapshot) |
| Who calls whom, in what order? | Sequence diagram |
| What states can one thing be in? | State diagram (state machine) |
| How is the data stored? | Entity relationship (ER) diagram |
| What are the steps and decisions? | Flowchart (or UML activity diagram) |

Structure: class, object and ER diagrams. Behavior: sequence, state and flowchart.

![The rule: one diagram, one question](images/02-one-question.png)

## 3. Class and object diagrams

A **class diagram** draws each class as a box with three compartments: name, attributes, operations. Lines between classes are **associations**; the numbers at the ends are **multiplicities**: one `User` has any number (`*`) of `Session`s and zero or one (`0..1`) `ResetToken`.

Other UML relationships worth knowing (not drawn in the video): generalization (inheritance, a hollow triangle), realization (implements an interface, dashed line with a hollow triangle), aggregation (hollow diamond), composition (filled diamond) and dependency (dashed arrow).

![Class diagram](images/03-class.png)

An **object diagram** is a snapshot of real instances at one moment, with their values. Names are underlined and written `object : Class`. Here `alice : User` is logged in on two devices (`s1`, `s2`).

![Object diagram](images/04-object.png)

## 4. Sequence diagrams

Participants sit in a row at the top; time flows down their dashed **lifelines**; each arrow is a **message**. Solid arrows are calls; dashed arrows are replies or asynchronous messages. The password reset:

1. User to App: forgot password (email)
2. App to AuthService: createResetToken(email)
3. AuthService to Mailer: sendLink(token)
4. Mailer to User: email with the reset link (asynchronous)
5. User to App: new password + token
6. App to AuthService: resetPassword(token, pw)
7. AuthService to App: ok (reply)

UML also has activation bars (when a participant is busy) and combined fragments such as `alt` (if/else), `opt` and `loop`; Mermaid supports them too.

![Sequence diagram: password reset](images/05-sequence.png)

## 5. State diagrams

States are rounded boxes, the filled dot is the initial state, and arrows are **transitions** labeled with the event that causes them:

- Unverified, on "verify email", becomes Active
- Active, on "3rd failed login", becomes Locked
- Locked, on "reset password", becomes Active
- Active, on "close account", becomes Closed

The video replays real events through the same transition table the code uses: verify email (Active), failed login (Active, 1 failure), failed login (Active, 2 failures), failed login (third failure: Locked), reset password (Active). Failed logins that do not change the state are not drawn as transitions here; UML would show them as a self-transition with a guard such as `[failures < 3]`.

![State diagram with the current state highlighted](images/06-state.png)

## 6. ER diagrams

Entities are tables with their columns; **PK** marks the primary key and **FK** a foreign key. Crow's foot marks show cardinality at each end of a relationship:

| Mark | Meaning |
|---|---|
| two bars | exactly one |
| circle + bar | zero or one |
| bar + crow's foot | one or many |
| circle + crow's foot | zero or many |

A `USER` has zero or many `SESSION`s and zero or one `RESET_TOKEN`; each session and token belongs to exactly one user.

![ER diagram with crow's foot notation](images/07-er.png)

## 7. Flowcharts

Rounded boxes start and end the flow, rectangles are steps, diamonds are decisions with labeled exits (yes/no). The login flow: enter email and password; if the password is correct, issue a session; otherwise count the failure; on the third failure lock the account, otherwise loop back. Note the overlap with the state diagram: the flowchart shows the *steps*, the state diagram shows *where the account ends up*.

![Flowchart: login](images/08-flowchart.png)

## 8. Diagram guidelines and standards

A checklist for any diagram:

- **Titles:** on every element (and on the diagram itself).
- **Lines:** arrows with one clear meaning; for example solid for synchronous and dashed for asynchronous communication.
- **Shapes:** one shape per kind of thing, used consistently.
- **Labels:** on every element and every line.
- **Color:** to distinguish things, never the only signal (think of color-blind readers and grey printers).
- **Keys:** a legend that explains every shape, line and color.

Common standards are **UML**, **C4** (context, container, component, code) and **ArchiMate**, and recommends low-fidelity sketches early on.

![Diagram guidelines](images/09-guidelines.png)

## 9. Real world: diagrams as code with Mermaid

Diagrams in a drawing tool rot: nobody updates them when the code changes. **Mermaid** describes diagrams as text, so they live in the repository next to the code and change in the same pull requests. GitHub (and GitLab) render ` ```mermaid ` blocks in Markdown files. The state diagram from the video, generated from the transition table:

```mermaid
stateDiagram-v2
    [*] --> Unverified
    Unverified --> Active : verify email
    Active --> Locked : 3rd failed login
    Locked --> Active : reset password
    Active --> Closed : close account
```

Mermaid diagram types include flowchart, sequence, class, state, entity relationship, user journey, gantt, pie, quadrant, requirement, git graph, C4 (experimental), mindmap, timeline and more (check the Mermaid documentation for the current list).

Back to the cost model: the everything diagram makes every reader scan 49 elements; each focused diagram in this lesson has between 5 and 18, all of them about the question asked.

![Diagrams as code with Mermaid](images/10-mermaid.png)

## Self-check

1. For each of the five diagram types, write one question it answers well and one it answers badly.
2. What is the difference between a class diagram and an object diagram?
3. In a sequence diagram, what do solid and dashed arrows mean? How would you show "if the token expired, return an error"?
4. Add a "suspended by an admin" state to the account. Which transitions does it need? Write the Mermaid text.
5. Read the crow's foot marks: what does circle plus crow's foot mean at the `SESSION` end?
6. When would you choose a flowchart over a state diagram for the login logic?
7. Check one diagram from your project against the six guidelines. What is missing?
