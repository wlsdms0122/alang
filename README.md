# ALang

> A concept-oriented language for shaping AI reasoning

---

## What is ALang?

**ALang** is a domain-specific language based on **Concept-Oriented Programming (COP)**. It provides a declared reasoning structure that shapes how AI systems approach cognitive tasks.

> In ALang, every construct exists to shape reasoning, not to enforce execution.

ALang is not a programming language. It is a **reasoning specification language**—a way to declare what cognitive steps should be traversed, making omissions and deviations observable rather than silent.

---

## Purpose

ALang exists to make reasoning structure explicit.

When humans communicate with AI, they rely on implicit assumptions about how reasoning should proceed—what should be considered, in what order, and under which constraints. Natural language is effective at expressing intent, but poor at revealing the conceptual structure behind that intent.

As a result, AI systems may:

- Skip assumed reasoning steps
- Collapse multiple concepts into a single interpretation
- Apply hidden priorities or defaults without visibility

These failures are not always incorrect—but they are unobservable.

ALang addresses this gap by providing a way to declare reasoning structure directly:

- Thinking verbs make cognitive actions explicit
- Concept nouns introduce named conceptual entities into the reasoning space
- Anchors expose reference points and intermediate judgments
- Resolutions surface dimensions that would otherwise remain implicit

The goal of ALang is not to control or enforce AI behavior, but to make reasoning paths inspectable.

By separating what to think about from what output to produce, ALang allows humans and AI systems to share a clearer conceptual frame—where omissions, deviations, and alternative reasoning paths can be identified, compared, and discussed.

---

## Identity

ALang occupies a unique position: it is neither a programming language that controls execution, nor a prompt template that suggests behavior. It is a **structural declaration layer** that sits between human intent and AI reasoning—making the conceptual frame explicit without dictating outcomes.

Where natural language leaves reasoning implicit, ALang makes it visible. Where execution languages demand compliance, ALang invites inspection.

---

## Core Philosophy

| Principle | Description |
|-----------|-------------|
| **Declarations, not commands** | All constructs declare intended reasoning, not required behavior |
| **Observable, not enforced** | Omissions are not errors—they are visible incompleteness |
| **Structure over outcome** | The goal is explicit reasoning paths, not guaranteed results |
| **Separation of concerns** | "Complete reasoning" and "correct output" are distinct evaluations |

ALang does not enforce that an AI will follow every declared step. It ensures that deviations and omissions become **observable**—enabling comparison, debugging, and accountability across reasoning paths.

---

## Concept-Oriented Programming (COP)

**Concept-Oriented Programming (COP)** is the paradigm underlying ALang. COP is grounded in the philosophy that programs describe **concepts**, not execution procedures.

In COP, expressions introduce **intent and constraints** rather than commanding behavior. Meaning derives from the combination of **structure and context**, not runtime semantics. This means code expresses "what to think about" rather than "what to do."

COP treats the reasoning process itself as a first-class citizen. It tracks **cognitive paths**—which concepts were considered, which judgments were made, and which contexts were applied—making all of these explicit and inspectable.

---

## Evaluation Model

ALang evaluates **reasoning completeness**, not output correctness.

The central question is: **Was the declared reasoning structure coherently traversed?**

| Criterion | Question |
|-----------|----------|
| **Consideration** | Were all declared thinking steps addressed? |
| **Consistency** | Was the reasoning flow internally coherent? |
| **Coverage** | Were the specified dimensions engaged? |
| **Visibility** | Are omissions or deviations identifiable? |

What evaluation does NOT ask:
- Was the output optimal?
- Was every declaration strictly obeyed?
- Did the AI use every resolved dimension?

A response that traverses all declared steps but reaches an unexpected conclusion is **valid**.
A response that skips declared steps without acknowledgment is **incomplete**—and that incompleteness is now **observable**.

This enables:
- Comparison of reasoning paths across different models
- Identification of systematic omissions
- Accountability in AI decision-making

---

## Design Goals

| Goal | Description |
|------|-------------|
| No runtime | ALang is interpreted, not executed |
| Model-agnostic | Not dependent on any specific AI model |
| Minimal syntax | Low learning overhead |
| Natural integration | Works alongside natural language prompts |

---

# Language Reference

## Core Elements

| Element | Syntax | Purpose |
|---------|--------|---------|
| Thinking Verb | `Analyze(...)` | Declares a cognitive action |
| Concept Noun | `Task.new(...)` | Introduces a conceptual entity |
| Anchor | `&name` | Names a reference point for reasoning |
| Meta Declaration | `@meta` | Defines global reasoning constraints |

---

## Thinking Verbs

Thinking verbs declare **cognitive actions**, not control flow.

```alang
Analyze(...)   # Examine and break down
Review(...)    # Evaluate against criteria
Decide(...)    # Make a judgment
Apply(...)     # Use in context
Validate(...)  # Check consistency
```

There is no fixed list. Users define verbs that match their reasoning needs.

---

## Concept Nouns

Concept nouns introduce **conceptual entities** into the reasoning space.

```alang
Task.new(type="analysis")
User.new(role="admin")
Context.new(domain="finance")
Input.new(type="source_code")
```

Concept nouns are named conceptual entities that AI recognizes and reasons about within the declared structure.

---

## Anchors

Anchors are prefixed with `&`. They name reference points in the reasoning space.

```alang
&analysis = Analyze(&text)
&decision = Decide(based_on=&analysis)
```

Both declaration and reference use the `&` prefix.

### Binding (`=`)

The `=` operator binds the **outcome** of a thinking verb to an anchor.

```alang
&result = Analyze(&data)
```

Binding names a judgment outcome for later reference.

### Resolution (`->`)

The resolution operator `->` declares how an anchor **may be interpreted or decomposed**.

```alang
&result = Analyze(&text -> (&topic, &sentiment))
```

1. `&text` is viewed through the dimensions `topic` and `sentiment`
2. `Analyze` uses this resolved view as input
3. The outcome is bound to `&result`
4. The resolved dimensions may or may not appear explicitly in the output

| Property | Description |
|----------|-------------|
| Applies to anchors | Resolution describes anchor interpretation, not verb behavior |
| Does not create results | Resolution expands the reasoning space; binding captures results |
| Declared, not required | Unused resolutions are observable, not errors |
| Expands, not constrains | Resolution surfaces dimensions to consider, not limits |

### Multiple Parameters

```alang
Analyze(
    &text -> (&topic, &sentiment),
    &context -> (&domain, &tone)
)
```

Each anchor carries its own resolution.

### Collection Decomposition

```alang
Apply(&items -> &item) {
    Review(&item)
}
```

- `&item` is a resolved view of `&items`
- No implicit variables or hidden state

---

## Meta Declarations

Meta declarations define constraints that apply globally to reasoning.

```alang
@meta
  Prioritize accuracy over speed
  Avoid speculation without evidence
```

Targeted meta declarations apply to specific constructs:

```alang
@meta Apply
  External operations should be minimized
```

---

## Examples

### Text Analysis

```alang
@meta
  Prioritize evidence-based reasoning

&text = Input.new(type="article")

&analysis = Analyze(&text -> (&claims, &evidence))
&assessment = Review(&analysis, criteria="logical_consistency")
&conclusion = Decide(based_on=&assessment)

Summarize(&conclusion)
```

### Multi-item Processing

```alang
&documents = Input.new(type="document_list")

Apply(&documents -> &doc) {
    &summary = Analyze(&doc -> (&main_points, &context))
    Validate(&summary, against=&doc)
}

Decide(based_on=&documents)
```

---

## License

This document and the ALang language specification are distributed under the MIT License.
