# ALang

> A concept-oriented language that structures AI reasoning to prevent step omission

**ALang** is an experimental language based on the **Concept-Oriented Programming (COP)** paradigm. It provides a structured conceptual framework that prevents AI systems from skipping reasoning steps.

---

## Quick Start

```alang
@meta
  Prioritize accuracy
  Avoid unfounded speculation

&code = Input.new(type="source_code")

&security = Analyze(&code, aspect="security")
&performance = Analyze(&code, aspect="performance")
&decision = Decide(based_on=[&security, &performance])

Summarize(&decision)
```

When using the above ALang code with an LLM prompt:
- **Analyze** must be performed twice (security, performance)
- **Decide** must be based on both analysis results
- **No step may be omitted**

---

## Why ALang?

### The Problem

LLMs operate on probability-based mechanisms, leading to the following issues:

| Problem | Description |
|---------|-------------|
| **Omission** | Skipping important steps deemed "obvious" |
| **Variability** | Producing different results for identical inputs |
| **Boundary Ambiguity** | Unclear distinction between explanation and execution |

### Example

Consider the following natural language prompt:

```
Review this code, check for security vulnerabilities,
analyze for performance issues, and provide your final opinion.
```

LLMs commonly:
- Perform security review but **skip performance analysis**
- Ignore order and **present final opinion first**
- **Fail to connect** each step's reasoning to previous analyses

### Solution

ALang makes omission detectable by **explicitly structuring reasoning steps**.

| ALang is NOT | ALang IS |
|--------------|----------|
| An execution language | A reasoning flow specification language |
| A workflow engine | An omission prevention language |
| A rule enforcement DSL | A human-AI cognitive gap minimization language |

---

## Concept-Oriented Programming (COP)

ALang proposes a new paradigm called **Concept-Oriented Programming (COP)**.

### Definition

Concept-Oriented Programming is a paradigm where:

- Programs describe **concepts**, not execution
- Expressions introduce **intent and constraints**, not behavior
- Meaning is derived from **structure + context**, not runtime semantics

### Paradigm Comparison

| Paradigm | Primary Concern |
|----------|-----------------|
| Imperative | How to execute |
| Functional | How to transform |
| Object-Oriented | How to encapsulate |
| **Concept-Oriented (COP)** | **How to judge** |

While traditional paradigms describe **computer behavior**, COP describes **the structure of reasoning**. ALang code is not executed—it provides a **conceptual map** that AI systems should reference when reasoning.

### Design Goals

| Goal | Description |
|------|-------------|
| No runtime dependency | ALang operates without an interpreter or compiler |
| Model-agnostic interpretation | Not dependent on any specific AI model |
| Minimal syntax | Minimizes learning overhead |
| Maximal conceptual stability | Expressions must be clear and consistent |
| Natural-language-first semantics | Understandable by humans and AI, not just machines |

### Non-Goals

What ALang is **NOT**:

- **Code execution**: ALang is not executed. It is interpreted.
- **Programming language replacement**: Does not compete with existing languages.
- **Deterministic output enforcement**: Does not eliminate AI creativity.
- **AI reasoning elimination**: Structures reasoning, does not replace it.

---

## Core Concepts

ALang consists of four elements:

| Element | Role | Example |
|---------|------|---------|
| **Thinking Verbs** | Specify reasoning actions | `Analyze()`, `Decide()` |
| **Concept Nouns** | Introduce conceptual entities | `Task.new()`, `User.new()` |
| **Judgment Anchors** | Reference points for judgment results | `&result`, `&decision` |
| **Meta Declarations** | Evaluated reasoning guidelines | `@meta Prioritize accuracy` |

### Thinking Verbs

Explicitly instruct the AI to **perform specific reasoning**.

```alang
Decide(...)    # Make a judgment
Analyze(...)   # Perform analysis
Review(...)    # Conduct review
Validate(...)  # Perform validation
```

Standard verbs are not enforced. Users can freely define their own.

### Concept Nouns

Introduce **conceptual entities** into the judgment space.

```alang
Task.new(type="analysis")
User.new(role="admin")
Context.new(domain="finance")
```

### Judgment Anchors

Reference points for **judgment results**. Use the `&` prefix.

```alang
# Declaration
&result = Analyze(data)

# Reference
Decide(&result)
Validate(&result.output)
```

Both declaration and reference use the `&` prefix.

### Meta Declarations

Elevate natural language descriptions to **evaluated constraints**.

```alang
@meta
  Prioritize accuracy
  Avoid unnecessary speculation

@meta Act
  External system call, should be minimized
```

---

## Syntax

### Basic Syntax

```alang
# Meta declaration
@meta
  [natural language constraint]

# Concept noun creation
&name = ConceptNoun.new(property="value")

# Thinking verb invocation
ThinkingVerb(argument)

# Store result in judgment anchor
&anchor = ThinkingVerb(argument)

# Reference judgment anchor
AnotherVerb(&anchor)
```

### Control Flow

ALang has no control constructs like `if`, `for`, `while`. All flow is expressed through **thinking verbs**.

```alang
# Conditional reasoning
&condition = Evaluate(criteria)
Branch(&condition,
  then=Act(&task),
  else=Skip(&task)
)

# Iterative reasoning
&items = Collect(targets)
Iterate(&items, action=Validate)
```

---

## Usage Guide

### Recommended Writing Order

1. **Meta declarations**: Define global constraints
2. **Concept introduction**: Create necessary concept nouns
3. **Reasoning structure**: Define flow with thinking verbs
4. **Natural language request**: Add additional explanation if needed

### Using with Natural Language

ALang is designed to be used **alongside** natural language, not to replace it.

```alang
@meta
  Prioritize user data security

&user = User.new(role="customer")
&request = Request.new(type="data_export")

Validate(&user.permissions)
Analyze(&request.scope)
&approval = Decide(allow=&user.permitted)

Based on the above analysis, determine whether to approve the data export request.
```

### Practical Patterns

**Sequential Reasoning**
```alang
&step1 = Analyze(input)
&step2 = Process(&step1)
&step3 = Validate(&step2)
```

**Conditional Reasoning**
```alang
&condition = Evaluate(criteria)
&result = Branch(&condition,
  then=Act(&task),
  else=Skip(&task)
)
```

**Iterative Reasoning**
```alang
&items = Collect(targets)
Iterate(&items, action=Validate)
```

---

## Comparison with Other Approaches

| Approach | Characteristics | Difference from ALang |
|----------|-----------------|----------------------|
| Chain-of-Thought | Induces intermediate reasoning steps | Natural language based, no structural enforcement |
| Tree-of-Thoughts | Branching exploration reasoning | Focused on search strategy, no omission prevention |
| ReAct | Reasoning-action alternation | Execution-based; ALang is non-executable |

**ALang's distinction**: Focuses on **whether reasoning was performed**, not reasoning quality.

---

## Interpretation Model

ALang is not executed—it is **interpreted**. When an AI system processes ALang, it follows this process:

```
1. Collect
   - Gather all concept nouns
   - Gather all meta declarations (constraints)

2. Apply
   - Apply collected constraints globally
   - Identify relationships between concepts

3. Interpret
   - Interpret expressions within that conceptual space
   - Follow the order and dependencies of thinking verbs
```

This process is not **compilation** or **execution**. It is a **cognitive framing** process where the AI structures its reasoning within the given conceptual context.

### Interpretation Characteristics

| Characteristic | Description |
|----------------|-------------|
| Non-deterministic | The same ALang code may be interpreted differently based on context |
| Context-dependent | Constraints and concepts determine the scope of interpretation |
| Collaborative | AI and humans construct meaning together |

---

## Evaluation Model

ALang evaluates based on **whether reasoning was performed**, not result quality.

### Evaluation Criteria

| Criterion | Question |
|-----------|----------|
| **Presence** | Were all thinking verbs performed? |
| **Order** | Were they performed in the specified order? |
| **Dependency** | Were dependencies respected? |

### Evaluation Example

```alang
&a = Analyze(input)
&d = Decide(&a)
&r = Act(&d)
```

- **Presence**: Were Analyze, Decide, and Act all performed?
- **Order**: Was the order Analyze → Decide → Act?
- **Dependency**: Did Decide use `&a` and Act use `&d`?

---

## Roadmap

### Current Limitations

- ALang specifies reasoning structure but cannot technically enforce AI compliance
- Automated evaluation tools not yet developed
- LLM ALang interpretation capability may vary by model

### Future Plans

- [ ] Develop automated ALang compliance verification tools
- [ ] Conduct comparative experiments across various LLMs
- [ ] Build domain-specific pattern libraries

---

## Glossary

| Term | Definition |
|------|------------|
| **Thinking** | Individual cognitive acts such as analysis, comparison, validation |
| **Judgment** | The comprehensive result of multiple thinking acts |
| **Omission** | Not performing a specified thinking step |
| **COP** | Concept-Oriented Programming |
| **Interpretation** | The process of transforming ALang code into conceptual context |
| **Concept Space** | The scope of reasoning defined by constraints and concepts |

---

## License

MIT License
