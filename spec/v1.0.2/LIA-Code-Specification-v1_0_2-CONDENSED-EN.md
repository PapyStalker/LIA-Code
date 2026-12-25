# LIA-Code v1.0.2: Formal Specification (Condensed)

This specification is purely formal: it defines the language (lexicon, grammar, semantics) and its execution layer (the Manifest). It is the English translation of the condensed version, for an AI compiler, of the LIA-Code v1.0.2 specification of December 24, 2026, which is authoritative.

© 2025-2026 Luc Chevry. Specification published under the CC BY-NC 4.0 license. Commercial use: subject to the agreement of Luc Chevry.

> **Translator's note (English translation).** This text is a translation. **The French text of v1.0.2 is authoritative** (Zenodo, DOI 10.5281/zenodo.25608804); in case of a discrepancy, it prevails. The language itself is not translated: keywords, reserved names, names of Constructs and outcomes, identifiers of the examples and nonterminals of the grammar stay in French, so that every Book is written in one and the same LIA-Code, whatever the language of its reader. Only the comments, the free descriptions and the quoted statements of the examples are in English. In the forms given in the prose, `Name`, `Book`, `Chapter`, `Paragraph` and similar words stand for names that the writer chooses.
>
> | In the language | Meaning | In the language | Meaning |
> |---|---|---|---|
> | `Tenu` | Held | `Pour`, `Contre` | For, Against |
> | `Refute` | Refuted | `Dedans`, `Dehors` | Inside, Outside |
> | `Incertain` | Uncertain (11: both sides hold) | `Detail`, `Portee` | Detail, Reach |
> | `NonEtabli` | Not established (00) | `Critere`, `Critere_Dehors` | Criterion, opposable criterion |
> | `Pari` | Wager | `CriteresAcceptation` | Acceptance criteria |
> | `PariTenu`, `PariRefute`, `PariNonEtabli` | Wager held, refuted, not established | `Enonce` | Statement |
> | `Comparaison`, `SiTenu` | Comparison, If held | `Interne_…` | Internal paragraph |
> | `Globales` | Globals | `Maillage` | Meshing |
> | `intention`, `contextes`, `domaines` | Intention, Contexts, Domains | `texte` (type) | text |
>
> **Reading the verdicts.** The verdicts are to be read intuitionistically. “Held” (`Tenu`) means that the statement has been constructed, not that it is “true” in the classical sense. “Not held” and “not established” mean that nothing has been constructed; they never mean “false”. “Refuted” means that a refutation has itself been constructed. “Absurdity” is the case in which proof and refutation are both held (11).
>
> The seven Intentions are `Analytique` (Analytical), `Technique` (Technical), `Curieux` (Curious), `Equilibre` (Balanced), `Imaginatif` (Imaginative), `Prospectif` (Prospective) and `Delirium`.
>
> In `Check("$Pari tient @CriteresAcceptation")`, `tient` means “holds” (the statement holds under the criterion): the compiler writes this sentence in this form, and it is kept as is. In the lists of Roles, DG and DSI are the French titles for chief executive (Directeur Général) and chief information officer (Directeur des Systèmes d'Information).

## 1. Purpose and Scope

**Logical framework.** LIA-Code is built on intuitionistic logic. A statement is held only if it is constructed; what is not constructed is not established, never false; a refutation is itself a construction, written from the point of view of the other actor.

LIA-Code has no excluded middle, no double negation elimination, no proof by contradiction, and no NOT operator. When the proof and the refutation hold together, the reasoning reaches absurdity and draws nothing from it: this is Surprise. Every explanation in this specification stays within this framework; every rule that follows is to be read within it.

LIA-Code is a **non-commutative** algebra of reasoning, designed to orchestrate reasoning processes, whether human, artificial or hybrid, in a minimal and composable formalism.

**What LIA-Code is:** An algebra of primitives that formalizes how a line of reasoning is structured, corrects itself, branches out and converges toward an action.

**Non-commutativity:** the order of a reasoning matters: `A >> B` is not `B >> A`, because what comes out of A is what B examines. The Flow `>>` is its guarantor (§6.2); the Sync `*` (§7.2) and the Singularity `!` (§3.1) are the other sources of order.

**What LIA-Code is not:** An imperative programming language. It does not manipulate data in the classical sense. It orchestrates *intentions*.

**Fundamental property:** Every LIA-Code program is a manifest: it carries its code, its documentation, its traceability and its identity all at once.

---

## 1bis. Declared Version and Conversion

**Nature of v1.0.2.** v1.0.2 corrects the ambiguities of v1.0.1 and simplifies the writing of the Manifest. It does not change the meaning of any Book written in v1.0.1: a Book that declares `lia: "1.0.1"` keeps its notations and its meaning (non-retroactivity).

**One version per manifest.** A manifest declares **a single** version. It covers the pair language + organization of LIA-Composer. The version changes if either of the two changes, including when only the internal organization of LIA-Composer changes. The compiler applies the semantics of the declared version (non-retroactivity).

**`lia:` key.** The declared version is written `lia: "1.0.2"`. The `version:` key remains the version of the manifest itself. `lia` is a reserved key: a non-string value is rejected (§4.1, §4.7).

**Book without `lia:`.** The `lia:` key is **mandatory**: a Book without `lia:` is a **compile-time error**, because its meaning must not change when the current version changes. LIA-Composer writes the `lia:` key when the Book is saved, which freezes its version. Already in v1.0.1, a Book without `lia:` was rejected; the rule stays the same.

A fragment without a manifest (a pipeline alone, allowed by the `programme` production) is not a manifest and is not concerned by the `lia:` key.

**v1.0.1 Book.** A Book that declares `lia: "1.0.1"` is judged by the rules of v1.0.1. The new notations of v1.0.2 are **refused** in it. The compiler merely adds **warnings** for the v1.0.2 guardrails (§4.7, §5.11): they point out what the conversion will correct and do not change the validity of the Book.

**Withdrawn notations.** In a `lia: "1.0.2"` Book, a notation that v1.0.2 withdraws is a **compile-time error** when it could change the meaning (long or bare call of a Construct, statement written in the header of an instance, Sync `}[op]`, form `[Constructs.Guess.X]` of an instance); the compiler suggests the v1.0.2 notation. A redundant notation without ambiguity (header of a reasoning chapter standing alone, `[Maitre]`) is only a **warning**.

**Conversion v1.0.1 → v1.0.2.** A Book moves from v1.0.1 to v1.0.2 through the converter (“Update to Last Version” in LIA-Composer), never through a silent change of meaning. The conversion is explicit and produces a new Book. A v1.0.0 manifest enters only as a source of the converter, explicitly designated.

**What changes with `lia:`.**

| Notation or rule | `lia: "1.0.1"` | `lia: "1.0.2"` |
|---|---|---|
| Book without the `lia:` key | rejected | compile-time error, as in v1.0.1 |
| New notations: chapters without `Main.`, `[Workers]` in lines, `[Constructs]` written once and instances `[Guess.X]`, call of a Construct by its short name, `{Tri}( statements : outcomes )`, Sync `} op`, Rotate `@(-1+2)`, named routing on the outcome of a Construct, `export:` in an instance header, assigned pipe, `Maillage` line, `[Tool]` chapter | refused | allowed |
| Reasoning chapter named `Guess`, `Within` or `Dunn` | allowed | error |
| Reasoning chapter written as a header standing alone | allowed | warning |
| Long call of a Construct; Sync `}[op]` | allowed | error |
| Instance written `[Constructs.Guess.X]` | v1.0.1 form | error; write `[Guess.X]` |
| Check exit `Digg(@P)` or `Fly(@P)`, outside a Construct | Call, then continuation | Goto (§5.7) |
| `order :` line in `[Metrics]` | allowed | warning, ignored |
| `[Main.X]` header | v1.0.1 form | read as `[X]`, warning |
| Reducer written after a primitive `@I` | allowed | error |
| Negative bound in `range[…]` | refused | allowed |
| Variable assigned several times | warning, the Book remains valid | allowed (§5.11) |
| Constant assigned twice in one execution | error | error |
| Guardrails: name declared twice in its scope, local of another Paragraph read by its full name, Global written without `export:` in a Construct, `export:` outside a Construct, assignment in `[Pipeline]`, threshold that is not a Constant, Fork branch that writes a Global or a WORM outside a Construct, branches that propose the same Global under an operator that does not return its type, Construct criterion that reads anything other than a Constant | warning | error |
| Exits of a Construct | Gotos; the step written after the call is the Fallback of the 00 | the outcome executes inside the instance, implicit Return; the step written after the call is the continuation of the outcomes with no slot, a slot that carries a label is a Goto (§10bis) |
| Check exit to a Worker | Call, then `>> Continuation` or `! >> @Continuation` | Goto, then end of the frame; `W ! >> @Suite` is still allowed (§5.7) |
| Jumps into or out of an instance, ambiguous short label, Long Jump to a label that is not the start of a Paragraph | v1.0.1 rules | errors (§5.7) |
| Global of a child Book with the same name as a Global of the parent, non-identical declaration | v1.0.1 rule | error (§5.11) |

**Immutable Zone.** The Immutable Zone is the repository space where a validated and tested Manifest is written once and for all: it can be read, and called by its `@`, but never modified or erased. Each deposit in it is sealed by its hash, like a Phoenix block, so that any modification would show.

To change a Manifest of the Zone is to deposit a new one, produced by its conversion (§5.9); the old one remains. A document, such as this specification, enters it only on Yoda's explicit order.

**Text field of declarations.** The text field of a declaration (description of a Constant in `[Constraints]`) is free text: the strict ASCII rule targets identifiers (§4.6), not this field, and `Σ` is allowed in it. The converter leaves `Σ[` in the text field and flags it for review, as in strings and comments, instead of rewriting it.

Example (minimal v1.0.2 manifest):

```lia
Code(Ex_Cle_Lia) {
    version: "0.1.0",
    lia: "1.0.2",
    intention: Technique
}

[Workers]
    W0 : Routeur
    A : Attention

[Pipeline]
    W0 >> A
```

Counter-example (compile-time error: the `lia:` key is missing; LIA-Composer would write `lia: "1.0.2"` in it):

```lia
Code(Ex_Sans_Lia) {
    version: "0.1.0",
    intention: Technique
}

[Workers]
    W0 : Routeur
    A : Attention

[Pipeline]
    W0 >> A
```

---

## 2. Founding Principles

**P0. Principle Zero:** “AI does not think in place of the human. It MAGNIFIES their reasoning.” This principle stands above all the others (0 > 1 > 2 > 3 > 4 > 5 > 6). There is no cognitive delegation, there is amplification. The idea always belongs to the human. The formalization is the product of the collaboration.

**P1. Economy:** The lexicon of primitives suffices to express any composable reasoning process. No additional element is admitted without proof that the existing elements cannot express it.

**P2. Human/Machine Duality:** Each primitive is readable by a human (intuitive semantics) AND executable by a machine (defined operational semantics).

**P3. Fractality:** A Globule contains Globules. The DCIA pattern applies at every scale. Self-similarity is structural, not metaphorical.

**P4. Thermal correction:** Every divergent process has an intrinsic mechanism of correction (Digg) or reframing (Reframe). Divergence is not a failure, it is a signal.

**P5. Interoperability:** The `.lia` manifest is an inter-LLM protocol. It circulates between Globules and between LLMs. The specialization of each Globule is encoded in the manifest.

**P6. Chain of Manifests (CoM):** Every chain of reasoning is a persistent CoM. A LIA-Code pipeline IS a CoM. The reasoning becomes an auditable, replayable, signed artifact. Each step produces an intermediate manifest that inherits the context and enriches it.

---

## 2bis. Cross-Cutting Doctrine

Three cross-cutting principles govern the consolidation decisions. They remain **pure language**.

**Replayability.** The manifest is **self-sufficient and replayable** by any competent Writer, human or AI, who has this specification, and not only by the Author of the Manifest. The writer's memory is not a proof. This is the foundation of the “**declare rather than infer**” decisions (positional targeting, mask bounds, declared axis, enumerated verbs).

**Anti-flat-earthism.** An **obvious** output is not a coherent output: a coherent output is one that has **survived the perturbation** of both axes (Stay criterion, §10bis.3). The language magnifies the writer's choice; it is reality that decides (P0).

**Triple publication.** This specification is **pure language**. The implementation architecture lives in **separate documents** and never appears here.

**Doctrine.**

- **No implicit control.** No primitive carries implicit control. Every doubt and every capture is written.
- **Spec and compiler.** The spec carries the observable properties; the compiler carries the mechanisms. The following belong to the **compiler**, outside the lexicon and outside P1: stacks and transactions; labels and Jumps; the authorization given to the AI to write paragraphs of a child manifest; resolution of label paths; implicit labels at the opening of each `{ }` grouping. References: §15bis.
- **Readability.** Readability by a human comes before everything. Digg and Fly are written out in full (§4.2).
- **EDM.** `OnFinalize` and all the `On…` belong to **EDM** (Event Driven Manifest, asynchronous); see §15.
- **Logic and budget.** The logic is intuitionistic (§1, §11.3). When the proof and the constructed refutation hold together (11), the reasoning reaches absurdity; from absurdity (11), the reasoning draws nothing: this is **Surprise**, which relaunches (`{Within}`, `{Dunn}`) or stops (`{Guess}`, execution error). The thermal budget D1 is **shared** among all the entries (§5.6).
- **Hidden complexity, formal Linear form.** The Composer's internal complexity is hidden from the writer: section prefixes (`Main.`, chapter), long paths and full names of locals remain internal to the Composer, the compiler and the trace; the writer writes the short form. No step of the Linear form is hidden: no Construct without a complete Linear form (§10bis.0).
- **Replayability, P0.** Everything follows from a manifest, which also contains the messages sent by the AI. The verdicts are retrievable.
- **PUID.** The PUID remains an attribute outside the lexicon. Count of primitives: **25** (§3.7).
- **Frustration.** Frustration is the engine of Learning and Change (Evolution): the lack precedes the tool.

---

## 3. Complete Lexicon

LIA-Code consists of **25 elements**: 22 symbols organized in 4 families + 3 structural elements.

### 3.1 Composition Verbs (10)

| # | Verb | Symbol | Semantics |
|---|-------|---------|------------|
| 1 | **Flow** | `>>` | Forward propagation. The normal sequential flow of the pipeline. |
| 2 | **Digg** | `<< D<0` | Introspection. Going back with a gain in rigor. D = thermal delta (negative = cooling). |
| 3 | **Fly** | `<< D>0` | Extraspection. Going back with a gain in creativity. D = thermal delta (positive = heating). |
| 4 | **Reframe** | `@N` | Pure **sequential** recursion. Feedback: the output of round k enriches the input of round k+1 (Output(k)→Input(k+1)). **Without accumulation**, a single final output (converged result). Cardinality ×1, no parametric axis. D=0. |
| 5 | **Rotate** | `@I`, `@(-n+n)` or `@(+n-n)` | Rotation in 3D MENTAL SPACE. Changes the temperature of intention. Intention axis (depth). `@I` = Mad Scientist mode (Delirium). `@(-n+n)` and `@(+n-n)` = parametric rotation over the Intention spectrum; the order written is the order of traversal: `@(-n+n)` detail first, `@(+n-n)` the high-level view first (R5b, §5.2). |
| 6 | **Turn** | `@C(C1 : C2 : ...)` | PLANAR rotation (2D). Changes the perspective within a contextual plane. Context axis (horizontal). Example: `@C(Infrastructure:Tresorerie:Strategie)`. Contexts declared in the `Code()` manifest. |
| 7 | **Fork** | `\|{` | Asynchronous branching. Opens N parallel branches in a forked scope. `\|{` opens, `:` separates, `}` closes. |
| 8 | **Sync** | `}` or `} op` | Convergence. Closing a forked scope merges the results. Optional operator, written bare after `}`. Bare `}` = implicit union for Worker branches; with label branches, a Fork without a Sync operator is a routing (Goto, §5.7). |
| 9 | **Intent-Force** | `@!N` | Locking onto a target intention. Forces exactly 1 branch at Intention N, unit cost, guaranteed result. |
| 10 | **Singularity** | `!` | Inflection point. Moment of emergence, rupture, bifurcation. Semantic equivalent of `gravity:1.0` applied locally. |

**Geometric distinction Turn / Rotate:** ORTHOGONAL. Turn stays in the contextual plane (2D, Context axis). Rotate goes out into depth (3D, Intention axis). Their composition explores a volume: N perspectives × M intentions.

**Distinction Intent-Force / Rotate:** the two faces of the Intention axis. Rotate EXPLORES a spectrum (sweep over several points, proportional cost). Intent-Force LOCKS a single intention (1 point, unit cost).

**Forms of `@I`.** `@I` has three forms:
- bare `@I`: same Domain, same Context, Mad Scientist Intention (semantics R5, §5.2);
- `@I{C1 : … : Cn}`: same Domain;
- `@I{D1::C1 : … : Dn::Cn}`: qualified Domains.

A targeted form has from 1 to 8 targets. A single target is a simple jump, with neither Fork nor Sync. From 2 to 8 targets, the form is a Fork. What follows from an `@I` is handled in the calling frame. Grammar: `cibles_i`, `ref_contexte` (§4.2); checks: §4.7; reducible Construct: §10bis.12.

**`@` = destination.** `@` designates a **destination**, as in an email address: `@I` is the Mad Scientist destination.

`@` is read the same way in `@N`, `@C`, `@!N`, `@(-n+n)`: a destination.

**Labels and variables.** A label is written without quotation marks: `@Paragraph`, `@Chapter.Paragraph`, `@Book::Chapter.Paragraph` (§4.2, §5.7). `$` marks a variable: `$tau`, `$Pari` (§4.5, §4.6). `@` remains the destination, `$` the value.

**Sync operator:** the operator written after `}` specifies the merge strategy. It reuses the 4 composition operators (#16-#19), written **bare**: `} +` union, `} -` intersection, `} *` selection (Globule A required), `} /` difference. `}` without a modifier = implicit union, for Worker branches; a Fork whose branches are labels and that has no Sync operator is a routing: each branch is a Goto (§5.7).

**Verb[op], universal composition:** the operators `[+][-][*][/]` apply to the **6 composable verbs** (§4.3): **Digg, Fly, Reframe, Rotate, Turn, Fork**. 6 verbs × 4 operators = 24 combinations, a composition of what exists, zero new primitives. The semantics of the operator is invariant whatever the verb.

**Writing the operator.** A single rule: the operator is written **bare after `}` or `)`** (`} +`, `@C(A : B) -`, `@I{C1 : C2} +`), and **in brackets after a name or a number** (`Digg[+]`, `W@[-]`, `Sigma[-]`). The v1.0.1 notation `}[op]` is withdrawn (§1bis).

**Exclusion class (the 4 non-composables).** Four verbs do **not** accept `[op]`: **Flow** (connector, pipe); **Sync** (already carries its operator at the closing); **Intent-Force** (single result, `[op]` vacant); **Singularity** (terminal unary `S→S`). **Criterion:** a verb does not accept `[op]` **iff** its symbol already carries a structural role, or its result multiplicity is fixed at 1.

**Nature of `!` (Singularity):** phase-transition marker in the pipeline. It signals that the reasoning has reached a point where the nature of the result changes qualitatively. Local `gravity:1.0` = maximal convergence.

**Typing of `!`.** `!` is a **retroactive unary operator**: `S → S`, **left operand mandatory**, it acts on what is **upstream** (gravity compression `1.0`). It is the **limit member of the shump- family** (a Shump whose amplitude tends toward total convergence).

Consequences: `A >> !` = `compression(A)` (the upstream is absorbed); `! >> B` **lets B through** (the downstream is not absorbed), which is why the example of §9.1c is valid. `!` **at the head of a pipeline** (with nothing upstream) = **compile-time error** (missing left operand).

This holds for every pipeline: at the head of `[Pipeline]`, of a Paragraph, of a Fork branch, of a block or of an assigned pipe. `!` always follows a step written on the same line: `A >> ! >> B` and `W1 ! >> @Suite` are allowed. Finally, there is **no** singularity-closing primitive `}!`: such a notation is the **composition** `} + >> !` (Sync union then Singularity), not a new element of the lexicon.

### 3.2 Control Verbs (5)

| # | Verb | Symbol | Semantics |
|---|-------|---------|------------|
| 11 | **Code** | `Code()` | Declares a Globule. Encapsulates an autonomous process with identity (PUID), Master Prompt and DCIA phase. The PUID is *produced by* `Code()`; it is an attribute of the performer, not an element of the lexicon (§5.1). |
| 12 | **Context** | `C(ctx)` | Sequential Context switch. `ctx` must be declared in the `Code()` manifest. |
| 13 | **Check** | `Check($V : @C : @S)`, `Check("text")` | Binary IfTrue: produces a **verdict** (held / not held). **Discrete** (`Check($V : @C : @S)`): compares a value with another, with a threshold, with a numeric or binary target; held, it branches to its exit; not held, execution continues at the next step. **Semantic** (`Check("text")`): calls on reasoning; it has no written exit; standing alone, it is an assertion: held, execution continues; not held, the pipeline that contains it stops. |
| 14 | **Compute** | `Compute` | Compiler command: check the syntax, compile. |
| 15 | **Go** | `Go` | Launches the execution. Transition from the conceptual world to the operational world. |

> v1.0.0 described Compute as “executes/compiles” and Go as “launches/deploys”. Compute is the compiler command (check the syntax, compile); Go launches the execution (R9, R10, §5.2).

**Check without a modifier.** `Check` accepts no modifier, by design: one modulates the producer of the verdict, never the verdict. `Check( $V : @Comparaison : @SiTenu ) << D<0` remains non-derivable. As the last step of the main pipeline, the grammar would read a final `<< D<0` as the constraint of the program (`constraint_clause`, §4.1): the static check refuses it after a Check (§4.7).

**Binary Check.** The Check is a binary IfTrue. It is either **discrete** or **semantic**.

- **Discrete Check**: `Check( $Variable : @Comparaison : @SiTenu )`. It is an IfTrue: held, it jumps; not held, it continues. It compares a value with another, with a threshold, with anything numeric or binary one wishes. In the Check, `:` separates the elements (variable, comparison, exit); in the call of a Construct, `:` separates the statements from the outcomes and `,` separates the statements from one another and the slots from one another (§10bis.0). `@Comparaison` is the paragraph that carries the criterion.

  This criterion is written as a constraint of §11: the Worker that judges, then the written comparison, `Mesure << [$MemoryUsage > $MaxMemoryUsage]`; this form is recommended; a criterion paragraph reduced to a Worker alone is still allowed, with a warning.

  In an internal paragraph of an instance, this criterion reads the variable it compares; the rule for Construct criteria (a Constant or a text, GF5, §10bis.10) targets the criteria that judge the statements received at the call. Continuing when it is not held stays within the intuitionistic framework because the comparison is **decidable**: it bears on finite values, measured or declared (written numbers, durations, enumerations), for which “held” or “not held” can always be constructed; on exact reals, it would not be.

  This “decidable” is not the `Decidable` line of a Construct criterion, which says that the pair of criteria covers every assigned value; a missing measurement under a `Decidable` criterion gives 00, hence a RunTime Error (§5.2).
- **Semantic Check**: `Check("text")`. It calls on reasoning: it judges a statement (a sentence). The compiler reads the `$Name` and the `@Label` written in the text: an unknown name gives a warning. This is why it suits debate.

  It has no written exit: its expected output is “held”. Written alone, it is an **assertion**: held, execution continues at the next step; not held, the pipeline that contains it stops (R8: in a Fork branch, that branch alone). In a Fork of two Checks (`{Within}`, `{Dunn}`), it returns one bit.

**Missing value.** A **standalone** discrete Check whose compared variable `$V` has no value at Run raises a **RunTime Error**: it does not return “not held” and does not continue. In a `{Guess}` or a `{Within}`, a missing measurement stays **not held**, hence 00: this is the intuitionistic way of saying “we do not know” (§5.2, §10bis).

**Choice of Check.** A Check is **discrete** if it bears on a discrete variable (`int`, `float`, `duration`, `enum`); it is **semantic** if it bears on a text, on the validation of a hypothesis, on a reasoning: everything that is not discrete. One exception: in the default for the 11 of a `{Within}` (§10bis.15), the Check with an exit judges the statement on `Critere_Detail`, even if the statement is a text: held, it jumps to `Detail`; otherwise it continues to `Portee`, which means “detail not established” and asserts nothing.

**Exits.** If HELD, the Check goes to its exit: a label (branching, Goto) or an action. An exit that leads to a Construct goes through a Paragraph that writes the call (§10bis.0). An exit to a **Worker** (bare action `W2`, or Worker with a body `[Workers.X]`) is a **Goto**: the Worker returns its answer, then the current frame ends through the implicit Return; nothing resumes in the flow after the exit (§5.7).

Only exception: `W2 ! >> @Continuation`, where the Worker answers, then execution goes to the label written after `!`: the `!` is the Singularity (R5f), the continuation resumes on a compressed context; it is what allows the contraction of the Context and state transitions.

A `Digg(@P)` or `Fly(@P)` exit is a thermal jump (§10bis.14); outside a Construct, it is also a **Goto**: paragraph P is taken up again at a changed ΔT, and nothing resumes after the Check. Otherwise, exit not held: execution continues at the next step of the paragraph.

**Singularity after a Construct.** After the Call of a Construct, `! >> @Continuation` remains the Singularity: the continuation resumes on a compressed context. The Check skips the rest of the paragraph when the condition holds and lets the reasoning continue further on.

**A Check alone does not open a routing.** A multi-way routing never follows a Check alone: it follows `{Within}` (§10bis.15), `{Dunn}` (§10bis.13) or a **Fork of two Checks** (Established, Refuted) (§5.5). Routing: §5.5.

### 3.3 Composition Operators (5)

| # | Operator | Symbol | Semantics |
|---|-----------|---------|------------|
| 16 | **Union** | `+` | The best of both worlds. Combines two results, keeping everything. |
| 17 | **Intersection** | `-` | The certainties. What the two results have in common. |
| 18 | **Selection** | `*` | The best one wins. Exclusive choice. |
| 19 | **Difference** | `/` | The delta. What one of the results establishes and the other does not establish; what the other does not establish is recorded as not established, never as refuted. |
| 20 | **Priority** | `[]` | Grouping. Resolved with priority, like parentheses. |

### 3.3bis Relation Operators (2)

A new category, distinct from the composition operators. The composition operators (`+ - * /`) combine **outputs**: `S × S → S`. The relation operators **locate**: they return a **coordinate of the input domain** of a **Fork** whose **branches** are `B(1)..B(n)` (each a function `E→S`) and whose **declared input domain** is `E`, `(E→S)^n → E`, and are written **as a prefix** of the Fork.

This change of type is the foundation of their admission under P1 (proof in §7.5). `B(k)` and `E` are of **different sorts** (a function, its domain): a **coordinate** is an element of `E`, never a branch.

| # | Operator | Symbol | Semantics |
|---|-----------|---------|------------|
| 24 | **Divergence** | `~` | **Verb: Generalize.** Coordinate of E where the inter-branch divergence is **maximal** (argmax). Prefix of a Fork. `~` undulates = divergence. |
| 25 | **Convergence** | `^` | **Verb: Specify.** Coordinate of E where the inter-branch divergence is **minimal** (argmin), the anchor point. Prefix of a Fork. `^` points to the summit = convergence. |

> **Verbs of reasoning.** `^` is read **Specify**, `~` **Generalize**: verbs of *localization* (jump to the extremum of an axis), complementary to the *thermal* verbs Digg/Stay/Fly (continuous glide along Intention). Their object is the branching dimension of the Fork: “Specify Context” = `^ C |{ contexts }`, “Generalize Intention” = `~ I |{ intentions }`, “Specify Role” = `^ R |{ roles }`.
>
> Convergence = narrowing (Specify); divergence = widening (Generalize). These are the **verb names** of `^`/`~`, not new primitives (count unchanged: 25).

> **Primitive / Construct boundary.** `~`/`^` are **primitives** (#24/#25), defined **here and only here**. The Construct `{Doubt}` (CONSTRUCTS chapter, §10bis) **mobilizes** them to locate *where* one doubts, but neither **contains** nor **redefines** them: **no primitive migrates to the CONSTRUCTS chapter**. The reference §3.3bis → §10bis concerns only the *use* of `~`/`^` in relational doubt, never their definition.

> **Resulting types.**
> ```
> branches : B(1) ... B(n),  n >= 2,  each B(k) : E -> S
> ~/^  : (E->S)^n -> E         returns a coordinate of E
> Axiom O: no type common to E and to S
> ```

> **Reading the symbol `^`.** In an equation, before an axis and a Fork (`^ C |{ … }`), `^` is the Convergence operator. In a type signature (e.g. `(E→S)^n`), outside any equation, `^` is the usual exponent (n-ary product). This double reading is disambiguated by position, exactly like `[]` Priority vs `[Section]` Manifest header (§3.6).
>
> Two safeguards: (i) `^` is **not** an exclusive choice: the exclusive choice is Selection `*` (#18); (ii) a lexical analyzer must **never** treat `[^` as the start of a regex negated class: LIA-Code has no regex literal, and `^` is the Convergence token (mandatory parser test).

### 3.4 Precedence Rule (composition operators)

```
[]  >  /  >  *  >  -  >  +
```

Reading: Priority is resolved first, then Difference, Selection, Intersection, Union. One differentiates before choosing, chooses before seeking a consensus, seeks a consensus before aggregating.

**Constraint on `*`:** the Selection operator requires a phase A (Attention) Globule accessible in the scope. `*` without A = compiler error.

*The relation operators (`~`/`^`) do not take part in this precedence chain: they are placed **as a prefix of a Fork** (§7.5), not in a composition expression.*

### 3.5 Structural Elements (3)

| # | Element | Symbol | Semantics |
|---|---------|---------|------------|
| 21 | **Separator** | `:` | Separates the **elements** of a list or of a pair: `\|{}` branches, `@C()` Contexts, `[Doubt]` entries, elements of `Check`, meta fields, headers; in the call of a Construct, `:` separates the statements from the outcomes, and the comma separates the statements from one another and the slots from one another (§10bis.0). |
| 22 | **Fork** | `\|` | Prefixes a scope `{}` to activate parallelism. |
| 23 | **Scope** | `{}` | Delimits a scope. Alone = sequential grouping. Prefixed by `\|` = parallel branches. |

### 3.6 Delimiter Convention

| Symbol | Unique semantics | Contexts |
|---------|-------------------|-----------|
| `[]` | Priority / Evaluate first | Algebra `[A + B]`, constraints `[D<0 && $T<72h]`, Manifest headers `[Constraints]`, modifiers `Digg[+]`, `W@[-]` |
| `()` | Invocation / Parameterization | `Code()`, `Check($V : @C : @S)`, `C(ctx)`, `@C(Infrastructure:Tresorerie)` |
| `{}` | Composition / Scope | Sequential `{ W3 @I }`, parallel `\|{ A : B }` |

Each type of delimiter has a single semantic role everywhere in the language. The Manifest headers `[Section]` use `[]` in a distinct parsing context (INI format): there is no collision, the parser distinguishes the declarative mode (Manifest) from the expressive mode (equation).

### 3.7 Count

```
22 symbols     = 10 composition verbs + 5 control verbs
                 + 5 composition operators + 2 relation operators
 3 structural  = : + | + {}
25 elements    = complete vocabulary of LIA-Code
```

> The PUID is not counted: it is an attribute produced by `Code()`, not an element of the lexicon (§3.5, §5.1).

> **Consequence of §2bis and §10bis.13.** Labels and Jumps are not primitives: they are mechanisms of the compiler (§2bis, §15bis). `{Dunn}` is a Construct (§10bis.13). The count remains **25**.

---

## 4. Formal Grammar (EBNF)

> **Delta.** The blocks below integrate the new or modified productions; the rest of the v1.0.0 EBNF is unchanged.

### 4.1 Program

```ebnf
programme         ::= manifeste chapitre_main* pipeline_section chapitre_suite*
                    | pipeline constraint_clause?                (* equation alone, without a Manifest *)
                    | condensed_header pipeline constraint_clause?
constraint_clause ::= '<<' constraint_expr

condensed_header  ::= identifiant '(' header_field (',' header_field)* ')' ':'   (* LSI(C=Infrastructure, I=Expert), §9.1 *)
header_field      ::= ('C' | 'I') '=' identifiant

manifeste         ::= 'Code(' identifiant ')' '{' meta '}'
meta              ::= meta_champ (',' meta_champ)* ','?     (* >= 1 field; optional trailing comma; '{}' and '{,}' rejected *)
meta_champ        ::= 'version' ':' chaine
                    | 'auteur' ':' chaine
                    | 'phase' ':' phase_dcia
                    | 'intention' ':' intention
                    | 'lia' ':' chaine                      (* "1.0.2"; mandatory, missing: error (§1bis) *)
                    | 'domaines' ':' '[' identifiant (',' identifiant)* ']'
                    | 'contextes' ':' '[' ref_contexte (',' ref_contexte)* ']'
                    | 'Ancillary' '[' identifiant ']' '=' chaine   (* declared Tool Manifest: name of its Code(…), address (§10.7) *)
                    | 'max_branches' ':' entier
                    | 'gravity' ':' decimal
                    | 'discovery' ':' discovery_mode
                    | 'output_format' ':' (chaine | 'null')
                    | 'adn_ref' ':' chaine                 (* traceability, see transport doc *)
                    | 'domain' ':' chaine                  (* application domain *)
                    | 'perspective' ':' chaine             (* role of the perspective *)
                    | identifiant ':' valeur                (* bare key of the manifest, e.g. date/hash/parent/licence (§10.2) *)
                    | chaine ':' chaine

chapitre_main     ::= constraints_section | metrics_section | doubt_section | globales_section
                    | workers_section | constructs_section      (* declarations: before [Pipeline] *)
                    | chapitre_libre
chapitre_suite    ::= chapitre_libre
chapitre_libre    ::= hypotheses_section | tool_section | section_raisonnement   (* before or after [Pipeline] *)

pipeline_section    ::= '[Pipeline]' pipeline constraint_clause?    (* bootstrap formula, only once *)
constraints_section ::= ('[Constraints]' | '[Main.Constraints]') var_decl*   (* Constants; '[Main.X]': read as '[X]', warning (§1bis) *)
var_decl            ::= identifiant ':' texte ':' type_var (':' domaine_var)? ('=' valeur_constante)?   (* written value *)
valeur_constante    ::= '-'? nombre | nombre unite | chaine | identifiant   (* of the declared type, within the range or the enum; duration with unit: 72h *)
type_var            ::= 'float' | 'int' | 'duration' | 'enum' | 'texte'
domaine_var         ::= 'range' '[' borne ',' borne ']' | 'unit' '[' liste_id ']' | 'enum' '[' liste_id ']'
borne               ::= '-'? nombre | identifiant              (* negative bounds allowed *)
liste_id            ::= identifiant (',' identifiant)*
texte               ::= caractere_desc+                  (* free description, excluding ':' and '"' *)
metrics_section     ::= ('[Metrics]' | '[Main.Metrics]') metric_decl*
metric_decl         ::= 'Divg' ':' identifiant
                      | 'regularity' ':' ('C1' | 'Lipschitz')
                      | 'order' ':' identifiant             (* withdrawn in 1.0.2: warning, ignored *)
                      | 'Maillage' ':' identifiant ':' identifiant ':' nombre   (* Maillage : E : Procedure : step *)
globales_section    ::= ('[Globales]' | '[Main.Globales]') globale_decl*   (* global Variables *)
globale_decl        ::= identifiant ':' texte ':' type_globale (':' domaine_var)? ('=' valeur_constante)?   (* with or without a value *)
type_globale        ::= type_var | 'texte'
hypotheses_section  ::= '[Hypotheses]' hypothese_decl*
hypothese_decl      ::= identifiant ':' texte              (* hypothesis stated in words *)
workers_section     ::= '[Workers]' worker_decl*                   (* simple Workers, one line each *)
                      | '[Workers.' identifiant ']' pipeline      (* Worker with a body: its single paragraph *)
worker_decl         ::= identifiant ':' identifiant modificateur?    (* “W1 : Reframeur @3” *)
constructs_section  ::= '[Constructs]'                              (* written once; then the instances *)
                      | '[' ('Guess' | 'Within' | 'Dunn') '.' identifiant ']' export_ligne? pipeline*   (* instance header; a pipeline there is the entry of the Linear form *)
(* doubt_section, doubt_entry, condition, action: defined in §10bis.2 *)
tool_section      ::= '[Tool]' tool_decl+                        (* written once (§10.7) *)
tool_decl         ::= '[Tool.' identifiant ']' tool_ligne+
tool_ligne        ::= 'Target' ':' identifiant
                    | 'Shell' ':' identifiant
                    | 'Command' ':' chaine                       (* fixed literal string *)
                    | 'Destructive' ':' ('No' | 'Yes')
                    | 'Export' ':' identifiant                    (* declared Global, without $ *)
                    | 'ErrorHandler' ':' chaine                  (* optional; fixed literal string *)
                    | 'Input' ':' identifiant                     (* declared Global, passed as an argument *)

pipeline          ::= etape (connecteur etape)*
section_raisonnement ::= '[' chemin_section ']' lignes_paragraphe? pipeline
                       | '[' chemin_section ']' lignes_paragraphe   (* header that carries only its lines *)
                       | '[' chemin_section ']'                    (* group header without a pipeline *)
                       | '[' identifiant ']'                       (* header of a reasoning chapter standing alone: warning (§4.7) *)
chemin_section    ::= identifiant ('.' identifiant)+          (* 2 to 8 levels (§4.7); the first paragraph declares the chapter *)
lignes_paragraphe ::= decidable_ligne export_ligne? | export_ligne decidable_ligne?
decidable_ligne   ::= 'Decidable'                             (* criterion declared decidable by the Manifest Writer (§10bis.15) *)
export_ligne      ::= 'export' ':' '[' identifiant (',' identifiant)* ']'
(* a line that starts with '[' is always a header: a pipeline never starts with '[' *)
```

> **Disambiguation of keys.** The alternative `meta_champ ::= … | identifiant ':' valeur` applies only to **non-reserved keys**. On a named key (`version`, `phase`, `gravity`, `contextes`, …), the **named production is authoritative**: a badly typed value (`phase: 3`, `gravity: "haute"`, `contextes: Infrastructure`) is a **semantic rejection**, not a valid derivation (separate validation, §7.5, Annex C). `null` derives as an `identifiant` (thus `parent: null`).
>
> A bare key with a **list value** is not covered (`valeur` is scalar): no such case in §10.2; any future bare key with a list would reopen the question of bare keys.

**Rules of §4.1.**

- **`domaines`, qualified `contextes`.** `contextes` accepts `Domain::Context` references (`ref_contexte`, §4.2). An unqualified context belongs to the calling Domain.
- **`lia`.** Reserved key, string value (§1bis). A Book without `lia:`: compile-time error; the Composer writes `lia:`.
- **Main chapters.** The `Main.` prefix is the compiler's internal organization (full names, WhereAmI, trace): the writer no longer writes it; if written (`[Main.Globales]`), the header is read without the prefix, with a warning. The paragraphs specific to Main are written as chapters: `[Constraints]` (Constants), `[Metrics]`, `[Doubt]`, `[Globales]` (global Variables), `[Pipeline]` (bootstrap formula of the reasoning, only once). Internally, `[Globales]` remains `Main.Globales`.
- **System chapters.** `[Hypotheses]`, `[Workers]` and `[Constructs]` are chapters that keep their header line, because their content does not carry their name. A `[Tool.Name]` declares a Tool (§10.7).
- **Value of a Constant**. A Constant carries its value on its declaration line, in the section where it is declared: `MaxMemoryUsage : RAM alert threshold : float : range[0,100] = 80`. This is its single assignment for the execution of the Book; the value must be of the declared type and within its range or its enum, otherwise compile-time error.

  Declared in `[Constraints]` without a value, it is a **WORM**: global to the Manifest and to its children, it receives its value at Run, once only, like a Global: directly by `$Name = value` outside a Construct, under `export:` inside a Construct. A WORM read before its assignment raises a RunTime Error; assigned twice: error; declared and never assigned in the Book: compile-time error (§5.11).
- **`[Hypotheses]`.** One entry per hypothesis: a name and the hypothesis stated in words (`H1 : dental tartar promotes heart attacks`).
- **Workers.** A **simple** Worker is one line under `[Workers]` (`W1 : Reframeur @3`); a Worker **with a body** is declared by its single `[Workers.Name]` paragraph, with no line under `[Workers]`; both at once: compile-time error. Its definitions are local.
- **Constructs.** `[Constructs]` is written once; each instance is declared there by its type and its name, `[Guess.X]`, `[Within.X]` or `[Dunn.X]`; its sub-paragraphs are then written `[X.Sub]` (`[X.Operation]`, `[X.CriteresAcceptation]`, `[X.Critere]`, `[X.Dehors]`…). The instance header carries, where applicable, `export:` and the entry of the Linear form; statements are no longer written there: they come from the call (§10bis.0). The old form `[Constructs.Guess.X]` is an error.
- **Reasoning sections.** .INI style, `[Chapter.Paragraph]`, separator `.`. A reasoning chapter is declared by its **first paragraph**: `[Maitre.Execution]` declares the chapter `Maitre`; the header `[Maitre]` standing alone gives a warning.
- **Tree sections.** A section may go deeper: `[A.B.C…]`, like the levels of a document viewed as a tree; the depth is at most 8 (§4.7). A group header `[A.B]` without a pipeline groups the paragraphs that follow it.
- **Order of the chapters**. What is used by its short name is declared before: the Main chapters, `[Constraints]`, `[Metrics]`, `[Doubt]` and `[Globales]`, and the system chapters `[Workers]` and `[Constructs]` are written before `[Pipeline]`; `[Workers]` or `[Constructs]` written after `[Pipeline]` is a compile-time error (a `lia: "1.0.1"` Book keeps the v1.0.1 order).

  An instance is written in full before the instance that calls it, like a function: the reverse is a compile-time error. An instance that calls itself, or two instances that call each other, are therefore errors (inclusion, not recursion). `[Hypotheses]` and `[Tool]` may follow their use; a `@label` jump to a paragraph written further down remains allowed.

  A reasoning chapter is written before or after `[Pipeline]`, as the writer chooses; written before, it is not an error. `[Workers]` always stays before `[Pipeline]`: on either side of `[Pipeline]`, only reasoning chapters are free.

  A reasoning chapter written before `[Pipeline]` follows the declaration sections (`[Constraints]`, `[Metrics]`, `[Doubt]`, `[Globales]`, `[Workers]`, `[Constructs]`), whose short names it reads; written before one of them, it is a compile-time error; a chapter paragraph written in the middle of the paragraphs of an instance is allowed, with a warning.

  In `[Constructs]`, the sub-paragraphs of an instance follow their instance. What is structural is imposed; the rest, including the order of the reasoning chapters, is up to the Manifest Writer. A fixed section that is still empty is accepted by the compiler. The Composer displays the table of contents.
- **Reserved names.** `Main`, `Pipeline`, `Constraints`, `Metrics`, `Globales`, `Doubt`, `Hypotheses`, `Workers`, `Constructs`, `Guess`, `Within`, `Dunn` and `Tool` do not name a reasoning chapter: compile-time error. The name of a Construct instance is not also a chapter name.
- **Instance header.** The header `[Guess.X]`, `[Within.X]` or `[Dunn.X]` may carry a pipeline: it is the entry of the Linear form (`Ex_Dunn_Lineaire`, `Ex_Within_Lineaire`). Statements are not written there: they come from the call (§10bis.0).
- **`export: [...]`.** Reserved for Constructs: a line placed in the instance header, before its pipeline; it is through this line that the values of a Construct leave. In a Paragraph that is not a Construct, `export:` is a compile-time error (§5.11).
- **Local declarations.** There is no declaration keyword: a local variable is implicitly declared at its first assignment, `$Name = value` (§4.2); its place determines its scope and its internal name (§5.11).
- **`Decidable`.** A line placed in the `[X.Critere]` paragraph of a `{Within}` instance, only once, before its pipeline; it applies to the pair Critere / Dehors (§10bis.15).
- **Headers.** A line that starts with `[` is always a section header; a pipeline never starts with `[`. A pipeline line may start with a relation operator, `~ C |{ … }` or `^ I |{ … }`: it declares a relational `{Doubt}` (§10bis.9).
- **Withdrawals.** `chapitre_section` and `ref_chapitre` (notation `Chapter::Name`) remain withdrawn, as does the reserved word `Chapter`.

Example (chapters, Globals):

```lia
Code(Ex_Chapitres_Globales) {
    version: "0.1.0",
    lia: "1.0.2",
    intention: Analytique
}

[Globales]
    Score : Plausibility score : float : range[0,1]
    Hypothese : Hypothesis retained : texte

[Workers]
    W0 : Observation
    W1 : Analyse
    W2 : Synthese
    A : Attention

[Pipeline]
    W0 >> @Examen >> A
[Raisonnement.Examen]
    $Hypothese = W1 >> $Score = W2
```

### 4.2 Steps and Connectors

```ebnf
etape          ::= (expression | scope) modificateur?
                 | check | context_switch | terminal | singularite | construct_appel
                 | aiguillage_nomme | label | saut_thermique | affectation
affectation    ::= variable '=' valeur_affectee                  (* a step of its own (§4.7, §5.11) *)
valeur_affectee ::= '-'? nombre | nombre unite | chaine | variable | globule
                 | '[' (variable '>>')? pipeline ']'              (* assigned pipe: a variable may open the pipe; its output becomes the value; Call *)
(* expression (§4.4) makes “A + B - C” and the globule (primaire -> globule) reachable;
   makes “scope modificateur?” derivable. *)

globule        ::= identifiant | identifiant '(' parametres ')'
connecteur     ::= '>>'
singularite    ::= '!'
branche        ::= pipeline

modificateur   ::= reframe | digg | fly | rotate | turn | intent_force
                 | verbe_modifie | contraction | constraint_mod | reprise_cond
reframe        ::= '@' entier | '<< D=0' (',' 'R=' entier)?     (* Stay = Reframe(R=0), shump- symbolic form (§7.9.3) *)
digg           ::= '<< D<0' (',' 'R=' entier)?
fly            ::= '<< D>0' (',' 'R=' entier)?
rotate         ::= '@I'                                          (* primitive @I: no reducer *)
                 | '@I' cibles_i reduce?
                 | '@(' ('-' entier '+' entier | '+' entier '-' entier) ')' reduce?   (* order written = order of traversal, R5b *)
turn           ::= '@C(' identifiant (':' identifiant)* ')' reduce?     (* coord_ref withdrawn from Turn (S9b) *)
reduce         ::= op_compo                                    (* declared family reduction, bare after '}' or ')', Family(S) -> S *)
intent_force   ::= '@!' (entier | coord_ref)
contraction    ::= '@' '[' op_compo ']'                        (* W@[+], §6.5 *)
constraint_mod ::= '<<' '[' constraint_expr ']'                (* Wi << [cond && D<0], §10bis.3 *)
coord_ref      ::= '_'                                          (* coordinate located by the upstream ~/^ *)
(* Reframe @0 = compile-time error (degenerate: zero rounds), same doctrine as the singleton Fork (n >= 2). By the same parity, a WRITTEN 'R=0' = compile-time error: R is a counter that is counted down, never written as 0; Stay = terminal state reached, written form “<< [cond && D=0]” (§7.9.3). *)

scope          ::= '{' pipeline '}'
                 | op_relation axe doubt_prefix? '|{' branche (':' branche)+ '}' sync_modifier?
                 | doubt_prefix? '|{' branche (':' branche)+ '}' sync_modifier?
axe            ::= lettre_axe lettre_axe? lettre_axe?          (* mandatory in the relational branch; each letter at most once, free order *)
lettre_axe     ::= 'C' | 'I' | 'R'                              (* Context, Intention, Role (the Admonition); reserved names *)
doubt_prefix   ::= '{Doubt}' mask_spec?
mask_spec      ::= '(' binaire ')' ':' '[' 'Digg' ':' binaire ',' 'Fly' ':' binaire ']'
binaire        ::= '0b' bit+
bit            ::= '0' | '1'
op_relation    ::= '~' | '^'                                   (* relation operators, without brackets, §7.5 *)
sync_modifier  ::= op_compo                                    (* bare operator after '}' *)
op_compo       ::= '+' | '-' | '*' | '/'

context_switch ::= 'C(' (identifiant | coord_ref) ')'
construct_appel ::= '{' identifiant '}' '(' enonce_appel (',' enonce_appel)* (':' issue_appel? (',' issue_appel?)*)? ')'   (* short name of the instance; Call (§10bis.0) *)
enonce_appel   ::= chaine | variable                              (* bound by position to the reserved locals of the instance *)
issue_appel    ::= label | chaine '>>' label                      (* by position (reflected binary) or named; empty slot: Fallback *)
check          ::= 'Check(' variable ':' label ':' sortie ')'       (* discrete Check: True jumps, False continues, §3.2 *)
                 | 'Check(' variable ':' label ')'                   (* discrete Check without an exit: branch of a Fork of two Checks, sets its bit (§5.5) *)
                 | 'Check(' chaine ')'                               (* semantic Check: reasoning, §3.2 *)
sortie         ::= label | (saut_thermique | globule) continuation?   (* label, or action; to a Worker outside a Construct: Goto (§5.7) *)
continuation   ::= '>>'? '!' '>>' label                            (* “W1 ! >> @Suite”: Singularity, then continuation *)
terminal       ::= 'Compute' | 'Go'
saut_thermique ::= ('Digg' | 'Fly') '(' label ')'
aiguillage_nomme ::= '|{' voie_nommee (':' voie_nommee)* '}'     (* after a Construct, on the name of the outcome; a single route allowed *)
voie_nommee    ::= chaine '>>' label                               (* name of the outcome, then label *)
(* label: §4.6 *)
reprise_cond   ::= '<<' ('Digg' | 'Fly') '[' constraint_expr ']'
cibles_i       ::= '{' ref_contexte (':' ref_contexte)* '}'
ref_contexte   ::= identifiant ('::' identifiant)?
```

> **Grammatical order of the relational scope.** `op_relation` (outer, relational) **precedes** `doubt_prefix` (inner, thermal): the order written **is** the *inside-out* order of execution (thermal first, relational next). The inverse form `{Doubt} ^ C |{…}` is **non-derivable**. In the relational branch, the `axe` (`C`, `I`, `R`, alone or combined) is **mandatory**: `^|{…}` without an axis does not derive.

> `op_relation` is a **scope prefix**: it is written only before a Fork `|{ }` (never as a suffix). The Fork carries the branches that the Divergence/Convergence bears on (compiler check, §7.5). `[]` (Priority) remains a delimiter.

> **Cardinality of the Fork (n ≥ 2).** The production `(':' branche)+` **forces at least two branches**: a singleton Fork (`|{ b }`) is a **compile-time error**. Double justification: (i) **definitional**, a fork has at least two tines; (ii) **formal**, the divergence field `D(x) = max_{i≠j} Divg(Wi(x), Wj(x))` requires a pair `i≠j`; it is empty for `n=1`, so `~`/`^` are undefined on a singleton.

**Rules of §4.2.**

- **Labels.** A label is written without quotation marks, in step position: `@Paragraph` (Jump, within the paragraph), `@Chapter.Paragraph` (Long Jump); the Far Jump, the only one that changes Book, is written `@Book::Chapter.Paragraph` (§5.7). A label `@A.B.C` without `::` is always a path of sections of the current Book, never a Book name followed by a path.

  The path follows the tree of sections (§4.1). A string is never a label: alone in step position, it has no meaning in the pipeline and is not derivable. Lexical notation: §4.6; semantics: §5.7.
- **Check, `{Within}`, `{Guess}`.** `check` is binary: discrete Check `Check($V : @C : @S)` or semantic Check `Check("text")` (§3.2). A Check alone does not open a routing: discrete Check, held, it jumps to the exit, not held, it continues at the next step; standalone semantic Check, an assertion: held, it continues, not held, it stops the pipeline that contains it (§3.2).

  A four-way routing arises from a Fork of two Checks; `{Within}` (§10bis.15) and `{Guess}` (§10bis.10) are called through `construct_appel`: their outcomes are paragraphs of the instance, and the caller routes on the outcome through the slots of the call.
- **Assignment.** `$Name = value` is a full step of the pipeline. The value is a number, a string, another variable, the result of a globule, or the output of an **assigned pipe** `$Name = [ $Question >> W6 >> W7 ]`: the pipe is a Call; its output becomes the value of the Variable.

  The assignment returns the **assigned value** to the flow: the next step receives it. A Constant receives its value once only per execution of the Book; a Variable is reassignable (§5.11). The first assignment of an undeclared variable implicitly declares it as local. Outside a Construct, a Global is written directly (`$Name = value`); in a Construct, only through `export:` (§5.11).
- **Named instances.** Every Construct instance is named, even if it is the only one in the Book (`[Guess.Name]`, `[Within.Name]`, `[Dunn.Name]`), and is called by its short name, `{Name}( … )`; the call is a Call (§10bis.0).
- **Parametric Rotate.** `@(-n+n)` and `@(+n-n)`, in parentheses; the order written is the order of traversal (R5b, §5.2). A reducer is written bare after the `)`: `@(-1+2) +`.
- **`aiguillage_nomme`.** Routing on the name of the outcome where the instance finished (also after a call without outcomes, where it covers the same named outcomes); a single route is allowed; an outcome that is not cited continues (§5.5). It is written with `|{`, but it is not a Fork: the rule “Fork of 2 to 8 branches” does not apply to it.
- **`@I{…}`.** `cibles_i` and `ref_contexte` carry the targeted forms of `@I` (§3.1, §10bis.12).
- **`construct_appel`.** Call of `{Guess}` (§10bis.10), `{Within}` (§10bis.15) or `{Dunn}` (§10bis.13) by the short name of the instance: `{Tri}( $Mesure : @Revoir, , @Parier )`. Form, slots and readings: §10bis.0. The bare call and the long form are withdrawn notations.

The v1.0.1 call with arguments, `{Dunn.Name}( … : … )`, is a notation withdrawn in v1.0.2: compile-time error (§1bis).

- **Readable forms of Digg and Fly.** They are Constructs, with no new primitive. Linear form displayed:

```
{ … } << Digg[finding]   has Linear form   { … } << [finding && D<0]
{ … } << Fly[finding]    has Linear form   { … } << [finding && D>0]
Digg(@P)                 has Linear form   { @P } << D<0
Fly(@P)                  has Linear form   { @P } << D>0
```

The first two forms follow the nominal Linear form of §10bis.8. In `Digg(@P)` and `Fly(@P)`, the argument is a label (§4.7). Semantics of the resumptions: §5.8.

- **Grouping.** `{ }` is the only grouping of reasoning; `( )` remains the grouping of expressions (§4.4). The notation `((… >> …) << D<0)` is therefore not derivable; it is written `{ { … >> … } } << D<0`.

Example (readable forms):

```lia
Code(Ex_Digg_Fly_Lisibles) {
    version: "0.1.0",
    lia: "1.0.2",
    intention: Analytique
}

[Constraints]
    tau : Solidity threshold : float : range[0,1] = 0.7
[Globales]
    Conf : Solidity of the result : float : range[0,1]

[Workers]
    W0 : Observation
    W1 : Analyse
    W2 : Synthese
    A : Attention

[Pipeline]
    W0 >> { W1 >> W2 } << Digg[$Conf < $tau] >> @Revue >> A
[Raisonnement.Revue]
    W1 >> Fly(@Revue)
```

The same manifest, in Linear form:

```lia
Code(Ex_Lineaire_Digg_Fly) {
    version: "0.1.0",
    lia: "1.0.2",
    intention: Analytique
}

[Constraints]
    tau : Solidity threshold : float : range[0,1] = 0.7
[Globales]
    Conf : Solidity of the result : float : range[0,1]

[Workers]
    W0 : Observation
    W1 : Analyse
    W2 : Synthese
    A : Attention

[Pipeline]
    W0 >> { W1 >> W2 } << [$Conf < $tau && D<0] >> @Revue >> A
[Raisonnement.Revue]
    W1 >> { @Revue } << D>0
```

Example (grouping of reasoning):

```lia
Code(Ex_Groupement) {
    version: "0.1.0",
    lia: "1.0.2",
    intention: Analytique
}

[Workers]
    W1 : Analyse
    W2 : Synthese
    A : Attention

[Pipeline]
    { { W1 >> W2 } } << D<0 >> A
```

Announced counter-example (non-derivable):

```lia
Code(Ex_Groupement_Parentheses) {
    version: "0.1.0",
    lia: "1.0.2",
    intention: Analytique
}

[Workers]
    W1 : Analyse
    W2 : Synthese
    A : Attention

[Pipeline]
    ((W1 >> W2) << D<0) >> A
```

### 4.3 Modified Verb (Verb[op])

```ebnf
verbe_modifie ::= verbe_compo ( '[' op_compo ']' )?
verbe_compo   ::= 'Digg' | 'Fly' | 'Reframe' | 'Rotate' | 'Turn' | 'Fork'
(* Cardinality: 6 verbs × 4 operators = 24 combinations. Zero new primitives. *)
```

### 4.4 Composition Expressions

```ebnf
expression    ::= terme (op_union terme)*
terme         ::= facteur (op_inter facteur)*
facteur       ::= atome (op_select atome)*
atome         ::= primaire (op_diff primaire)*
primaire      ::= globule | '[' expression ']' | '(' expression ')'

op_union ::= '+' ;  op_inter ::= '-' ;  op_select ::= '*' ;  op_diff ::= '/'
```

### 4.5 Constraint Grammar

```ebnf
constraint_expr    ::= constraint_term ( '&&' constraint_term )*
                     | constraint_term ( '||' constraint_term )*
constraint_term    ::= '[' constraint_expr ']' | constraint_atom
constraint_atom    ::= term comparator value | term ('=' | '!=') symbolic_value
term               ::= variable | grandeur | metric_call
grandeur           ::= 'D'                                       (* thermal delta: D<0, D>0, D=0; the only quantity written without `$` *)
metric_call        ::= identifiant '(' arg (',' arg)* ')'      (* Divg(B(1), Sigma[-]), §10bis.7 *)
arg                ::= identifiant | 'B(' entier ')' | fork_agg
fork_agg           ::= 'Sigma' '[' op_compo ']'                (* aggregate of the Fork, Sigma[-] *)
comparator         ::= '<' | '>' | '<=' | '>=' | '=' | '!='
variable           ::= '$' identifiant ('.' identifiant)*      (* every variable read or written carries `$`; the Manifest Writer writes the short name (§5.11) *)
value              ::= '-'? nombre | nombre unite | variable    (* variable = declared symbolic threshold, e.g. $eps, $tau; reading of X = Y: §4.5 *)
symbolic_value     ::= identifiant
unite              ::= identifiant
```

**Precedence rule:** mixing `&&` and `||` without brackets `[]` is forbidden (the parser rejects it). This forces clarity.

**Ambiguity of `X = Y`.** In `constraint_atom ::= term comparator value | term ('=' | '!=') symbolic_value`, `=` belongs to `comparator` and `value` admits `variable`. Any notation `X = Y`, where `Y` is an identifier, therefore derives in two ways: (a) comparison of `X` with a threshold `Y`, which must then be a declared variable; (b) `X` takes the enumeration value `Y`, which must then belong to the domain of `X`.

Earley parsing retains (a); the static check “variables of `[Doubt]` declared” then wrongly fails on an enumeration equality. The ambiguity is inherited from v1.0.0. Extent: discrete level only (§11.3).

Reading of an atom `X = Y` or `X != Y`, where `Y` is an identifier. The grammar is not changed; the reading depends on the declared type of `X`.

1. If `X` is declared with type `enum` and `Y` belongs to the domain of `X`, the atom tests the enumeration value of `X` (equality or difference).
2. Otherwise, the atom compares `X` with the threshold `Y`, and `Y` MUST be a declared variable.
3. If `Y` belongs to the domain of `X` and is also a declared variable, the atom is rejected: compile-time error.

This reading belongs to the discrete level (§11.3): it is decided from the declarations alone.

**Variables marked by `$`.** Every variable read or written carries `$`, on both sides of a comparison: `$Conf < $tau`. Only the thermal delta `D` is written without `$`. The following do not carry `$`: the names called (Workers, globules), the names declared in `[Constraints]`, `[Globales]` or `[Metrics]`, and the `export:` lists.

A quantity written without `$` in a constraint is an error. With `$`, a threshold is written `$Y` and an enumeration value `Y` without `$`: `X = $Y` now derives only as a comparison with a threshold, `X = Y` only as an enumeration value. The reading by declared type (rules 1 to 3 above) is kept.

### 4.6 Lexical Elements

```ebnf
identifiant   ::= lettre (lettre | chiffre | '_')*
entier        ::= chiffre+
decimal       ::= entier '.' entier
chaine        ::= '"' caractere* '"'
label         ::= '@' chemin_label | '@' nom_livre '::' chemin_label    (* path of sections; Far Jump with '::' *)
chemin_label  ::= identifiant ('.' identifiant)*                    (* 1 to 8 levels (§4.7) *)
nom_livre     ::= identifiant                                       (* name of Code(…), strict case (D135) *)
phase_dcia    ::= 'D' | 'C' | 'I' | 'A'
intention     ::= 'Analytique' | 'Technique' | 'Curieux'
                 | 'Equilibre' | 'Imaginatif' | 'Prospectif' | 'Delirium' | entier
nombre         ::= entier | decimal
parametres     ::= (identifiant '=' valeur) (',' identifiant '=' valeur)*
valeur         ::= nombre | chaine | identifiant
discovery_mode ::= 'off' | 'ask' | 'auto'
lettre         ::= 'a'..'z' | 'A'..'Z'
chiffre        ::= '0'..'9'
caractere      ::= (* any character except '"' *)
caractere_desc ::= (* any character except ':' and '"' *)
```

The token `::` separates the Domain from the Context (`Domain::Context`) and, in a label, the Book from the path (`@Book::Chapter.Paragraph`, Far Jump). The `.` separates the levels of a section path or label path. A label starts with `@` followed by a letter; after `@`, the longest match applies and reserved names are never labels (§4.7): `@I` and `@I{…}` remain Rotate, `@C(…)` Turn, `@N` Reframe, `@!N` Intent-Force, `@(-n+n)` and `@(+n-n)` parametric Rotate, `@[op]` contraction. `$` followed by an identifier is a variable (§4.5). `identifiant` remains strict ASCII, unchanged.

**Comment.** The leading spaces of the line are trimmed (spaces only), then one looks at whether `#` is the first character of what remains: if so, the line is a comment. A comment can therefore be indented, including in a Linear form.

A `#` that comes after anything other than spaces (for example at the end of a line, after an equation) is refused: there are no end-of-command comments. `doubt_comment` (§10bis.2) and `text_to_eol` are withdrawn.

### 4.7 Static Rules

Rules checked outside the EBNF. Unless stated otherwise, a rule that is not met is a compile-time error. The complete table of the compiler's checks, with their codes, is in the CookBook of the v1.0.2 compiler; it is not part of the spec.

| Rule |
|---|
| Fork of 2 to 8 branches; `max_branches` ≤ 8 |
| `@I{…}`: 1 to 8 targets; `@I` never ends an equation; a falsifiable `{Guess}` follows `@I` |
| Reducer after `@I`: only on the reducible form `@I{…}`; after a primitive `@I`, after `@I{C}` with a single target, or after an `@I{…}` one of whose targets is qualified `D::C` (never foreseen: it is the primitive `@I`): error |
| `domaines` declared if there are Domains or `@I{…}`; every `D` of `D::C` in `domaines`; every target of `@I{…}` in `contextes` |
| Multi-way routing: by `{Within}` (three outcomes), by `{Guess}` (two outcomes and a backstop), by `{Dunn}` (four outcomes) or by a Fork of two Checks (four routes, 00, 01, 11, 10; or three routes, 01, 11, 10, when the 00 has no route and hands back control, as in the Linear form of `{Within}`); a Check alone opens none: held, it jumps; not held, it continues |
| A Check alone followed by a Fork awaiting routing is an error: four-way routing is written as a Fork of two Checks |
| Fork of two Checks with `@SiTenu` closed by a Sync: allowed, with a warning that recommends a `{Within}` (S8b) |
| No Sync on an exclusive routing |
| Sync and reducer: bare operator after `}` or `)`; `}[op]` in a `lia: "1.0.2"` Book: error, the compiler suggests `} op` |
| `Check(…)` accepts no modifier, including as the last step of `[Pipeline]`: `Check(…) << D<0` is refused there |
| Explicit Check before any routing; `W4` is not an implicit Check |
| Label of the form `@path` or `@Book::chemin`; section depth at most 8, label path of 1 to 8 levels; `@A.B.C` without `::` is always a path of sections |
| Short label: resolved from the current chapter up to the Book; several paragraphs with the same short name visible at the same level: error, the Manifest Writer writes the long name |
| Target of a Long Jump: the start of a Paragraph; never the inside of another Paragraph or of a Construct instance |
| From a Construct instance: Long Jump, Far Jump or thermal jump toward the outside: error; Jump within the instance: allowed |
| A line that starts with `[` is always a section header; a pipeline line never starts with `[` |
| `C`, `R` and `I` are reserved names (axes of the relational `{Doubt}`): no Worker, Context or label bears them |
| Reserved names: `Main`, `Pipeline`, `Constraints`, `Metrics`, `Globales`, `Doubt`, `Hypotheses`, `Workers`, `Constructs`, `Guess`, `Within`, `Dunn`, `Tool` do not name a reasoning chapter; the name of an instance is not a chapter name |
| Reasoning chapter written as a header standing alone (`[Maitre]`): warning |
| No label bears a name that belongs to the grammar or is defined at compilation: verbs and keywords, Workers, Contexts, Domains, variables; `@I` and `@C` are never labels |
| Unique name: a name (section, label, Worker, Constant, Global, name of a Construct instance) is declared once only in its scope; a second declaration is an error; the same Construct appears several times under different instance names |
| Constant: receives its value once only per execution of the Book, written on its declaration line; written value outside the type, range or enum: error; WORM (declared in `[Constraints]` without a value): assigned at Run once only; read before its assignment: RunTime Error; assigned twice: error; never assigned in the Book: compile-time error; Variable: reassignable (§5.11) |
| Every Construct instance is named, even if it is the only one in the Book; it is declared under `[Constructs]` by `[Guess.Name]`; its sub-paragraphs are written `[Name.Sub]`; the old form `[Constructs.Guess.Name]`: error |
| Call of a Construct: `{Name}( statements : outcomes )`, by the short name of the instance; bare call, statement in the header of the instance: error; more or fewer outcome slots by position than the Construct has outcomes: error; number of statements other than that of the Construct, one or three with its criteria for `{Guess}` and `{Within}`, two for `{Dunn}`: error; long form and call by `@Name`: error |
| Operation of a `{Guess}`: in `[Name.Operation]` only |
| Outcomes: `{Within}`: `Dehors` (01), `Incertain` (11, or the S3 default), `Dedans` (10); `{Guess}`: `PariRefute` (01), `PariTenu` (10), backstop `PariNonEtabli` (00, always written, empty if need be); `{Dunn}`: `NonEtabli`, `Refute`, `Incertain`, `Tenu`; case 11 of a `{Guess}` alone: execution error |
| S3 default for the 11 of `{Within}` without a written `Critere_Detail` (nor `Incertain`): error; `{Guess}` without `[Name.PariNonEtabli]`: error |
| Jump to an outcome or a backstop of an instance from the outside: error |
| Named routing: after any Construct, on the name of its outcomes; a single route allowed; a name that is not an outcome of the Construct: error, except `"NonEtabli"` after a `{Within}`, which receives its 00 |
| `{Within}` and `{Guess}`: the `<Criterion>_Dehors` paragraph, written by the writer, is required when the criteria are not passed at the call |
| `Decidable` line: once, in the `[Name.Critere]` of a `{Within}` instance, before the pipeline; elsewhere: error |
| `{Within}`: the 00 case is not reported at compilation; at Run, it is recorded in the trace (RunTime Error if `Decidable`) |
| Criteria of `{Guess}` and `{Within}`: never read a Variable; a Constant, or explicit text passed at the call (GF5); statement or criterion used in several places in the Book: Constant; the same text in several calls: error; criteria both as paragraphs and at the call: error |
| Every variable is written `$name` |
| A short `$name` is a local of the Paragraph (or of the instance), implicitly declared by its first assignment; its internal name, recomposed by `WhereAmI`, is never written by the writer; a Constant or a Global is read by its short name; the long name of a local read elsewhere than in its Paragraph: error; `$Book::…` is refused |
| Variable read by a Check outside its scope: error |
| In a Construct, writing a Global or a WORM outside `export:`: error; `export:` in a Paragraph that is not a Construct: error, the message says that `export:` is reserved for Constructs; assignment of a Global or a WORM in `[Pipeline]`: error; outside a Construct, a Fork branch writes neither a Global nor a WORM; several branches that propose the same Global through `export:`, under a Sync operator that cannot return a value of its type (`} +` on two `float`): error (GF3) |
| Variable written in a Construct and read after the Call without `export:`: error; `export:` of an instance sub-paragraph that differs from that of the header: error; identical: warning |
| Child Book: Global with the same name as a Global of the parent: error, unless identically declared |
| Every label of the Book has its section, otherwise the Book is refused |
| Far Jump to another Book: validated provisionally, checked at the child's Compute |
| Unique section headers: a header written twice is an error as soon as it is written (parser) |
| Paragraph or Construct never consumed: error, unless it is targeted from the outside by a Far Jump (checked at the child's Compute) or, in a Tool Manifest, by the Call of a calling Manifest; an instance is consumed by its call, and so are its outcomes; Workers and group headers without a pipeline are not concerned |
| Same Global declared identically throughout the Working Set |
| Every exported name is declared in `[Globales]`, or as a WORM in `[Constraints]`; seen by the other Paragraphs when the instance that exports it exits; outside a Construct, a direct write is seen immediately |
| `!` at the head of any pipeline (`[Pipeline]`, Paragraph, Fork branch, block, assigned pipe): error (§3.1) |
| Outcomes of a call by position and by name in the same call: error (§10bis.0) |
| Criterion of a discrete Check reduced to a Worker alone, without the written comparison: allowed, with a warning that recommends `Mesure << [$V > $Threshold]` (§3.2) |
| Reasoning chapter written before a declaration section (`[Constraints]`, `[Metrics]`, `[Doubt]`, `[Globales]`, `[Workers]`, `[Constructs]`): error (§4.1) |
| A Worker: one line under `[Workers]` or its `[Workers.Name]` paragraph, never both |
| `Book @I(…)` is not written: one writes a Call of the Book, then `@(-n+n)` |
| Argument of `Digg(@P)` / `Fly(@P)` checked as a label |
| `~`/`^` on a continuous E without a `Maillage` line in `[Metrics]`: error |
| `@C(_)`: error; only `C(_)` relocates the Context (S9b) |
| `lia` key reserved (string value); Book without `lia:`: error; 1.0.2 notation in a `lia: "1.0.1"` Book: refused |
| Range: signed bounds allowed, `a ≤ b` |
| Header written with the internal prefix `Main.` (`[Main.Globales]`) in a `lia: "1.0.2"` Book: read as `[Globales]`, warning |
| Tool Manifest: a `[Tool]` chapter and a Construct or an `@I` in the same Book: error (GF4) |
| Tool Manifest: `Go` written, or `[Pipeline]` that does not end with `Compute`: error; the message says that the Manifest is a library of functions, hence without `Go` |
| `order :` line in `[Metrics]`: withdrawn, warning; ties are broken by the order written |
| Atom `X = Y` / `X != Y`: read by the declared type of `X`; rejected if `Y` is both an enumeration value of `X` and a declared variable |
| Second definition, or name of the Book written without respecting its case: verification error at Compute, before the Go; name of the Book in a label or a Far Jump: written with its exact case |
| At the Compute of the calling Manifest, the Book found at the address of an `Ancillary` carries the declared name; otherwise, blocking error (§10.7) |

---

## 5. Operational Semantics

### 5.1 Execution Model

The unit of execution is the **Globule**: an autonomous process characterized by **attributes** (produced at its declaration by `Code()`, not by the lexicon):

```
Globule = {
    PUID        : unique cryptographic identifier (identity attribute, produced by Code(), OUTSIDE THE LEXICON)
    MasterCode  : the LIA-Code of the globule
    Prompt      : the injected context
    Intention   : named thermal profile (1-7)
    Phase       : D | C | I | A
}
```

> The PUID, the Intention and the Phase are **attributes of the performer**, not elements of the language. The PUID is the identity that `Code()` confers on the Globule; it appears in no equation and is manipulated by no reduction rule. It is therefore not part of the lexicon of 25 elements (correction of category).

### 5.2 Reduction Rules

**R1. Flow (>>)**: `G1 >> G2` → execute G1, pass the result to G2.
**R2. Digg (<< D<0)**: `G << D<0` → re-execute G with T' = T − |D|. D is a direct delta.
**R3. Fly (<< D>0)**: `G << D>0` → re-execute G with T' = T + D.
**R4. Reframe (@N)**: `G @N` → execute G in N feedback rounds on the input (Output(k)→Input(k+1)), without accumulating output; a single final output (×1).
**R5. Rotate (@I)**: `G @I` → execute G in Delirium mode (T → 0.99).
**R5b. Parametric Rotate (@(-n+n), @(+n-n))**: `G @(-2+2)` → from the current Intention, the same hypothesis is replayed over the Intention spectrum [I−2, I+2], in steps of ΔT = 0.15, from two negative deltas (`<< D<0`) to two positive deltas (`<< D>0`): |min| + |max| = 4 edges to traverse again, the current Intention having already been traversed.

**Order of traversal.** The order written is the order of traversal: `@(-n+n)` starts with the negative deltas (detail first), `@(+n-n)` with the positive deltas (the high-level view first). The bounds [1, 7] are the seven Intentions (§8.2): out of bounds, the compiler forces the minimum to T = 0.05 and the maximum to T = 0.95; this is neither an error nor a truncation.

**Saturated tier.** A saturated tier is traversed only once, with a warning: from T = 0.20, `@(-2+2)` makes 3 edges.

**Replaying another Book.** To replay another Book over an Intention spectrum, one calls the Book, then writes `@(-n+n)`: the form `Book @I(-n+n)` does not exist.

**Counting instructions.** The budget is counted in **executed LIA-Code instructions**: each executed step counts as one instruction, whether Check, Fork, Call, assignment, jump or edge; a Fork branch counts its own steps. An edge is worth one instruction: the D1 budget of a Rotate is |min| + |max|; `@(-2+2)` counts 4.

**Jumps and free budget.** Every jump (Jump, Long Jump, Far Jump) counts as one instruction; the Far Jump also opens the child Book's own budget, checked at its Compute. The budget is **free**: a Book declares no ceiling; the expenditure is counted, in executed instructions.

**D1, termination bound.** The thermal budget D1 (§10bis.4) is not that ceiling: it remains a **termination bound**, together with the 8 iterations of the acquisition (§10bis.13) and the 8 call levels.

**R5c. Turn (@C)**: `G @C(Infrastructure:Tresorerie:Strategie)` → execute G once per Context (sequential sweep, independent evaluations); results accumulated, delivered at the end.
**R5d. Context switch (C())**: from the switch on, the current Context changes for the rest of the pipeline.
**R5e. Intent-Force (@!N)**: `G @!2` → Intention LOCKED, 1 branch, unit cost.
**R5f. Singularity (!)**: marks an inflection point; the context is compressed (local gravity = 1.0).
**R6. Fork**: `|{ G1 : G2 : G3 }` → execute in parallel (async). A Fork of two branches is closed by the Sync operators, with no rule of its own. Exception: in the routing of a Fork of two Checks (Linear form of `{Guess}`, of `{Within}`, of `{Dunn}`), the two Checks may be evaluated in parallel, but the Goto leaves only after both (evaluation barrier, §5.7, §10bis.10).
**R7. Sync (closing of `|{}`)**: `}` union (default), `} +` explicit union, `} -` intersection, `} *` selection (Globule A required), `} /` difference; the operator is written bare after `}` (§3.1).
**R8. Check**: **producer of a verdict**, binary. The **discrete Check** `Check( $V : @Comparaison : @SiTenu )` compares a value with another, with a threshold, with a numeric or binary target; it returns **HELD / NOT HELD**: HELD jumps to `@SiTenu` (Goto); the exit not held is read **not held** (NonTenu and Ko have the same meaning): execution continues at the next step (§3.2).

**Check alone.** A standalone discrete Check whose compared variable has no value at Run raises a RunTime Error (R8b); the assertion of a standalone semantic Check (below) stops the pipeline, it does not raise an error. The **semantic Check** `Check("c")` calls on reasoning; it has no written exit, its expected output is “held”: held, execution continues; not held, the pipeline that contains it stops, as below, whatever its position.

**No routing.** A Check alone never opens a routing.

**Verdict as the last step.** A not-held verdict as the **last step**, with no step following it, stops only the pipeline that contains it: in a Fork branch, that branch alone stops and delivers nothing, the other branches continue (§7.6); at the root, the equation stops, the verdict being recorded in the trace.

**Origin of the not established.** In a verdict, the result “not established” comes from a 00 (Fork of two Checks, `{Within}`, `{Guess}`, `{Dunn}`); an exhausted `@I` also returns “not established” to the calling frame (§5.6). **Capture**: `{Within}` (§5.5, §10bis.15) and `{Dunn}` (§10bis.13).

**Verdict of `{Guess}`.** The `.on` handler is withdrawn (§5.4). In `{Guess}`, the verdict is wired to its exits (§10bis.10): **HELD** (proof) = guarantor of continuity (`@PariTenu`); **REFUTED** (constructed refutation: an established counter-example) = entry point of a `{Doubt}` (relational or thermal), written in the paragraph of the `@PariRefute` exit; neither proof nor refutation: backstop `PariNonEtabli`; both at once: execution error (§10bis.10).

**R8b. Missing values and trace.** A criterion that reads a threshold with no value at Run raises a **RunTime Error**. A **standalone** discrete Check whose compared variable has no value at Run raises a **RunTime Error**: it does not return “not held” and does not continue. In a `{Guess}` or a `{Within}`, a missing measurement stays **not held**, hence 00: this is how “we do not know” is said there. The trace keeps the **exact value judged** by each Check, and each assignment of a Variable.

**R9. Compute**: check the syntax and compile the pipeline as it stands.
**R10. Go**: launch the execution. Irreversible.
**R11. Verb[op]**: the verb supplies the thermal direction, the operator the composition strategy of the result. Composition of two existing primitives, compact notation.

**R12. Relation operators** *(Fork required; relation as a prefix)*

```
~ axis |{ W1 : … : Wn } →  argmax_{x : E} max_{i≠j} Divg(Wi(x), Wj(x))   (coordinate of E; axis = C, I, R, alone or combined)
^ axis |{ W1 : … : Wn } →  argmin_{x : E} max_{i≠j} Divg(Wi(x), Wj(x))   (coordinate of E; axis = C, I, R, alone or combined)
```

> Precondition (R12): `~`/`^` **prefix a Fork**. E is the **declared input domain** of the Fork, **finite**: by enumeration, or by the declared meshing of a continuous E (`Maillage` line in `[Metrics]`, §7.5); the branches `B(1)..B(n)` are functions `E→S` with common domain `E`, not the collection of branches. `Divg` = metric declared in `[Metrics]`. Outside a Fork: undefined (compiler error). Details and foundation: §7.5.

Example (R8, semantic Check as the last step of a Fork branch: if `Check("c")` is not held, the branch of W1 delivers nothing, W2 continues, the Sync operates on what exists):

```lia
Code(Ex_R8_Branche) {
    version: "0.2.0",
    lia: "1.0.2",
    intention: Technique
}

[Workers]
    W1 : Analyse
    W2 : Etude
    A : Attention

[Pipeline]
    |{ W1 >> Check("c") : W2 } + >> A
```

### 5.3 MetaContext: Aggregator of Virtualized Data

The MetaContext DEDUCES the Contexts by aggregating heterogeneous sources:

| Protocol | Source | Form |
|-----------|--------|-------|
| `phoenix://` | Knowledge base | `phoenix://<source>/<key>` |
| `web://` | Real-time web search | `web://search/<query>` |
| `file://` | Local documents | `file://<path>` |
| `sirh://` | Business information systems | `sirh://<resource>` |

**Resolution of references.** The compiler resolves the virtualized references and aggregates them into a unified MetaContext before deducing the Contexts.

### 5.4 Self-correction by Thermal Digg: *(reference to EDM)*

> The v1.0.0 form `.on("divergence_detected") { Digg(self, 0.3) }` is an EDM element (Event Driven Manifest, asynchronous); its automatic Digg contradicts “no implicit control” (§2bis). §5.4 becomes a reference to EDM (§15). Divergence and convergence are detected synchronously: `Divg` in `[Metrics]`, `~`/`^`, `Check`.

### 5.5 Routing: Check, Fork of Two Checks, `{Within}`, `{Dunn}`

**Check.** The Check is binary, discrete or semantic (§3.2). Discrete Check: held, it jumps to `@SiTenu`; not held, it continues at the next step. Standalone semantic Check: held, it continues; not held, it stops the pipeline that contains it. A Check alone does not open a multi-way routing.

**Fork of two Checks.** Two Checks placed in a Fork, one for (proof, Dedans), the other against (refutation, Dehors), give a two-bit mask: the For is always written in the left branch, the Against in the right one; a held Check sets the bit of its position: the left bit is therefore the For, the right bit the Against.

**Reading the mask.** The mask is read in reflected binary and opens four routes, always written in the order **00, 01, 11, 10**: 00 Frustration (neither one nor the other), 01 Against alone, 11 Surprise (both hold: absurdity, from which the reasoning draws nothing), 10 For alone. The state 11 exists only at the level of a Fork of two Checks.

**Multi-way routing.** Multiple routes come from the Constructs. A Construct is a function called by a Call (§10bis.0): its outcome executes inside its instance, then the instance hands back control through the implicit Return, and execution resumes at the step written after the call; a slot of the call that carries a label is a Goto, without return (in a Fork branch closed by a Sync, a Call, §5.7): the step written after the call follows only the outcomes with no slot (Fallback, §10bis.0).
- `{Within}` (§10bis.15): Fork of two Checks, Dedans (inside) and Dehors (outside), like `{Dunn}` without the relaunches. Outcomes of the instance, in reflected binary: `Dehors` (01, Dehors alone holds), `Incertain` (11, both hold together: the frontier, Surprise; novelty is in the edges), `Dedans` (10, Dedans alone holds).

  Neither one nor the other (00): the instance hands back control through the **implicit “not established” Return**, with no named outcome; at Run, it is an execution error if the criterion is marked `Decidable`; otherwise the “not established” is recorded.
- `{Dunn}` (§10bis.13): Fork of two Checks; the two bits form the mask, read in reflected binary (00, 01, 11, 10), and give four outcomes.

**Routing on the outcome.** The caller routes on the outcome where the instance finished through the slots of the call, by position (`{A1}( $Mesure : @Derniere_Chance, , @Suite )`) or by the **name of the outcome** (`{A1}( $Mesure : "Dehors" >> @Derniere_Chance, "Portee" >> @Elever )`) (§10bis.0).

**Outcome of an instance.** The outcome is the **reserved outcome paragraph** in which the instance finished (`Dedans`, `Dehors`, `Detail`, `Portee`, `PariTenu`…); an internal Jump or a Worker called in the instance does not change the outcome. A **single named outcome** is allowed (`{A1}( $Mesure : "Portee" >> @Portee )`).

**Outcome not cited.** An outcome that is not cited **continues**: execution moves to the step written after the call. After a 00 of `{Within}`, the instance has no outcome paragraph: the caller may write an outcome named `"NonEtabli"`, which receives this 00 (with a `Decidable` criterion, this 00 is an execution error and the route is not taken); without it, execution continues after the call.

**Empty outcome.** An outcome that only hands back control is written empty, reduced to its header (`[A1.Dehors]`). An empty `[A.B]` header is read according to where it stands: in an instance, it is an outcome that hands back control; elsewhere, it is a group header.

**Linear form of `{Within}` in bits.** The compiler writes the Linear form of `{Within}` in bits: the two Checks have no `@SiTenu`; a held Check sets the bit of its position (left Dedans, right Dehors), not held, it leaves it at 0; no Goto leaves before both bits are set; the mask then routes, through Jumps within the instance: 01 `Dehors`, 11 `Incertain`, 10 `Dedans`, 00 implicit “not established” Return (or execution error if the criterion is `Decidable`).

**Fork of two Checks with `@SiTenu` closed by a Sync.** This form is still allowed: each `@SiTenu` is a Call whose return goes to the Sync; a held Check sets its bit and calls its `@SiTenu`, not held, it sets 0 and delivers nothing; only the mask routes, execution never leaves the Fork through a `@SiTenu`. The compiler issues a warning that recommends writing a `{Within}`.

**Reduction rule of routing.** Exclusive routing is a **Construct**, not a primitive: it reduces to the Fork of two Checks, to the Sync `+` and to the Jumps of the instance (§5.7). (1) Both Checks are evaluated before any route is taken: this is the evaluation barrier.

(2) The Sync `+` of the two verdicts returns the two-bit mask: left bit, the Held side (For, Dedans, proof); right bit, the Opposable side (Against, Dehors, refutation); the Held side is always written in the left branch. (3) The mask is read by position, in reflected binary: four routes, 00, 01, 11, 10 (`{Dunn}`); three routes, 01, 11, 10, the 00 handing back control without an outcome (`{Within}`). `{Guess}` has no Sync: each branch carries its Check and its Jump; the 00 goes to the backstop `PariNonEtabli`, the 11 is an execution error (§10bis.10). (4) Only one route is taken. No other form opens multiple routes.

Routing is **exclusive**. The routes of `{Within}` are read as follows:

| Mask | Verdict | Outcome of `{Within}` | Written |
|---|---|---|---|
| 00 | not established | none: implicit “not established” Return | the caller's `"NonEtabli"` route, if it is written; otherwise, the caller continues after its routing |
| 01 | Dehors (outside) | `Dehors` | at the Manifest Writer's choice |
| 11 | Uncertain, in the detail (B3) | `Incertain`, or by default `Detail` | Digg (Specify), in the caller |
| 11 | Uncertain, in the reach (B4) | `Incertain`, or by default `Portee` | Fly (Generalize), in the caller |
| 10 | Dedans (inside) | `Dedans` | at the writer's choice |

**Relaunches of the Surprise.** B3 and B4 are the relaunches of the Surprise (11) of `{Within}`: the frontier, where inside and outside hold together. Incertain (uncertain) has a single meaning throughout the Book: the state 11.

**Default for the 11.** A `{Within}` whose writer does not write the `Incertain` paragraph follows the default: a judgment on the `Critere_Detail` paragraph of the instance; held, the outcome is `Detail`; otherwise, `Portee`. If neither `Incertain` nor `Critere_Detail` is written, it is a compile-time error: the writer writes `Critere_Detail`. This judgment is an exception to the Choice of Check (§3.2).

**Detail or reach.** The criterion that distinguishes detail from reach is written by the writer; the spec does not fix it. The `Portee` (reach) exit means “detail not established”: it is never a refutation (R0).

**Digg and Fly in the caller.** Digg and Fly are written in the caller, in the paragraph targeted by the route: a thermal jump does not leave an instance (§5.7); no implicit control (§2bis).

**Rules of routing.** An exclusive routing carries no Sync operator. An explicit Check precedes any routing; a Worker is not an implicit Check. `{Dunn}` and `{Within}` count as an explicit Check: they are Forks of two Checks (§10bis.13, §10bis.15). The outcomes 00 (Frustration) and 11 (Surprise) of `{Dunn}` relaunch or route internally (§10bis.13). Checks: §4.7.

Example (routing by `{Within}`; the statement is written at the call, the outcomes are named; the 11 follows the default, `Critere_Detail` decides between `Detail` and `Portee`; the caller routes on the outcome, Digg and Fly are written in the caller; the outcome `Dedans`, not cited, continues to `A`):

```lia
Code(Ex_Aiguillage) {
    version: "0.4.0",
    lia: "1.0.2",
    intention: Analytique
}

[Workers]
    W0 : Observation
    W1 : Analyse
    W2 : Etude
    W3 : Contre_Etude
    A : Attention

[Constructs]
[Within.Aiguillage]
[Aiguillage.Critere]
    W2
[Aiguillage.Critere_Dehors]
    W2
[Aiguillage.Dedans]
[Aiguillage.Dehors]
[Aiguillage.Critere_Detail]
    W2
[Aiguillage.Detail]
[Aiguillage.Portee]

[Pipeline]
    W0 >> W1 >> {Aiguillage}( "The known factors explain everything" : "Dehors" >> @Suite.Contre, "Detail" >> @Suite.Creuser, "Portee" >> @Suite.Elever )
    >> A
[Suite.Contre]
    W3 >> A
[Suite.Creuser]
    Digg(@Suite.Reprise)
[Suite.Elever]
    Fly(@Suite.Reprise)
[Suite.Reprise]
    W1 >> A
```

Linear form of the instance `Aiguillage`, written by the compiler (the statement received from the call at the head; bits set by the two Checks, Sync `+`, then Jumps within the instance; the 00 hands back control without an outcome; on the 11, the default judges `$Enonce` on `Critere_Detail` and finishes in `Detail` or in `Portee`):

```
$Enonce = "The known factors explain everything" >> |{ Check("$Enonce tient @Critere") : Check("$Enonce tient @Critere_Dehors") } + >> |{ @Dehors : @Incertain : @Dedans }

[Aiguillage.Incertain], written by the compiler (default for the 11):
Check( $Enonce : @Critere_Detail : @Detail ) >> @Portee
```

### 5.6 Termination, Calling Frame, Re-entrance

- **Termination.** After an `@I` is exhausted, the result is “not established” in the calling frame, without Go. A loop is closed by `>> !` (convergence) or by exhaustion of the shared thermal budget D1, which remains a bound even when the expenditure in instructions has no ceiling (§5.2). Each jump is an instruction and consumes one unit of D1. `!` alone does not guarantee termination.
- **Shared D1 budget.** The thermal budget D1 is shared among all the entries: Jumps (§5.7), resumptions (§5.8), child manifests (§5.9).
- **Calling frame.** The “not established” stays in the calling frame, which decides what to do with it. No automatic propagation upward.
- **Error in a nested Construct.** A RunTime Error raised in a nested Construct is caught by **no** enclosing Construct: it **stops the Book** and is recorded in the trace. It is never turned into “not established” (00). The implicit Return of an instance applies only to a normal termination.
- **Re-entrance.** LIA-Code is re-entrant (cf. §7.8, re-entrance and recursive form): the Paragraphs, the Chapters and the Books themselves. Re-entrance is strict (§5.11).

### 5.7 Labels, Jumps, Goto and Call

**What the spec describes.** The spec describes only the observable properties; path resolution, Jumps and the consumption of D1 are mechanisms of the compiler (§15bis).

- **Continuation label.** The string that follows `>>` is a continuation label.
- **Reach of the jumps.**

| Label | Jump | Reach |
|---|---|---|
| `@Label` | Jump | within the current paragraph; in a Construct instance, within the instance |
| `@Paragraph`, `@Chapter.Paragraph` | Long Jump | to the start of another Paragraph of the current Book |
| `@Book::Chapter.Paragraph` | Far Jump | changes the Master Manifest (§5.9) |

**Writing the label.** The label is written without quotation marks. `::` separates the Book from the path; `.` separates the levels of the path, which follows the tree of sections (at most 8 levels, §4.1). The Far Jump implies a change of Book: a label written with the name of the current Book, `@<Book>::Chapter.Paragraph` where `<Book>` is the name in `Code(…)`, remains a Long Jump. The name of the Book is written strictly as it stands, case included: `@livre::Chapter.Paragraph` does not designate the Book `Book`.

**Path without `::`.** A path of two or more levels, without `::`, is always read in the tree of sections of the current Book (Long Jump), never as a Book name followed by a path.

- **Short label.** The Manifest Writer writes the short name; the section prefix remains internal to the compiler (§2bis). In a Construct, a short label is local to the instance: a Goto to a label of the instance is a Jump, allowed. Outside a Construct, a short label is resolved **from the current chapter up to the Book**: first the current paragraph (Jump), then the current chapter, then the Book (Long Jump).

  If several paragraphs with the same short name are visible at the same level, it is a compile-time error: the writer writes the long name. LIA-Composer offers the writer a choice among the possible paths.
- **Target of a Long Jump.** A Long Jump always targets the **start of a Paragraph**. A label inside another Paragraph or inside a Construct instance is a compile-time error. An instance is never entered by a jump: it is called (§10bis.0).
- **Leaving an instance.** A Construct instance counts as a single Paragraph. A Jump to a label of the instance is allowed. A Long Jump, a Far Jump or a thermal jump (`Digg(@…)`, `Fly(@…)`) written in an instance and targeting the outside is a compile-time error; an internal thermal jump remains allowed. The instance hands back control through its implicit Return, and the caller routes on the outcome (§5.5).
- **Simple Jump.** The simple Jump is a discrete Check followed by a Goto: a binary choice on a **discrete and decidable** condition, in the same Context: `Check( $V : @Comparaison : @SiTenu )` (§3.2). The semantic Check, `{Within}` and `{Dunn}` belong to reasoning (§5.5). Jumps replace any “jump forward”: one targets a label, forward or backward.

- **After a Flow.** After a Flow may come another reflection (globule), an attractor (`!`) or a point of Attention (A).
- **Goto and Call.** The position of the label decides, as in CMD. A label as the **last step** of a pipeline, or alone in a routing route, is a **Goto**: execution continues in the targeted section, without return. A label **followed by `>>`** is a **Call**: the targeted section executes, then execution returns to the calling frame (implicit Return at the end of the paragraph), and its result passes to the next step (`@Liens >> W3`: W3 receives the result of Liens). A round trip is always written this way; at most 8 Calls may be nested. No new syntax.
- **Construct.** The call of a Construct, `{A1}( … )`, is always a **Call**, even as the last step (§10bis.0).
- **Label in a Fork closed by a Sync.** In a Fork closed by a Sync operator, a branch reduced to a label counts as a **Call**: the targeted paragraph executes and returns, and the Sync operates on the **content that each Call brings back on return**. The return is an **implicit Return at the end of the called paragraph**: no Return keyword is written.

  Without a Sync, `|{ @… : @… }` remains a **routing**: each route is a Goto, nothing returns. This clarifies the Goto and Call rule above. **In a Fork closed by a Sync, each branch returns to the Sync, whatever path it takes.** A step written after a Call in the branch, filled outcome slot included, is played before the Sync.
- **Fork without Sync of Checks.** In a Fork without Sync whose branches are two Checks (Linear form of `{Guess}`, §10bis.10), each branch is a Jump within the instance: a branch whose Check holds leaves for its outcome and does not return to the Fork. Both Checks are evaluated before a Jump leaves (evaluation barrier). At most one Jump leaves; if both Checks hold, it is an execution error. The continuation of the Fork, the backstop, is reached only if no Jump has left.
**Content of a Call.** The content brought back by a Call is the output of the last step of the called paragraph; in a Fork branch closed by a Sync, a called paragraph that ends in a Goto returns to the Sync all the same: if `Revoir` ends with `>> @Archiver`, it is the end of `Archiver` that returns; the content brought back is the output of the last step of the last paragraph reached.
- **Check exit to a Worker.** Outside a Construct, a Check exit written to a Worker, bare action (`W2`) or Worker with a body (`[Workers.X]`), is a **Goto**, without return: the Worker returns its answer, then the **current frame ends** through the implicit Return; nothing resumes in the flow after the exit.

  In a Fork branch closed by a Sync, the branch returns to the Sync (above). A route on the outcome of a Construct, like a slot of the call, carries only a label: to play a Worker on an outcome, one targets a Paragraph that calls it.

  Exception to the Check exit to a Worker: `W2 ! >> @Suite` is still written and allowed: the Worker answers, then Goto to the continuation, which prevails over the end of the frame; it is the Singularity (R5f), which allows the contraction of the Context and state transitions.
- **Check exit as a thermal jump.** Outside a Construct, a `Digg(@P)` or `Fly(@P)` exit is a **Goto**, like an exit to a Worker: paragraph P is taken up again at a changed ΔT, nothing resumes after the Check; the exception `! >> @Suite` also applies; in a Fork branch closed by a Sync, the branch returns to the Sync. In v1.0.1, the v1.0.1 rule stands: action = Call, then continuation.
- **Calls that return a value.** The following remain Calls: a Worker in the flow (`W1 >> W2`, the output of W1 enters W2), the Transaction (from the message `$Prompt` to the answer `$Answer`, §5bis.1), the assigned pipe, and a label branch of a Fork closed by a Sync. In an outcome of a Construct, a Worker is a Call that returns into the instance (§10bis.0).
- **Assigned pipe.** `$Name = [ $Question >> W6 >> W7 >> W8 ]` assigns the output of the pipe to the variable: the output of W6 enters W7, that of W7 enters W8, and the answer of W8, discrete or semantic, becomes the value of `$Name`. The pipe is a Call. The brackets group a part of the equation, which is thus expressed in Linear form (traceability, replay). The hyphen does not enter a name (`$W6_W8_Pipe`).
- **Unique name.** A name already defined in the Constructs and the other equations (section, label, Worker, variable, name of a Construct instance) cannot be redefined in its scope: a second definition is an error (§4.7, §5.11).
- **Cost.** Each jump, Jump, Long Jump or Far Jump, is an instruction: it consumes one unit of the shared D1 budget, like any executed step (§5.2). The number of jumps is **bounded**: the default value of this bound is given by the compiler's CookBook; a loop of Gotos is therefore finite.

Example (Call then Goto; short labels resolved in the Book):

```lia
Code(Ex_Goto_Call) {
    version: "0.2.0",
    lia: "1.0.2",
    intention: Technique
}

[Workers]
    W0 : Observation
    W3 : Synthese
    W5 : Etude
    A : Attention

[Pipeline]
    W0 >> @Liens >> W3 >> @Suite
[Analyse.Liens]
    W5
[Analyse.Suite]
    A
```

Example (Far Jump: validated provisionally, checked at the child's Compute):

```lia
Code(Ex_Far_Jump) {
    version: "0.2.0",
    lia: "1.0.2",
    intention: Analytique
}

[Workers]
    W0 : Observation
    W1 : Analyse

[Pipeline]
    W0 >> W1 >> @Autre_Livre::Raisonnement.Suite
```

Example (assigned pipe; the answer of W8 becomes the value of `$Reponse`, then A receives it):

```lia
Code(Ex_Pipe_Affecte) {
    version: "0.1.0",
    lia: "1.0.2",
    intention: Technique
}

[Workers]
    W6 : Analyse
    W7 : Synthese
    W8 : Jugement
    A : Attention

[Pipeline]
    $Question = "Is the cycle closed?"
    >> $Reponse = [ $Question >> W6 >> W7 >> W8 ]
    >> A
```

### 5.8 Challenge at Every Closing

**Rule.** In a complex equation, the expected result may be challenged at every closing of a grouping, in the form finding: decision (Digg or Fly). A resumption goes back to the opening of the closed grouping: `<< Digg[finding]` goes back to the last reflection with more rigor, `<< Fly[finding]` with more imagination. The label of the opening is associated by the compiler (§15bis); it is not written. Each resumption consumes the shared D1 budget.

**Nature of the finding.** Discrete finding: on the closing. Semantic finding: `{Within}` and its routing (§5.5), or `{Dunn}` (§10bis.13), Digg and Fly being written in routes B3 and B4.

Linear form (§4.2): `{ … } << Digg[finding]` has the Linear form `{ … } << [finding && D<0]`; `{ … } << Fly[finding]` has `{ … } << [finding && D>0]`.

Example:

```lia
Code(Ex_Remise_En_Cause) {
    version: "0.2.0",
    lia: "1.0.2",
    intention: Analytique
}

[Metrics]
    Divg : divergence_argumentative
[Constraints]
    tau : Solidity threshold : float : range[0,1] = 0.7
    eps : Divergence threshold : float : range[0,1] = 0.2
[Globales]
    Conf : Solidity of the result : float : range[0,1]

[Workers]
    W1 : Analyse
    W2 : Synthese
    W3 : Etude
    A : Attention

[Pipeline]
    { { W1 >> W2 } << Digg[$Conf < $tau] >> W3 } << Fly[Divg(W3, W2) > $eps] >> A
```

### 5.9 Chapters, Domains, Books

**Chapters.** A chapter works in the current Context. A complex equation is divided into chapters that do not necessarily follow one another. A chapter can be seen as a Globule or an Agent.

**Domains.** Changing Book is the only way to change Domain. `@I{D::C}` is the form that opens the unforeseen; the Far Jump `@Book::…` is the one that leads to the foreseen (§5.10). Jump and Long Jump stay in the current Domain.

**Book and child manifest.**
- The child manifest is an executable Manifest: it always contains Compute and Go; the parent waits for the result or continues with OnFinalize (EDM, §15).
- The child manifest is written in the section targeted by the label; a missing section causes the Book to be refused.
- The child of a Far Jump is subject to the constraints, knowledge and context of the parent: it reads everything that has **Global scope** in the parent (Constants and Globals), **never its locals**; it reads the parent's Globals and never writes them (compile-time error); its own Globals do not travel back up; the result of its `Go` arrives at the step written after the Far Jump (`@Enfant::Etude.Debut >> W3`: the parent launches the child, waits for the end of its `Go`, and W3 receives its result; this is not a Far Call). It does not declare a Global with the name of a Global of the parent, unless identically declared (§5.11).
- A non-validated manifest is never recorded as active in the DNA; validated and tested, it moves to the Immutable Zone and its `@` becomes referenceable.
- The child consumes the shared D1 budget of the Working Set.
- A failure of the child at Compute is traced for correction: child manifest, PUID, place.

The failed child does not enter the chain; the targeted paragraph returns “not established”.

### 5.10 Foreseen and Unforeseen

**Definitions.**
- **Declared**: belongs to the lexicon of the Manifest.
- **Foreseen**: declared and named in the text outside a target of `@I` (`C(X)`, Turn, branch of a relational Fork).
- **Unforeseen**: declared, not foreseen.

**The foreseen through Jumps.** Jumps lead only to the foreseen; only `@I` opens the unforeseen. `@I{C}` on a foreseen C is a reducible Construct; on an unforeseen C, it is not a Construct: it is the primitive `@I`, which opens the unforeseen (§10bis.12). LIA-Composer identifies what is missing and what is not consumed.

### 5.11 Working Set and Memory

**Watertightness.** Paragraph, Construct and Chapter are watertight with respect to one another: `@Label` and locals are accessible only to the Paragraph that contains them. No local crosses a Paragraph, neither by its short name nor by its full name.

**What crosses the wall.** Only the following data pass from one Paragraph to another, and nothing else:
- the **Constants** and the **WORMs** (`[Constraints]`), read throughout the Manifest and its children; a WORM is assigned only once;
- the **Globals** (`[Globales]`), read everywhere by their short name; outside a Construct, they are written directly; in a Construct, only through `export:`;
- on entry to a **Construct**, the statements and criteria of its call; a `$Name` that is passed is read only; on exit, what its `export:` names;
- on return from a **Tool** function, its exported Global;
- on return from a **child Book** launched by Far Jump, the result of its `Go`, and that alone: neither its `export:` nor its Globals travel back up.

**No Far Call.** A Call never leaves the Manifest that issues it: the Constructs of a Book are local to it, and a Tool function runs within the caller's execution. A Far Jump followed by `>>` is not a Far Call: in `@Enfant::Etude.Debut >> W3`, the parent launches the child, waits for the end of its `Go`, and W3 receives its result.

- **Working Set.** The Working Set is the lineage of PUIDs issuing from the Master Manifest, Far Jump and `@I{D::C}` included. The Globals are attached to it. The compiler uses it to disambiguate names; the PUID does not appear in the code.
- **Sharing.** Globals are read throughout the Working Set; a child Book reads those of the parent and never writes them.
- **Strict re-entrance.** Books themselves are re-entrant. A child Book launched twice by Far Jump has, at each launch, its own `[Globales]`, and returns to the parent only the result of its `Go`: neither its `export:` nor its Globals travel back up; one launch does not pollute the other.

**Three kinds of data.** The place and form of the declaration give the kind:
- a **Constant** is declared in `[Constraints]` with its value; it is global to the Manifest and to its children; it is assigned **once only per execution of the Book**; a second assignment in the same execution is an error. Two executions of the same Book (a Master and its witness, for example) each have their own Constants;
- a **WORM** (Write Once Read Many) is declared in `[Constraints]` without a value; global to the Manifest and to its children, it is assigned at Run once only, like a Global (“Writing a Global”, below), then read like a Constant. Read before its assignment: RunTime Error; assigned twice: error; declared and never assigned in the Book: compile-time error;
- a **Variable** (Write Many Read Many) is declared explicitly in `[Globales]`, with or without a value, or implicitly and locally to the Paragraph by its first assignment; it accepts several assignments.

**Value of a Constant.** A Constant receives its value on its declaration line; assigning it elsewhere is a second assignment, hence an error.

**WORMs and thresholds.** Assigning a declared WORM is not a second declaration. Every threshold compared by a criterion is a Constant (§4.5).

- **Unique name.** A name is declared **only once in its scope** (Global or local). Two watertight Paragraphs may each have their own local with the same name. A local does not reuse the name of a Constant or of a Global. Redeclaring the same `$Name` in its scope is an error; reassigning a Variable does not redeclare it.

  Replaying a paragraph (two Calls) is not a new declaration: the local memory starts empty again at each entry. The `$Pari` of a `{Guess}` is the reserved local that receives the statement of the call (§10bis.0): the rule targets only the names written by the Manifest Writer.
- **Local declaration.** There is no declaration keyword: a local variable is implicitly declared by its first assignment `$Name = value`. The compiler obtains its full name through the internal instruction **`WhereAmI`**, which returns `Chapter.Paragraph`, to which it concatenates the name of the variable: `$Name` written in `[Analyse.Liens]` has the full name `$Analyse.Liens.Name`.

  This full name is the **internal** name of the local, kept by the Composer, the compiler and the trace to distinguish two locals with the same short name; it is neither something the writer writes nor a means of reading between Paragraphs. A Construct instance counts as a single Paragraph: every local of the instance is unique in it and valid throughout the instance.
- **Scope.** **No local crosses a Paragraph**, neither by its short name nor by its full name: only Globals and Constants cross. Globals are read by their **short name** everywhere: they are unique within the scope of the Manifest and its children. `[Constraints]` apply to the whole Manifest, `[Globales]` to all the Chapters of the Book. Reading the local of another Paragraph, even by its full name, is an error.
- **Names in a Check.** In `Check( $V : @Comparaison : @SiTenu )`, `$V` and what `@Comparaison` compares are resolved in the Paragraph where the Check is written, not in the paragraph of the criterion; for the Linear form of a called Construct, this Paragraph is the instance. A variable that is neither a local of this Paragraph, nor a Global, nor a Constant is a **compile-time error**, before any Run. This is not the RunTime Error of a variable that is declared but has no value at Run (§3.2, §5.2).
- **Locality to the Book.** Definitions remain local to the Book: `$Book::Chapter.Paragraph.Variable` is an error. A child Book launched by Far Jump reads what has Global scope in the parent, writes its own Globals and returns only the result of its `Go`; this result arrives at the step written after the Far Jump.
- **Downward visibility.** A Global of the Book is seen by the whole Book: Chapters, Paragraphs and Constructs.
- **Workers.** A simple Worker is declared by one line under the system chapter `[Workers]`: `W1 : Facteurs_Connus` (name, then role). A Worker with a body is declared by its single `[Workers.Name]` paragraph, with no line under `[Workers]`. Declaring a Worker both ways is an error.

  A Worker is a Paragraph, like a Construct; its definitions are local; it **belongs to the Manifest**: its short name is reserved for the Manifest and everything it contains, with a single role; another Manifest of the Book may reuse the same short name for another role.

  A Worker whose realization is outside the spec (Search, Get…) has as its role just the name of its type. LIA-Composer displays the summary of all the Workers.

**Writing a Global.**
- **Outside a Construct.** A Global or a WORM is written **directly**, by the step `$Name = value`, in the Paragraph that writes it; the write is seen **immediately**: a Paragraph called just after reads the new value. `export:` in a Paragraph that is not a Construct is a compile-time error; the message says that `export:` is reserved for Constructs.
- **In a Construct.** What leaves a Construct leaves through **`export:`**, written in the header of its instance (§10bis.0): it is the only means of returning values on return from a Construct. Writing a Global or a WORM in a Construct without `export:` naming it is a compile-time error.

  In an instance that carries `export: [Score]`, `$Score = …` writes the **Global** `Score`, not a local with the same name; `$Score` is therefore not declared there as a local. Within the instance, `$Score` is read back with its **new value**; the other Paragraphs see the changed Global only on **exit** from the instance (implicit Return).
- **`[Pipeline]`.** The main pipeline only calls: it writes no Global and no WORM; it calls Paragraphs that write. An assignment of a Global or a WORM in `[Pipeline]` is a compile-time error.
- **Exit by Goto.** The write exported by a Construct applies on exit from the instance; an exit by Goto (jump of a held Check, routing route, slot of the call that carries a label) is one: the targeted paragraph reads the new value. In a Fork branch, an exported Global is only a proposal, written at the Sync (Concurrent exports); outside a Construct, a Fork branch writes neither a Global nor a WORM: assignment happens after the Sync, from what the Sync returns (GF3).
- **Nested export** (Constructs). As long as the caller, which has written an exported Global, has not exited, the Paragraphs that it calls (Call) read the earlier value; the caller reads back its own value; on its exit, its write prevails, and that of a callee that exited in the meantime is overwritten.
- **Trace.** Each assignment of a Variable is recorded in the trace (§5.2).
- **Identity.** Same name = same Global; identical declarations are required (§4.7). A child Book does not declare a Global with the name of a Global of the parent: it is a compile-time error, unless the declaration is **identical** (name, type, Constant or Variable nature); it then designates the parent's Global, and not a second one: the child reads it, it does not write it. A Constant of `[Constraints]` with the same name as a Constant of the parent follows the same rule.
- **Concurrent exports.** Outside a Construct, a Fork branch writes neither a Global nor a WORM: assignment happens after the Sync, from what the Sync returns. **The Fork is local, like a Construct**: everything that takes place in a branch is local to that branch; the Fork remains one of the 25 primitives.

  A Global exported in a branch is only a **proposal**, invisible to the other branches, which read the old value; the Sync collects the proposals and processes them with its operator; the Global is written once only, at the Sync: in `|{ {Achat}( … ) : {Vente}( … ) } * >> A`, `Score` receives the chosen value.

  If several branches propose the same Global and the operator cannot return a value of its type (`} +` on two `float`), it is a compile-time error; the Writer chooses another operator (`} *`). The results of asynchronous children are received in order of arrival and traced with the PUID.

---

## 5bis. Unit of Reasoning: Worker, Globule, Assembly

### 5bis.1 Recursive Definition

**Definition 5bis.1 (Unit of Reasoning).** A unit U is defined recursively:

(a) **Atomic case (Worker).** U = a LIA-Code equation forming a whole and indivisible reasoning. The Worker is the atom: it cannot be cut without losing the semantics.

(b) **Composite case (Globule).** U = a pipeline of Workers or of Globules, bearing identity (PUID), intention, DCIA phase.

(c) **Structured case (Assembly).** U = a group of Globules forming a coherent structured reasoning, encapsulated in one or more Manifests.

(d) **Recursive case.** Every Assembly can be treated as a Worker in a higher-order Assembly.

The depth of recursion determines the order of magnitude of the target, not the nature of the unit. Definition invariant under change of scale (P3, Fractality).

**Remark.** Worker, Globule, Assembly are not three types; they are three scales of the same object.

**Transaction.** A Transaction is everything that goes from a message transmitted to the Agent (`$Prompt`) to its answer (`$Answer`): it is what passes through a Worker. A Worker may contain an Agent.

**Computation and action (GF4).** The grammar has no arithmetic: `+ - * /` keep their sole meaning of composition. A computation (`$n = $n + 1`) goes through a **deterministic Worker** that returns the value. A deterministic Worker that **acts** (a command, an effect on a machine) is allowed only in a **Tool** (`[Tool.Name]`, §10.7), in a separate Tool Manifest, never in a reasoning Book.

### 5bis.2 Locality of Workers

- **Internal Worker**: defined in the current Manifest.
- **External Worker**: referenced through external addressing. Black box, only its signature (input/output) is known.

**Replaceability property (W2).** A Worker can be replaced by another Worker or by a Globule with the same signature, without modifying the enclosing reasoning. Polymorphism applied to reasoning.

### 5bis.3 Class of a Unit of Reasoning

**Definition 5bis.2 (Class).**

```
C(U) = 0                     if U is a Worker (atomic)
C(U) = 1 + max(C(U_i))      for U = composition of {U_1,...,U_n}
```

The class determines:

(a) **Temporal horizon of correlation.** Class 0 = instantaneous; Class 1 = short window; Class 2 = long time.

(b) **Depth of listening.** The higher the Class, the weaker the signals the unit detects. It is the number of Workers, not their individual weight, that determines the detection capacity.

(c) **Signal/silence inversion.**

```
Class 0: listens to the SIGNAL    ("I hear something")
Class 1: listens to the NOISE     ("I hear noise in the signal")
Class 2: listens to the SILENCE   ("I hear what makes no noise")
Class 3: listens to the ABSENCE   ("I hear what SHOULD make noise and does not")
```

**Absence (R7).** Absence is a **finding** only if the expectation is **declared** (its source, its window). Without a declared expectation, absence is **not established**: one does not know, one refutes nothing.

### 5bis.4 Cardinality and Detection Capacity

**Proposition 5bis.1.** Let G be a Globule containing W = {w_1,...,w_n}.
- |W| = 1: detection of strong signals only.
- |W| > 1: detection of weak signals by composition. The Sync operator (`-`, `+`, `*`, `/`) determines the strategy.
- To detect a signal of level ε: |W| ≥ f(1/ε) Workers.

**Consequence.** It is the Class of the Globule, not the power of its individual Workers, that determines the depth of detection.

> §5bis.5 (security application) and §5bis.6 (assignment of agents by Class) belong to the application domain and to the architecture; see the Security / Architecture document. Outside the formal scope.

---

## 6. The Shump: Inter-Globule Synapse

### 6.1 Taxonomy

| Type | Symbol | Condition | Effect |
|------|---------|-----------|-------|
| **shump+** | `>>` | (none) | Flow forward. |
| **shump- (cold)** | `<< D<0` | D < 0 | Digg. Introspection. |
| **shump- (hot)** | `<< D>0` | D > 0 | Fly. Extraspection. |
| **shump- (neutral)** | `<< D=0, R=n` | D = 0 | Reframe. Pure recursion @N. |
| **shump-I** | `@I` | (none) | Rotate. Intention recursion = Delirium. |
| **shump-I(p)** | `@(-n+n)` | (none) | Parametric rotation. |
| **shump-I(!)** | `@!N` | (none) | Intent-Force. Intention lock. |

### 6.2 Scope and Fork

```
{ W3 @I }               →  Rotate applied to W3 alone (simple scope)
|{ W4 << D<0 : W3 @I }   →  W4/Digg and W3/Rotate in parallel (forked scope)
```

**Rule:** `>>` is always sequential, everywhere. Parallelism exists only in `|{}`. The `:` is the **element separator**, wherever a list or a pair appears: `|{}` branches, `@C()` contexts, `[Doubt]` entries, elements of `Check`, meta fields, headers; in the call of a Construct, it separates the statements from the outcomes (§10bis.0).

**Guarantor of non-commutativity.** `>>` is the guarantor of the non-commutativity of the algebra of reasoning: `A >> B` is not `B >> A`, because the output of A becomes the input of B (§6.4). The order written is the order of the reasoning. On it rest the two-step doubt (§7.7), the sequential Digg/Fly Constructs (§10bis.14) and the anteriority of the wager of `{Guess}` (§10bis.10).

Other sources of order: the Sync operator `*`, also non-commutative (§7.2), and the Singularity `!`, which acts on what precedes it: `A >> ! >> B` is not `A >> B >> !` (§3.1).

### 6.3 Fundamental Property

The delta D is a **multiple of the thermal quantum** `δT = 0.15` (the step of the discrete spectrum, §8.2/§8.4), neither divided nor normalized. If `D = -0.15`, the temperature goes down one level (0.15).

### 6.4 Formal Algebraic Notation (4D Shump-)

The shump- operator admits a parametric signature with four dimensions:

```
Shump-(target, {x, y, p, r})
```

| Parameter | Semantics | Domain |
|---|---|---|
| **x** = ΔT | Retroactive temporal offset (thermal delta) | signed: ΔT<0 cool, ΔT>0 heat, ΔT=0 reframe |
| **y** = Intention | Semantic target (among the 7 DCIA Intentions) | {Analytique … Delirium} |
| **p** = Context | Horizon envelope | identifier of a declared Context |
| **r** = Role | Role given to the Agent in its Admonition; its identity does not change | Role identifier |

**Admonition.** The Admonition is the word that tells an Agent who it is and what Role it holds, before any question (“You act as…”). Both the Role and the identity are contained in it. Once uttered, it can be neither ignored nor bypassed: it permanently transforms the Agent that receives it.

The Admonition fixes the Agent's identity, its Role and its remit: what it can do, and what it is free to decide alone. The identity is permanent; the Role and the remit change only by re-spawn, never by the Agent's own doing. This is why the Role is neither swept nor modulated: to doubt the Role (R axis) is to re-spawn the Agent under the Admonition found. Its identity remains the same; its Role and its remit are those of the Admonition found (§10bis.9).

**Synthetic form:**

| Notation | Linear form | Semantics |
|---|---|---|
| `W << D<0` | `Shump-(W, {ΔT<0, ·, ·, ·})` | Pure Digg |
| `W << D>0` | `Shump-(W, {ΔT>0, ·, ·, ·})` | Pure Fly |
| `W @N` | `Shump-(W, {ΔT=0, ·, ·, ·}) × N` | Reframe |
| `W @(-n+n)` | `Shump-(W, {ΔT=0, y from -n to +n, ·, ·})` | Rotate |
| `W @C(c1:c2)` | `Shump-(W, {ΔT=0, ·, p = c1 or c2, ·})` | Turn |
| `W @!N` | `Shump-(W, {ΔT=0, y=N, ·, ·})` | Intent-Force |
| `^ R \|{ roles }` (re-spawn) | `Shump-(W, {ΔT=0, ·, ·, r=_})` | Re-spawn under the Admonition found (compiler operation, §10bis.9) |

This 4D notation **unifies all the shump- operators**: Digg, Fly, Reframe, Rotate, Turn, Intent-Force are special cases of `Shump-(target, {x, y, p, r})`. The r axis (Role) has no primitive of its own: it moves only through the re-spawn of the relational `{Doubt}` on the R axis. Cardinality unchanged.

**Transmission (`S(k) -> E(k+1)`): the direction of the synapse.** The 4D signature fixes the *setting* of the Shump; the **transmission** fixes its *direction*. Two values, no new primitive:

| Direction | Notation | Effect |
|---|---|---|
| **Shump+ (forward)** | `>>` | Transmission `S(k) -> E(k+1)`: the output S of the current globule feeds the **input** of the downstream globule. Inter-globule Flow. |
| **Shump- (back)** | `<<` / `@` | Return on itself: the globule re-injects into its own input (feedback). No downstream globule is fed as long as the return has not converged. |

All the `<<` / `@` of §6.1 are **returns** onto the same globule; only `>>` **transmits** the output downstream (`S(k) -> E(k+1)`). The direction is orthogonal to the setting `{x, y, p, r}`: a Shump- is **set** (dial, below), a Shump+ **transmits**.

> **Extent.** `E(k+1)` designates the **input domain** of the downstream globule (in the *by-type* sense, signature `E -> S`, §7.9.1), **not** the indexing domain of a Fork. **Axiom O** (§7.5: no type common to E and to S) concerns only the latter; the term **coordinate** remains reserved for the `~`/`^` route. The transmission `>>` is the **composition** of two signatures `E -> S`, without type conflict.

**Dial: the direction of correction, not the flow.** Inside a Shump- (return), the **dial** sets the **direction** of the correction, independently of the flow. It has two notches, **invariant from one axis to another**:

| Notch | Thermal axis (`x = ΔT`) | Relational axes (Context, Intention, Role, on E) |
|---|---|---|
| **Focus** (narrow) | `Digg` (`ΔT<0`, cool) | `^` Convergence (argmin Divg) |
| **Generalize** (widen) | `Fly` (`ΔT>0`, heat) | `~` Divergence (argmax Divg) |

*Focus* and *generalize* are the two notches of the direction of correction: the dial is the **same** setting operation, whether the axis is thermal (the `ΔT` of the signature) or relational (`^` / `~` on E, §7.5). It does not steer the flow (transmission), it steers the **return**.

Transmission and dial are **readings** of the Shump signature, not elements of the lexicon: cardinality **25** unchanged. *Focus* is the **name of the notch**; *Specify* is the **verb of the primitive** `^` (§3.3bis): same direction.

### 6.5 Contraction W@[op]: Compact Notation

```
W@[op]   ≡   |{ W : W variation } op
         ≡   Shump-(W, {ΔT=0, y=spectrum, p=·, r=·}) >> Sync op
```

where `op` is one of the four operators `+`, `-`, `*`, `/`: in brackets after `W@`, bare after `}` (§3).

| Contracted notation | Linear form | Effect |
|---|---|---|
| `W@[+]` | `\|{ W : W @(-1+1) } +` | Union of the base W and its ±1 variation |
| `W@[-]` | `\|{ W : W @(-1+1) } -` | Intersection, what survives the variation |
| `W@[*]` | `\|{ W : W @(-1+1) } *` | Selection, best variant (Globule A) |
| `W@[/]` | `\|{ W : W @(-1+1) } /` | Difference, what distinguishes the variants |

**Pedagogical rule:** the Linear form must be presented **before** the contracted form. Understanding goes through explicit composition.

### 6.6 Targeted Shump-: Globule[Verb]

Every `Globule[Verb]` is a targeted Shump-:

```
Globule[Verb](object) ≡ object shump-(object, {x, y, p, r})
```

where the quadruplet (x, y, p, r) is derived from the thermal profile of the Globule and from the semantics of the Verb. Example: `G[Check](object) ≡ shump-(object, {0, verification, criteria_G, ·})`.

> The projection of governance (separation of powers, Montesquieu isomorphism) onto the Shump- notation is covered in the Architecture document. Outside the formal scope.

### 6.7 DCIA Phase A as Shumped Attention

```
A_classic(W1..Wn) = Σ softmax(Q·Ki)·Vi
A_shumped(W1..Wn) = Σ Wi with retro-shump if Wi insufficient
```

**Fundamental difference:** classical attention (Transformer) statically weights the heads; shumped attention (DCIA Phase A) retroactively applies a shump- to every head Wi that is insufficient according to the criteria of Globule A.

```
A = Σ Wi
    if Σ Wi unsatisfactory according to criteria_A:
        for each insufficient Wi: Wi' = shump-(Wi, {Δ_corrective, missing_criterion, context_A, ·})
        A = Σ Wi'
```

Phase A is not a passive aggregator; it is an adaptive attention mechanism that can re-trigger upstream computation.

**Recursive case (fractality of Phase A):**

```
A_fractal = |{ DCIA_1 : DCIA_2 : ... : DCIA_n } >> Sync
```

> §6.8 (genesis and lineage of the Shump: origin, maturation, cognitive bootstrap, patentability) and §6.9 (Shump ↔ AdaBOFT isomorphism and its consequences for architecture/patentability): see the Lineage and Architecture documents. Outside the formal scope.

---

## 7. Algebra of Reasoning: Composition and Relation Operators

### 7.1 Formal Definitions (composition)

Let A and B be two results of Globules:

```
A + B  =  what A and B report, everything kept              Union
A - B  =  what A and B both establish                       Intersection
A * B  =  the better of the two, judged by Globule Attention  Selection
A / B  =  what one establishes and the other does not       Difference
[E]    =  evaluate E with priority                          Priority
```

### 7.2 Properties

- `+`: commutative, associative; neutral element: the empty result
- `-`: commutative, associative
- `*`: NOT commutative (the order of presentation influences the judgment), associative if transitive
- `/`: commutative, associative; what the other result does not establish is recorded as **not established**, never as refuted (R6)

**Determinism of `} *`.** The closing Selection `} *` is **deterministic**: it follows the **order of declaration** of the branches (evaluation and tie-breaking in the order written). The same order breaks the ties of `~`/`^` (§7.5). Same principle as the **ordered family** (§7.3) and as **replayability** (Doctrine §2bis). It is a **semantic rule**; there is no grammar to change.

### 7.3 Composition of the Axes: Recursion vs Sweep

**Two regimes.** Three orthogonal axes, but **two regimes** (all three sequential; only the Fork `|{}` is parallel): `@N` (Reframe, Question axis) is a **recursion**, feedback Output(k)→Input(k+1), without accumulation, **×1**, and generates no family. `@C(...)` (Turn, Context axis) and `@(-n+n)` (Rotate, Intention axis) are **sweeps**, independent evaluations, accumulated results, **×k**.

**E axis.** The `E` axis of `~`/`^` is **not** defined by these sweeps: `E` is the **declared input domain** of the Fork (§3.3bis, §7.5).

> **Discriminant (exclusive).** Input feedback and output accumulation never coexist: Reframe feeds back without accumulating (×1); Turn/Rotate accumulate without feeding back (×k).
```
{ G @3 } @(-1+2)        =  Reframe(×1) · Rotate(4) → 4 sweep points
{ { G @3 } @(-1+2) } @C(Infrastructure:Tresorerie:Strategie)  =  Reframe(×1) · Rotate(4) · Turn(3) → 12 sweep points
```

**Frugal escalation.** Reframe refines G in a loop (×1); Rotate (Intention, **inner**) then Turn (Context, **outer**) sweep the refined G, the **expensive** (Context) enclosing the **cheap** (Intention): this is **frugal escalation** (§7.9.4). A sweep has **type** `E -> Family(S)` (the family is an **ordered** k-tuple indexed by the coordinates).

**Consumption of the family.** The family is consumed in **three typed ways**: **localized** by `^`/`~` (`Family -> coordinate`), **reduced** by a **declared** operator, written bare after the `)` of the sweep (`Family(S) -> S`, which reuses `+ - * /` but **is not** a Fork Sync; after a primitive `@I`, no reducer: compile-time error), or **measured**.

**Optional reduction.** The reduction is **optional**. This removes the apparent contradiction of a “Sync on a sweep”: a preserved sweep is not a Fork. The family is indexed by Context × Intention; the Question axis (Reframe) refines without adding a dimension.

### 7.5 Relation Operators: `~` Divergence, `^` Convergence

**Motivation (why two operators, and why this is not a symmetry).** `~` and `^` are not two independent primitives, one balancing the other: they are the **two extrema of one and the same field** of divergence `D(x) = max_{i≠j} Divg(Wi(x), Wj(x))` over the input space E, `~` locating its `argmax` (the coordinate where the branches diverge the most), `^` its `argmin` (the one where they agree the most).

**Fact of type.** Removing one would amount to keeping the maximum of a function while throwing away its minimum. Their joint existence therefore comes not from a need for symmetry but from a **fact of type**: both return a coordinate of E, which neither any composition operator (which returns an output value in S) nor the closing merge `} -` (which returns the minimum, a value, and not the `argmin`, a coordinate) produces. The statements that follow establish this fact of type.

**Definitions.** As a **prefix of a Fork** `|{ W1 : … : Wn }` whose **branches** are indexed by a declared input domain E, with a divergence metric `Divg` declared in `[Metrics]`:

```
~ axis |{ W1 : … : Wn } =  argmax_{x : E}  max_{i≠j} Divg(Wi(x), Wj(x))     (coordinate of maximal divergence)
^ axis |{ W1 : … : Wn } =  argmin_{x : E}  max_{i≠j} Divg(Wi(x), Wj(x))     (coordinate of maximal convergence)
```

**Return type.** A **coordinate of E** (input space), not an element of the output space. This is the foundation of their irreducibility.

**Theorem P1 (irreducibility).** No finite composition of the primitives of the preceding families, nor the Construct `{Doubt}`, returns a coordinate of E. The theorem has **two levels** that must not be confused: **P1-type** (no primitive has E as codomain) and **P1-construction** (no finite composition has E as codomain). P1-construction is true only under Axiom O below.

*Sketch (P1-type).* The outputs of the Workers are elements of the semantic space S; the composition verbs are transformations **on S** (Flow = projection, Fork = replication, Digg = contraction, Fly = enrichment). The Selection `*` realizes a `max`/`select` on S (the winning value); no primitive realizes an `argmax`/`argmin` on E (the coordinate). `{Doubt}` has Linear form Stay/Digg/Fly, valued on S (§10bis). No primitive therefore has E as codomain. ∎ *(P1-type)*

**Axiom O (codomain barrier, P1-construction closure).** Axiom O is a **TYPE guarantee**: no type is common to `E` and to `S`. The codomain of a Worker (the output space `S`) is **type-disjoint** from the indexing domain `E` of the parent Fork.

**Type barrier.** The compiler rejects any Worker whose output declaration **types** as a variable of the domain `E`. It is a **type-theoretic** barrier, not an information-theoretic claim: encoding a coordinate of `E` **inside** a value of `S` remains possible and **type-safe**; it simply does **not** produce a value of coordinate type.

*Necessity.* Without this barrier, P1-construction **does not hold at the level of types**. A Worker in a branch could copy its coordinate `x` into its payload, `W(x) = { result: f(x), x }`, and a Selection `} *` followed by a field read would recover a **value** carrying `x`.

**Closure by Axiom O.** Axiom O closes this route **at the level of types**: the re-emitted field **types** as an output of `S`, never as a coordinate of `E`; the only sanctioned route to a **value of coordinate type** remains `~`/`^`. *Induction on the reduction rules (R1-R11):* the codomain is closed under composition; if each primitive has codomain `S` (base) and if no rule introduces `E` as output (typed step under Axiom O), then every finite composition has codomain `S` (inductive step); hence P1-construction. (Equivalent formulation: P1-construction holds **under the hypothesis of non-encoding** of type, which is exactly what Axiom O guarantees.) Axiom O removes **no** expressiveness. ∎ *(P1-construction)*

> **Extent.** The boundary “no type common to `E` and to `S`” is a design invariant beyond `~`/`^`: any future extension targeting the input space must respect it or provide its own proof.

> **Nature of the irreducibility.** The irreducibility of `~`/`^` is **type-theoretic**, not information-theoretic: no composition of **values** **types** as a coordinate of `E`. The result is true and **sufficient for P1**. It does not claim that the coordinate information is physically unreachable (a type-safe encoding remains possible); it establishes that no such value has the **type** of a coordinate.

**Precondition (Fork, finite E).** Defined **only if** `~`/`^` prefixes a Fork whose E is explicitly declared and **finite**. E is finite in two ways: by **enumeration** of the branches, or by a **declared meshing** in `[Metrics]`, which turns a continuous E into a finite E:

```lia
[Globales]
E : coordinate of the space of hypotheses : float : range[0,1]
[Metrics]
Divg : Cosinus
Maillage : E : Grille_Reguliere : 0.1
[Workers]
Grille_Reguliere : Maillage_Regulier
```

**Maillage line.** The line `Maillage : E : Procedure : step` names the meshed space, the procedure that returns the coordinates, and the step. An E of type `float` is continuous; the Procedure is a **Worker** that returns the coordinates; the bounds of the meshing are those of the `range` of E. E is declared in `[Globales]` or in `[Constraints]` (Global or Constant), of type `float` with its `range`.

**Extremum to within one step.** The result is the extremum **to within one step**: a constructed coordinate, never a coordinate of which one only knows that it exists.

**Two compile-time errors.** Outside a Fork: undefined (compile-time error, analogous to `*` without Globule A). On a continuous E without a `Maillage` line: **compile-time error**.

**No proof of existence.** No proof of compactness or of semi-continuity is required: the existence of a non-constructed extremum does not serve the reasoning (R0).

**Metric and cost.** `Divg` is mandatory in `[Metrics]`; `regularity` (C¹ or Lipschitz) is optional there. The cost grows with the fineness of the step and the dimension of E (escalation by cost, §7.9.4); no new primitive, count 25.

**Non-unique argmax/argmin (tie-breaking).** If D is constant or reaches its extremum at several coordinates, `~`/`^` return the **first** one in the **order written**: order of the enumerated branches, or order in which the meshing procedure returns the coordinates (§7.2). The return type remains a **single coordinate** of E (never a collection of coordinates), which preserves compatibility with the downstream operators (`>> !`, `>> globule`).

**Non-composability (typing).** `~`/`^` do not take part in the precedence table of the composition operators (§3.4): they are **not composable** with `+ - * /`. An expression such as `|{A:B}~ + C` is a type mismatch (coordinate of E + output of S), rejected in a separate semantic validation phase, since the precondition “E declared” is not expressible in a context-free grammar.

**Relation to `} -`.** `^` and the closing `} -` operate in disjoint spaces: `} -` → S (intersection of the results), `^` → E (convergence coordinate). No inclusion relation is defined between an output object and an input object. The distinction of type is precisely what makes `^` irreducible to `} -`.

**Relation to `{Doubt}`.** Complementary, not redundant: `{Doubt}` acts on the outputs (Class S); `~`/`^` locate in E.

> **Note on extent.** The geometric structure of the divergence field `D(x) = max_{i≠j} Divg(Wi(x), Wj(x))` (critical points, basins, separatrices) is **not** a property of `~`/`^`; it is a property of `D`, outside the scope of this specification. Its study (a non-smooth analysis framework, the field being Lipschitz and non-C¹ by construction of the `max`) is a line of research, non-normative here.

### 7.6 Closing a Fork: Doubt, Aggregate, Flow

**Prefix notation.** `~`/`^` are placed **before** the Fork, the combination **after** it: `~ R |{ CEO : DG : DSI : Archi : Admin } +`. The position disambiguates: relation as a prefix (what is localized), combination as a suffix (how things are merged). The Fork never carries `~`/`^` as a suffix.

**Closing phases.** For `Rel axis |{ B(1) : … : B(n) } Comb >> next` (Rel: `~` or `^`; axis: `C`, `I`, `R`, alone or combined, §4.2; Comb: `+`, `-`, `*` or `/`):
1. the branches execute → r1…rn;
2. **Doubt**: Rel characterizes the family (Specify `^` = convergence, Generalize `~` = divergence);
3. convergence/divergence position reached → **doubting is over**;
4. **Aggregate**: Comb merges r1…rn;
5. **Flow**: the aggregate leaves for the next element.

**Two phases.** Rel (evaluation) and Comb (resolution) are **sequential phases**, not mutually exclusive: doubt *then* aggregate *then* move forward.

**Two regimes of `{Doubt}`, cumulative in a given order.** The **thermal** (parametric) `{Doubt}` bears on the **content** of the results (outputs of the branches, ΔT axis): it is the doubt of §10bis.3 (condition per branch, `Stay`/`Digg`/`Fly`). The **relational** `{Doubt}` (contextual, intentional or of role) mobilizes `~`/`^` to locate, on the Context / Intention / Role grid (E), *where* one doubts.

**Relational and thermal combined.** The two are **not exclusive**: they are **cumulative in a given order**, the **relational outside** and the **thermal inside**, i.e. `^ C {Doubt}|{…}` (op_relation and its axis, then `{Doubt}` as a prefix of the Fork, §4.2). The order written **is** the *inside-out* order of execution: the branch first oscillates in **temperature** (thermal, local), then the doubt **propagates** to a new coordinate of E (relational, global).

**Inverse form impossible.** The inverse form `{Doubt} ^ C |{…}` is **grammatically impossible** (non-derivable). **Image:** doubt is a wave in the Context, Intention, Role, Temperature space; it oscillates in temperature, then moves to a new coordinate.

**Invariant.** Invariant preserved: `~`/`^` are never used without a Fork, and a closing thermal `{Doubt}` does not require a relation prefix.

**Relation → combination affinities.** The relation guides the type of merge that makes sense:
- `~` Divergence → `-` Intersection (robust common core) + `/` Difference (the distinctions) = **discriminate**;
- `^` Convergence → `+` Union (aggregated consensus) + `*` Selection (representative) = **consolidate**.

**Affinity, not grammar.** This affinity is **not a grammar constraint**: the syntax allows any pairing (`~ … } +` parses), but a mismatch produces an **unusable** result (union of contradictory branches = incoherent; intersection of convergent branches = redundant; difference of convergent branches ≈ empty).

**Warning, not rejection.** The compiler **warns**, it does **not reject**. This is P0 / anti-flat-earthism in action: the language magnifies the writer's choice; it is reality (the usability of the result) that decides, not the grammar.

**Writing a Variable in the branches (GF3).** Outside a Construct, a Fork branch writes neither a Global nor a WORM: assignment happens after the Sync, from what the Sync returns. A Global exported (`export:`) in a branch is a proposal, invisible to the other branches; the Sync processes the proposals with its operator and writes the Global once only; an operator that cannot return a value of its type is a compile-time error (§5.11).

**Swapping the branches.** Swapping the branches of a Fork is neutral for `+`, `-` and `/`; it matters for `*` (order of declaration, §7.2) and for the mask of `{Dunn}` (§10bis.13). See §10bis.14.

**Fork ≠ sweep.** `~`/`^` operate **only** on a Fork `|{ }` written explicitly. A sweep `@C(…)` / `@(-n+n)` **does not desugar** into a Fork (otherwise the Fork would be redundant and the sweep would become parallel, contradicting “sequential except Fork”, §7.3).

**Doubt or cover.** Two disjoint forms: the **Fork** branches out in order to **doubt** (parallel, doubtable, aggregatable); the **sweep** sweeps in order to **cover** (sequential, accumulative, without doubt). A sweep cannot be doubted: to doubt over Contexts, one writes `^ C |{ Infrastructure : Tresorerie : Strategie }`, not `^(G @C(…))`; to doubt over Roles, `^ R |{ CEO : DG : DSI }`.

#### Table of the four closings of a Fork (clarification)

The Fork admits two independently optional qualifiers (grammar §4.2, `op_relation? '|{' … '}' sync_modifier?`): a relation Rel as a prefix (`~`/`^`, followed by its axis) and a combination Comb as a suffix, written bare after `}` (`+`, `-`, `*`, `/`). Their four combinations define without ambiguity what leaves downstream:

| Form | Notation | Role of Rel | Payload that flows | Type | Anchor |
|---|---|---|---|---|---|
| Bare Fork | `\|{ B(1) : … : B(n) }` | none | aggregate, implicit union (Worker branches; label branches without a Sync: routing, §5.7) | S | R6, R7, §3.1 |
| Comb alone | `\|{ B(1) : … : B(n) } Comb` | none | aggregate merged by Comb | S | R7, §3.1 |
| Rel alone | `Rel axis \|{ B(1) : … : B(n) }` | localizes | coordinate of E | E | §7.5, §7.7 |
| Rel + Comb | `Rel axis \|{ B(1) : … : B(n) } Comb` | doubts (internal) | aggregate merged by Comb | S | §7.6 (phases) |

**Payload rule (invariant).** The coordinate of E flows only in the Rel alone form. As soon as a combination Comb is present, it is the aggregate (value of S) that leaves downstream, and the coordinate located by Rel is consumed internally in the doubt phase (§7.6, phases 2-3). The bare Fork is the special case of Comb alone with an implicit `Comb = +`.

**Downstream compatibility (typing).** payload E (Rel alone form): compatible with `>> !`, `>> globule`, `>> C(_)` / `>> @!_` / re-spawn under the Admonition (relocation, §7.7, §10bis.9); incompatible with `+ - * /` (coordinate/output mismatch, rejected in semantic validation, §7.5). payload S (bare, Comb alone, Rel + Comb forms): compatible with normal composition.

**Invariance.** Consolidation, not extension: no primitive, no reduction rule modified, proof of §7.5 and count of 25 intact.

**Stopped branch (with R8).** A stopped branch delivers nothing; the Sync operates on the elements that exist; `-` then returns the empty result, recorded as not established.

### 7.7 Unifying Criterion of Doubt

**Statement.** Doubt in LIA-Code is classified by **the axis it calls into question**, and this axis determines the mechanism:

| Doubt | Axis (§6.4) called into question | What it calls into question | Mechanism |
|---|---|---|---|
| **Thermal** | x = ΔT | **the RESULT** (the output, in S) | `{Doubt}` mask on the branches (Construct, §10bis) |
| **Relational** | y = Intention, p = Context, r = Role | **the GENERATION** (where one doubts, in E) | `~`/`^` as a **prefix** of a Fork (primitives, §3.3bis) |

**Coverage of the four axes (§6.4), without gap or overlap.** The Shump- has exactly four axes: ΔT, Intention, Context, Role. Thermal doubt covers ΔT; relational doubt covers Intention, Context and Role. Every expressible doubt therefore bears on these axes: thermal doubt on ΔT alone (it freezes the Intention, invariant §10bis.3); relational doubt on one, two or three of the axes Intention, Context, Role (`~ ICR`, by tiers, §10bis.9), and it freezes ΔT: it localizes without heating.

**Exhaustive partition.** No doubt is both thermal and relational on the same axis: the thermal / relational partition is **exhaustive and disjoint**.

**Consequence: this SAVES the proof of §7.5.** The apparent dilemma “are `~`/`^` primitives, or a mere regime of `{Doubt}`?” is a **dilemma that does not hold**. `~`/`^` return a **coordinate of E** (their coordinate type, §7.5) **precisely because they doubt an axis other than the result**: they do not touch the output (S), they localize the input (E).

**Disjoint type spaces.** Thermal doubt, for its part, stays valued on S. The two mechanisms occupy **disjoint type spaces** (S vs E); neither can therefore replace the other. The unifying criterion is a **reconciliation**, not a revision: it **confirms** the irreducibility of §7.5 instead of eroding it, and **the count of primitives remains 25**.

**Resolution = localize THEN relocate.** Relational doubt proceeds in **two non-commutative steps** carried by `>>`: (1) **measure**: `^`/`~` locate the coordinate `_` of E (a context, an intention or a role); (2) **relocate**: this coordinate becomes the argument of a **context switch** `C(_)` (Context axis), of an **Intent-Force** `@!_` (Intention axis) or of the **re-spawn under the Admonition** found (Role axis, compiler operation), which **sets** the frame at the located point. Linear form (consolidated in §10bis.9):

```
{Doubt} Context   ≡  ^ C |{ contexts }   >> C(_)  >> ⟨re-spawn⟩
{Doubt} Intention ≡  ^ I |{ intentions } >> @!_   >> ⟨re-spawn⟩
{Doubt} Role      ≡  ^ R |{ roles }      >> ⟨re-spawn under the Admonition _⟩
```

**The coordinate `_` (S9a, S9b).** The `_` takes the coordinate of the **axis of the operator that reads it**: `C(_)` axis C, `@!_` axis I, re-spawn axis R. The coordinate does not cross a Paragraph boundary. Turn does not read `_`: `@C(_)` is a **compile-time error**; only `C(_)` relocates the Context. `>> C(_)` is still **written** after `~ C |{…}` or `^ C |{…}`: the relocation remains visible.

**Typing of the relocation.** Well typed under **Axiom O**: the coordinate of E (context, intention or role) is exactly the argument expected by `C(_)`, `@!_` or the re-spawn, and Axiom O makes `^ >> C(_)` the **only legal route** to this coordinate. The frame is **relocated** (the value of the axis is set), the branches are **not re-swept**: **no pleonasm** (§7.6: “Fork ≠ sweep” forbids re-forking the same branches, which this form avoids); this is what answers “why not just `C(ctx)`”: it is `C`, at a coordinate *computed* by the doubt.

**Zero new primitives.** Specify/Generalize remain the **verbs** of `^`/`~` (§3.3bis). `{Doubt}` remains a **pure Construct: zero new primitives**; it mobilizes `^`/`~`, the switch `C` and Intent-Force, all of which exist; for the Role axis, the re-spawn under the Admonition is a compiler operation, outside the primitives (§10bis.9).

**Axis rule of relational doubt.** The axis (`C`, `I`, `R`, alone or combined) is a **MANDATORY DECLARATION**: no inference from the nature of the agents (the rule `inferred_axis(agents)` is withdrawn, as is the false analogy with bare `}`). **Semantic guide:** the branches that vary the **Context** belong to the **C** axis (Turn); those that vary the **Intention** belong to the **I** axis (Rotate); those that vary the **Role**, the Admonition given to the Agent, belong to the **R** axis. Principle: **declare rather than infer** (replayability, §Doctrine).

> **Reference.** The *mechanics* of thermal doubt (mask, Linear form, invariants) are consolidated in the **CONSTRUCTS chapter (§10bis)**. The present section §7.7 states only its **doctrine**.

---

## 7.8 Structural Laws

Laws formalized here in **pure language**.

**Geometry of E.** The input space factorizes along the three relational axes: Context, Intention, Role (§6.4, §10bis.9). The **Context** is the field (verb **Turn**, isothermal, 2D plane). *v1.0.0 wrote `E = Domain (Context) × Role (Intention)` and “the Context is the domain or the field”.

Domain ≠ Context: the Domain is a parameter of the manifest (`domain`, `domaines`, §4.1), not a coordinate of E.* The **Intention** (verb **Rotate**, 3D depth) **re-seeds** the temperature: it carries the starting temperature `T_start`, indexed by the DCIA role.

**DCIA roles and Role.** The **7 DCIA roles** and the **7 thermal levels** (§8.2) are linked (one `T_start` per role): they are names of Intention. The **Role**, the fourth axis (§6.4), is something else: the role given to the Agent in its Admonition (CEO, DG, DSI); it changes only by re-spawn (§10bis.9), and the Agent's identity remains the same.

**Law of nesting.** In the operational sense, the **role is included in the context**. The Fork carries the **contexts** (outside); within each branch, the doubt explores the **role** and the **temperature** (inside).

**Doubt engine.** Generator = **output out of Range**: a **finding**, constructed on the Dehors side; a branch **without output** is **not held** (nothing is constructed, nothing is refuted); `Digg`/`Fly` loop; exit = **Stay**. Same verdict engine for `{Doubt}` and `{Guess}` (§10bis.3, §10bis.10). `{Guess}` is a Construct called by Call; its two exits and its backstop are outcomes of the instance (§5.5).

**Exploration of the Possibles and Occam.** The combination `{Guess}` + `{Doubt}` + `~`/`^` is a **guided search** in `E × T` toward the **target of the `{Guess}`**. Occam **prunes** the branches that do not approach the **declared** target (the criterion may be semantic, monetary or mixed: it is a metric of `[Metrics]`). **Termination D2:** finite `E` plus monotonic pruning.

**Re-entrance and recursive form.** A LIA-Code equation is **re-entrant by definition**. Two forms must remain readable: the **folded** form (the Fork is the self-spawn of the equation, parameterized by context; the aggregate re-enters) and the **Linear** form (the linear pipeline).

**Law of universality.** The **orchestration** (the equation) is the **domain-agnostic** invariant; specialization lives in the **Workers**, the **Metrics** and the **contexts**, never in the language. This is the central thesis of the preprint.

---

## 7.9 Derived Foundations

Sections formalized in **pure language**.

### 7.9.1 Type System: the Passing Conventions

LIA-Code passes information according to **three conventions**, a single ABI:

- **By value = S (the output).** The **content**. Governs Flow and the composition operators `+ - * /`.
- **By address = E (the coordinate).** The **localization**. Governs `~`/`^` and the switch `C(_)`.
- **By type = signature `E -> S` (the nature).** Governs **replaceability** (W2, §5bis.2), **polymorphism** and **composition**.

**Axiom O and the passing of information.** **Axiom O** (§7.5) is a **case** of this framework: *by-value* (S) and *by-address* (E) are **type-disjoint** conventions. The leak closed by Axiom O is exactly “copying an address into a by-value slot”: type-safe, but the result is no longer an address.

> **Horizon (non-normative).** *By-reference* and *by-name* (MetaContext resolver) complete the ABI to **five** conventions; formalization deferred to a dedicated pass.

### 7.9.2 The Emergent Conditional

**No `if` primitive.** LIA-Code has **no `if` primitive**: the conditional **emerges** from selection over a family or a Fork by a criterion.

- `|{ A : B : C } *` = **switch** (selection of a branch); *the literal v1.0.0 form `{ A : B : C } *` is not derivable; the Fork form is*;
- `~` / `^` = **if on the extremum** (localization of the coordinate);
- `{Guess}` verdict: **two outcomes and a backstop** (`@PariTenu`, `@PariRefute`, and `@PariNonEtabli` when nothing is constructed).

**Declarative condition.** The condition lives in the **metric** or the **verdict** (declarative), not in the syntax. Two regimes: **eager** (Fork, evaluates everything then selects) and **lazy** (sequential, short-circuits at the first satisfactory one, frugal). Cardinality **unchanged**: the conditional is a **free by-product**.

### 7.9.3 Stay = Reframe(R=0)

**Stay** is the **base case** of Reframe: the family `D=0` is a single mechanism (loop again while `R>0`, stop at `R=0` = Stay). The Stay criterion is an **expressive fixpoint** (by-type): the output is **stable in expressiveness**, not necessarily in semantics (by-value).

**Termination of Reframe.** Reframe loops again as long as re-injecting **increases expressiveness**; Stay when the output space is **saturated**. Termination by **expressive saturation** (bounded expressive space). The criterion applies to a **non-deterministic** model.

> **Notation.** `R` is a **counter counted down** by Reframe, not a value one writes as zero. `R=0` **written** is a **compile-time error**, by parity with `@0` (§4.2). **Stay** is therefore not a written form but the **terminal state reached** when `R` has been counted down to 0.
>
> The **written** form of a Stay action in a `[Doubt]` is `<< [cond && D=0]` (replay at zero thermal delta as long as the condition holds). Stay remains `Reframe(R=0)`, the **base case**, not a 26th primitive: cardinality **25** intact.

> **Counter R, default value.** In the absence of an `R=` clause, `R=1` by default (one round), consistent with Reframe = recursion ×1; bare `<< D=0` / `<< D<0` / `<< D>0` are worth **one round**. `R` is a **maximum budget**: **expressive saturation** may terminate **early** (before `R` is exhausted); the state reached is the same Stay.

### 7.9.4 Execution Frugality: Escalation by Cost

The principle **P1 (Economy)** governs the lexicon **and** the execution. The escalation has **three rungs**; one climbs only when necessary:

- **Rung 1, Temperature.** `Digg`/`Fly` replays a branch (changes ΔT) = **frugal**.
- **Rung 2, Intention.** `Rotate` / `@!` changes the Intention = **medium**.
- **Rung 3, Context.** `Turn` / `C` changes the Context = **expensive** (v1.0.0: “changes the domain”; see below).

A combined relational `{Doubt}` follows this rule: it climbs by tiers, the Intention, then the Context, then the Role, set last (§10bis.9).

**Rule:** the cheapest first; the wave is moved to a more costly axis only if the less costly one has **not** lifted the doubt. This is Occam **coupled** with an economy of computation. This law justifies the frugal nesting of §7.3 (**Intention inner, Context outer**: the expensive encloses the cheap) and the inside-out order of combined doubt (§7.6: inner thermal first, outer relational next).

Rungs 1 to 3 stay within the Domain. `@I` is above them. Nothing is above `@I`.

### 7.10 Examination of Inter-Domain Links (R-ID)

**Rule R-ID.** Before combining two Domains (Far Jump, `@I{D::C}`, widening of Frustration toward neighboring domains), their links are examined: what each Domain contributes, and what the link bears on. An inter-Domain combination written without this examination gives a **warning**; the Book passes.

**Link between Domains.** The link between two Domains goes through the change of Book (§5.9) and through the R-ID examination; it has no written form of its own.

---

## 8. DCIA v2: Reasoning Model

### 8.1 The 4 Phases

| Phase | Letter | Question | Function |
|-------|--------|----------|----------|
| **Decision** | D | "What?" | Routing, decomposition |
| **Contextualization** | C | "For WHOM?" | Business perspective |
| **Intention** | I | "With what eye?" | Named Thermal Profile |
| **Attention** | A | "What emerges?" | Multi-head connector, emergence |

### 8.2 The 7 Intentions (Named Thermal Profiles)

| # | Intention | T (tier) | Character |
|---|-----------|-----------|-----------|
| 1 | **Analytique** | 0.05 | Cold. Maximal rigor. |
| 2 | **Technique** | 0.20 | Precise. |
| 3 | **Curieux** | 0.35 | Exploratory. |
| 4 | **Equilibre** | 0.50 | Midpoint. |
| 5 | **Imaginatif** | 0.65 | Creative. |
| 6 | **Prospectif** | 0.80 | Visionary. |
| 7 | **Delirium** | 0.95 | Hot. Quantum leap. |

> **Discrete thermal spectrum.** The 7 Intentions form a **discrete spectrum** of **7 evenly spaced levels**: `0.05, 0.20, 0.35, 0.50, 0.65, 0.80, 0.95`, with step (quantum) `δT = 0.15`. `δT = 0.15` is also the **minimum step** (no finer step): Zeno's paradox is **impossible by construction** and Theorem D1 (§10bis.4) is **immediate** (at most 7 levels to traverse). `δT = 0.15` by **default** if undeclared; declared, it is a Constant of `[Constraints]`, never redefined elsewhere.
>
> The table gives the tier of each Intention; a sweep that would leave the spectrum is brought back to 0.05 or 0.95 by the compiler (R5b, §5.2). Roles are placed on these Intentions: the Technician role works at Intention 2, Technique (§8.3).
>
> This correction repairs the internal inconsistency between a “continuous spectrum” and the “discrete and finite thermal spectrum” asserted by D1.

> **T_max.** T_max is a Constant declared in `[Constraints]`; 0.95 by default.

### 8.3 Operator Aliases

| Business role | Starting Intention |
|-------------|---------------------|
| Average | Equilibre (4) |
| Expert | Technique (2) |
| Technician | Technique (2) |
| Manager | Prospectif (6) |

The Technician role (alias Technician) is at Intention 2 (Technique); it replaces the place of the alias Technician at Intention 1 (Analytique) in v1.0.0.

### 8.4 Two Dynamic Axes

| Axis | Phase | Nature | Sweep (sequential) | Local modulation | Lock |
|-----|-------|--------|------------------------|-------------------|--------------|
| **Intention** | I | **Discrete** spectrum, 7 levels [1→7] (δT = 0.15) | `@(-n+n)`, `@(+n-n)` (Rotate) | Digg/Fly | `@!N` |
| **Context** | C | Named discrete selector | `@C(C1:C2:C3)` (Turn) | `C(ctx)` | (none) |

D (Decision) and A (Attention) are not dynamic: D is the entry point, A the final judge. The three axes (ΔT, Intention, Context) are strictly orthogonal. The Role, the fourth axis of the Shump- (§6.4), carries the Agent's Admonition; it has neither sweep nor modulation: it changes only through the re-spawn of the `{Doubt}` on the R axis (§10bis.9).

**All these forms are sequential** (only the Fork `|{ }` is parallel, §7.3). Exclusive discriminant (§7.3): **Reframe** (`@N`) is a recursion with input feedback (Output(k) → Input(k+1)), **non-cumulative**, ×1, which refines the answer or the question without accumulating output; **Turn** (sweeps the Context) and **Rotate** (sweeps the Intention) are parametric sweeps that **accumulate** their ×k evaluations.

The `E` axis remains the **declared input domain** of the Fork, not defined by the sweep. `@I` (Mad Scientist) remains a *one-shot* anti-stagnation move.

**`@I`.** `@I` is a single shot per branch; 8 is the maximum width.

### 8.5 Fractality in Phase A

```liacode
D >> C >> I >> |{ DCIA1 : DCIA2 : DCIA3 } >> Sync
```

Phase A can orchestrate N sub-DCIAs through a Fork. Hierarchy by mode of reasoning: **reflexive** agents (MicroDCIA, implicit D/C phases, known pattern); **deliberative** agents (complete DCIA, D/C/I/A).

### 8.6 DCIA as a Funnel

```
D: Universe of Possibles → filtering by decomposition
C: Context retained → filtering by intention
I: Convergence toward Probables → selection by attention
A: Attractor (what emerges, local singularity)
```

The `gravity` of the Manifest controls the intensity of the funnel: high gravity = fast convergence; low gravity = explored divergence.

---

## 9. LSI v2.1 Pipeline: Canonical Example

**LSI (LIA Smart Idea).** Name of the canonical example, taken from the *Smart Idea Hack*, an approach that makes a question more fertile instead of looking for a shortcut: the question is decomposed (W0), reformulated (W1), the solution space is reduced (W2), one iterates (W3) and challenges (W4) before the synthesis (A). v2.1 is the version of the example.

### 9.1 Condensed Notation
```liacode
LSI(C=Infrastructure, I=Expert): W0 >> W1 >> W2 >> W3 @3 >> |{ W4 << D<0 : W3 @I } >> A
```
### 9.1b With Intent-Force
```liacode
LSI(C=Infrastructure, I=Expert): W0 >> W1 >> W2 @!1 >> W3 @3 >> |{ W4 << D<0 : W3 @I } >> A
```
### 9.1c With Singularity
```liacode
LSI(C=Infrastructure, I=Expert): W0 >> W1 >> W2 >> W3 @3 >> ! >> |{ W4 << D<0 : W3 @I } >> A
```

### 9.2 The 6 Globules of the LSI Pipeline

| Globule | Name | Phase | Function |
|---------|-----|-------|----------|
| **W0** | Routeur (router) | D | Decomposes the initial question. |
| **W1** | Reframeur (reframer) | C | Reformulates the question in the target context. |
| **W2** | Réducteur (reducer) | I | Reduces the solution space. |
| **W3** | Cycleur (cycler) | C | Iterates over the reformulations. |
| **W4** | Challengeur (challenger) | I | Challenges the solution (Digg). |
| **A** | Attention | A | Final synthesis. Emergence. |

---

## 10. The .lia Manifest Format

### 10.1 Definition

A `.lia` file is a **manifest** carrying 6 simultaneous functions: Program, Documentation, Patent, Compilation, Traceability, Identity.

### 10.2 Structure

```lia
# --- IDENTITY ---
Code(MANIFEST_NAME) {
    version: "x.y.z",
    lia: "1.0.2",
    auteur: "...",
    date: "YYYY-MM-DD",
    hash: "sha256:...",
    phase: D|C|I|A,
    intention: Intention,
    domaines: [Cyber, Finance],
    contextes: [Infrastructure, Tresorerie, Strategie, Social, Finance::Audit],
    max_branches: 8,
    gravity: 0.0-1.0,
    discovery: off | ask | auto,
    output_format: null | "<description>",
    parent: "PUID_parent" | null,
    licence: "LIA-IS Proprietary",
    adn_ref: "<ref>",
    domain: "<domain>",
    perspective: "<role>",
    Ancillary[TOOL_NAME] = "LIADN://…/TOOL_NAME"
}

# --- MAIN CHAPTERS (internal Main. prefix, not written) ---

[Globales]
    Detect : Detection score : float : range[0,20]
    T : Time elapsed : duration : unit[s,m,h,d]
    Auth : Auth state : enum : enum[valid,invalid,expired]
    Score : Risk score : float : range[0,1]
    Note : Current hypothesis : texte
    E : Coordinate of the space of hypotheses : float : range[0,1]
[Metrics]
    Divg : Distance_Semantique
    Maillage : E : Grille_Reguliere : 0.1

# --- SYSTEM CHAPTERS DECLARED BEFORE [Pipeline] ---

[Workers]
    W_Correlator : TimelineBuilder @1
    Grille_Reguliere : Maillage_Regulier
    A : Attention
[Workers.W_Sentinel]
    PatternMatcher @3

[Pipeline]
    W_Sentinel >> @Analyse >> A

[Hypotheses]
    H1 : The spike in connections precedes the intrusion

# --- REASONING CHAPTERS ---

[Detection.Analyse]
    $Score = W_Correlator
```

> `max_branches` ≤ 8; qualified `domaines` and `contextes` (§4.1); chapters without `Main.` (§4.1); `[Workers]` in lines, Worker with a body by its single paragraph; `Maillage` line in `[Metrics]` (§7.5); `[Workers]` and `[Constructs]` before `[Pipeline]`, reasoning chapters before or after; `lia:` version declaration (§1bis: without it, compile-time error).
>
> Examples: strict ASCII identifiers. This block is a **template**: its meta-notated values (`D|C|I|A`, `0.0-1.0`, `off | ask | auto`, `null | "<description>"`, `"PUID_parent" | null`) are not derivable as they stand.

> The PUID of the current Globule is assigned by `Code()` at execution; it is not a field that the Manifest Writer writes. The field `parent: "PUID_parent"` references the identity of the parent Globule (filiation link), not an element of the lexicon.

### 10.3 Semantics of the `discovery` Field

| Value | Semantics |
|--------|-----------|
| `off`  | No external navigation. The Globule uses its embedded MasterCode. Autonomous mode, zero latency. |
| `ask`  | Navigation on explicit request. Interactive mode, the operator controls each access. |
| `auto` | Automatic navigation at each DCIA step. Maximal richness, increased latency. |

**Absolute rule:** whatever the value of `discovery`, the Manifest is self-contained. `discovery` enriches; it does not condition the execution.

### 10.4 Dual HOT / COLD Location

- **HOT path (embedded Manifest):** loaded into memory at startup. Zero latency. Real-time detection.
- **COLD path (archive):** complete history stored offline; the `adn_ref` field points to the archive for post-incident forensics.

**Absolute rule:** the Manifest is self-contained. It never depends on access to the archive to function. The archive enriches; it does not condition.

### 10.5 Clay Bisimulation: Observational vs Behavioral

Two Globules are Clay-bisimilar if and only if they produce the same engravings under the same conditions. The Clay rules (engraving R5-Clay, circulation R6-Clay) are defined in MDA-Spec-v1.1, distinct from the rules R1-R12 of this spec.

**In plain terms.** Clay looks only at what is engraved. Two Globules are Clay-bisimilar when, placed under the same conditions, they leave the same engraved traces: seen from the outside, they cannot be told apart. It is an equivalence of observer, not of mechanism: it says “they returned the same thing”, never “they did the same thing”. The twelve limits that follow derive from this; the last one sums it up: Clay sees the result, not the intention.

12 limits identified: (1) Clay does not capture internal states that are not engraved; (2) does not distinguish real from simulated execution; (3) granularity depends on the frequency of engraving; (4) absence of engraving ≠ proof of absence of activity; (5) a correct result may come from an incorrect path; (6) does not detect internal optimizations; (7) the composition of Clay-bisimulations is not necessarily one; (8) non-engraved side effects are invisible; (9) semantics dependent on the Clay schema; (10) two different processes with the same result are indistinguishable; (11) non-deterministic order of engraving in a Fork; (12) Clay does not capture the intention, only the result.

### 10.6 Version and Conversion

A `lia: "1.0.1"` Book remains written and judged in v1.0.1 (§1bis). The move to v1.0.2 is made by the **converter**, which writes a **new** Book and never rewrites the original; everything that is not mechanical is flagged to the Manifest Writer, never silently rewritten. LIA-Composer writes the `lia:` line on save. The reference witness of the v1.0.2 notation is the Langston 1983 Book rewritten according to the rules of the call (§10bis.0), without a reducer after `@I{D::C}`.

### 10.7 Tools: `[Tool.Name]`

**Tool.** A Tool is a **deterministic Worker that acts** (GF4): it executes a command and returns its value. It is not a Construct: it has no Linear form in primitives. The system chapter `[Tool]` is written once; each Tool is a `[Tool.Name]` paragraph, made of `Key : value` lines. `Target`, `Shell` and `Command` are mandatory, once each; `Destructive`, `Export`, `ErrorHandler` are optional, at most once; `Input` is optional and may be repeated; any other key is a compile-time error:
- `Target`: the targeted machine;
- `Shell`: the Shell that executes the command;
- `Command`: a **literal string**, fixed; it contains no Global of the Book; it returns its value;
- `Destructive`: `No` or `Yes`; the mark is read by the executor, without changing the meaning of the spec;
- `ErrorHandler`: a fixed **literal string**, like `Command`, without a Global; when `Command` fails, the executor launches it (same `Target`, same `Shell`); if it succeeds, the Tool is deemed successful: `Export` returns the value returned by `ErrorHandler`, the exported Global receives what the fallback command returned, and the Book continues as if `Command` had succeeded; the Writer therefore writes a fallback command that returns the same measurement; if it fails, RunTime Error;
- `Input`: the name, without `$`, of a declared Global; the executor passes its value to the command as an **argument**, never pasted into the text of `Command`, which stays fixed; a Tool may carry several `Input` lines, passed in the order in which they are written (first argument, second…);
- `Export`: the name, without `$`, of the Global declared in `[Globales]` that receives the returned value; it is the only write of a Global by a Tool, like `export:` for a Construct. Both spellings are kept: `Export` is a Tool key, `export:` a line of an instance header.

**Shells and machines**. `Shell` and `Target` name entries that the executor must know; an entry unknown at Run is a RunTime Error that stops the Book. The list of authorized Shells and the inventory of machines (simulated or real) are rules of the executor, not of the spec.

**Call.** `@Tool.Name` is a **Call** that returns, everywhere, even as the last step of a pipeline; the exported Global is seen on its return. A pipeline of commands executes in the order written and **stops at the first failure**: a Tool that fails, without an `ErrorHandler` or whose `ErrorHandler` also fails, raises a RunTime Error that stops the Book.

**Tool Manifest**. A Book that has a `[Tool]` chapter is a **Tool Manifest**: it contains no Construct (`{Guess}`, `{Within}`, `{Dunn}`) and no `@I`; `[Tool]` and a Construct (or `@I`) in the same Book: compile-time error. A reasoning Manifest calls a function of a Tool Manifest (`@MCO::Memory.GetUsages`) by a **Call local** to the Manifest that issues it: the Tool is a library, its function runs within the caller's execution; it is not a Far Jump.

**Declaration of Tools.** It is up to the Manifest Writer to declare the Tool Books that the Manifest will use: `@MCO::…` is then a Call that returns, and any other `@Book::…` a Far Jump. A call to a Tool Manifest without a declaration is a blocking error. The declaration is written in the header, one line per Tool Manifest: `Ancillary[MCO] = "LIADN://…/MCO"`. The name in brackets is the internal name of the Tool Manifest, that of its `Code(…)`, case included (§5.7): it is by this name that the calling Manifest designates it, in the declaration as in the call. The address is a `LIADN://` address that ends with this name, or the full path of the Manifest; it is written in this place only: everywhere else, the Tool Manifest is designated by its name (`@MCO::…`). At the Compute of the calling Manifest, the Book found at the address must carry the declared name: `Ancillary[MCO]` whose address leads to a Book `Code(MCO_v2)` is a blocking error. The full path is for writing and trying out a Manifest. When the calling Manifest is in the Immutable Zone (§1bis), the address designates an artifact of that Zone; otherwise, blocking error. The resolution of a `LIADN://` address belongs to the Security document / MDA-Spec.

**End of a Tool Manifest: Compute, never Go.** A Tool Manifest **never executes**: it is a library of functions for interfacing with the system, used by the Manifest that calls it. Its pipeline ends with `Compute`, which verifies that it respects the constraints of the language; it never has a `Go`.

The calling Manifest calls its functions by Call, within its own `Go`. A `Go` written in a Tool Manifest, or a Tool `[Pipeline]` that does not end with `Compute`, is a compile-time error; the message says clearly that the Manifest is a library of functions, hence without `Go`.

**DCIA structure of a Tool Manifest**. The Main carries the Context (`domain`); the Chapter carries the Context of the work; the Paragraph carries the need; its pipeline chains the Tools in the order written. The decision (D) is made in the reasoning that calls the Book.

**Version.** `[Tool.Name]` is a v1.0.2 notation; `Tool` is a reserved name. In a `lia: "1.0.1"` Book, the form remains `$Shell = … >> Executer`.

Example (memory monitoring, in two Books). The Tool Book `MCO` takes the measurements and stops a process; it decides nothing. The reasoning Book `Surveillance_Memoire` calls its functions by Call and decides: RAM above its threshold, MIA presents the five most resource-hungry processes to SIA and SIA decides, Laisser (leave) or Stop; before the stop, Conti gives a second opinion, from a model other than those chosen for the other roles, to avoid soft consensus, as before any `Destructive : Yes` Tool; swap above its threshold, SIA verifies that nothing is compromised; swap peak above the threshold, LIA indicates that the memory should be increased.

MIA, SIA, LIA and Conti are Workers declared under `[Workers]`, with their role; a Worker may contain an Agent (§5bis.1). The Globals declared identically in both Books are those of the calling Book (§5.11).

```lia
Code(MCO) {
    lia: "1.0.2",
    domain: "Windows"
}
[Globales]
    MemoryUsage : RAM usage as a percentage : float : range[0,100]
    SwapUsage : Swap file usage as a percentage : float : range[0,100]
    SwapPeakUsage : Peak swap file usage as a percentage : float : range[0,100]
    RAMTop5Process : Five most resource-hungry processes : texte
    ProcessToStop : Process to stop, named by SIA : texte
[Pipeline]
    @Memory.GetUsages >> Compute

[Memory.GetUsages]
    @Tool.GetRAMUsages >> @Tool.GetSwapUsages >> @Tool.GetSwapPeakUsage >> @Tool.GetRAMTop5Process
[Memory.Stop]
    @Tool.StopProcess

[Tool]
[Tool.GetRAMUsages]
    Target : LocalHost
    Shell : PowerShell
    Command : "$os = Get-CimInstance Win32_OperatingSystem ; [math]::Round((($os.TotalVisibleMemorySize - $os.FreePhysicalMemory) / $os.TotalVisibleMemorySize) * 100)"
    Destructive : No
    Export : MemoryUsage
[Tool.GetRAMTop5Process]
    Target : LocalHost
    Shell : PowerShell
    Command : "Get-Process | Sort-Object WorkingSet64 -Descending | Select-Object -First 5 Name, @{N='RAM_MB';E={[math]::Round($_.WorkingSet64/1MB,0)}}"
    Destructive : No
    Export : RAMTop5Process
[Tool.GetSwapUsages]
    Target : LocalHost
    Shell : PowerShell
    Command : "$p = Get-CimInstance Win32_PageFileUsage ; [math]::Round($p.CurrentUsage / $p.AllocatedBaseSize * 100)"
    Destructive : No
    Export : SwapUsage
[Tool.GetSwapPeakUsage]
    Target : LocalHost
    Shell : PowerShell
    Command : "$p = Get-CimInstance Win32_PageFileUsage ; [math]::Round($p.PeakUsage / $p.AllocatedBaseSize * 100)"
    Destructive : No
    Export : SwapPeakUsage
[Tool.StopProcess]
    Target : LocalHost
    Shell : PowerShell
    Command : "Stop-Process -Name $args[0] -Force"
    Input : ProcessToStop
    Destructive : Yes
```

`Input : ProcessToStop`: the executor passes the value of the Global as an argument; with several `Input` lines, the arguments follow the order written; the way `Command` designates the argument (`$args[0]` in PowerShell) is a rule of the executor, depending on the Shell.

```lia
Code(Surveillance_Memoire) {
    version: "0.1.0",
    lia: "1.0.2",
    intention: Technique,
    Ancillary[MCO] = "LIADN://…/MCO"
}

[Constraints]
    MaxMemoryUsage : RAM alert threshold : float : range[0,100] = 80
    MaxSwapUsage : Swap alert threshold : float : range[0,100] = 80
[Globales]
    MemoryUsage : RAM usage as a percentage : float : range[0,100]
    SwapUsage : Swap file usage as a percentage : float : range[0,100]
    SwapPeakUsage : Peak swap file usage as a percentage : float : range[0,100]
    RAMTop5Process : Five most resource-hungry processes : texte
    ProcessToStop : Process to stop, named by SIA : texte
    Decision : SIA verdict on the five processes : enum : enum[Laisser,Stop]
    Compromis : SIA finds something compromised : enum : enum[Oui,Non]
    Avis : Second opinion of Conti on the stop : enum : enum[Accord,Refus]

[Workers]
    MIA : Maintenance
    SIA : Securite
    LIA : Live_Orchestration
    Conti : Surveillance
    Mesure : Mesure_Critere
    A : Attention

[Pipeline]
    @MCO::Memory.GetUsages >> @Releve.RAM
[Releve.RAM]
    Check( $MemoryUsage : @Releve.Critere_RAM : @Releve.RAMHaute ) >> @Releve.Swap
[Releve.RAMHaute]
    ## MIA presents the 5 most resource-hungry processes to SIA; SIA decides, Laisser (leave) or Stop, and names the process
    $Decision = [ $RAMTop5Process >> MIA >> SIA ]
    >> $ProcessToStop = [ $RAMTop5Process >> SIA ]
    >> Check( $Decision : @Releve.Critere_Stop : @Releve.Arret ) >> @Releve.Swap
[Releve.Arret]
    ## Conti gives a second opinion before the stop, Destructive Tool
    $Avis = [ $ProcessToStop >> Conti ]
    >> Check( $Avis : @Releve.Critere_Avis : @Releve.Stop ) >> @Releve.Swap
[Releve.Stop]
    @MCO::Memory.Stop >> @Releve.Swap
[Releve.Swap]
    Check( $SwapUsage : @Releve.Critere_Swap : @Releve.SwapHaut ) >> @Releve.Pic
[Releve.SwapHaut]
    ## MIA passes the information up to SIA; SIA verifies that nothing is compromised
    $Compromis = [ $SwapUsage >> MIA >> SIA ]
    >> Check( $Compromis : @Releve.Critere_Compromis : @Releve.Alerte ) >> @Releve.Pic
[Releve.Alerte]
    A >> Go
[Releve.Pic]
    Check( $SwapPeakUsage : @Releve.Critere_Pic : @Releve.Augmentation ) >> Go
[Releve.Augmentation]
    ## LIA indicates that the memory should be increased
    LIA >> Go
[Releve.Critere_RAM]
    ## criterion: $MemoryUsage above $MaxMemoryUsage
    Mesure << [$MemoryUsage > $MaxMemoryUsage]
[Releve.Critere_Stop]
    ## criterion: SIA has decided Stop
    Mesure << [$Decision = Stop]
[Releve.Critere_Avis]
    ## criterion: Conti agrees to the stop
    Mesure << [$Avis = Accord]
[Releve.Critere_Swap]
    ## criterion: $SwapUsage above $MaxSwapUsage
    Mesure << [$SwapUsage > $MaxSwapUsage]
[Releve.Critere_Compromis]
    ## criterion: SIA has found something compromised
    Mesure << [$Compromis = Oui]
[Releve.Critere_Pic]
    ## criterion: $SwapPeakUsage above $MaxSwapUsage
    Mesure << [$SwapPeakUsage > $MaxSwapUsage]
```

---

## 10bis. CONSTRUCTS

> **Dedicated chapter.** All the material on the *named Constructs* of LIA-Code is consolidated **here, and nowhere else**. The normative body (lexicon §3, algebra §7, examples §9) carries only **references** to this chapter. `{Doubt}` is the canonical Construct.

### 10bis.0 Framework Definition of a Construct (P1-safe)

A **Construct** is an assembly of reasoning primitives; a primitive alone is not a Construct. A **named Construct** (`{Doubt}`, `{Guess}`, `{Dunn}`, `{Within}`, reducible `@I{…}`) is a named/abbreviated form whose semantics is **entirely defined by its Linear form down to the existing primitives** (P1 proof by the Linear form); `@I{…}` is a Construct only when reducible (all target Contexts foreseen, Linear form displayed), otherwise it is the primitive `@I`, which opens the unforeseen (§10bis.12); a Construct may also be written linearly, directly in primitives (§10bis.14).

A Construct **is not a primitive**: it does not appear in the lexicon (§3) and **never increments the count**, which remains **25** (§3.7). Three obligations for every Construct:

1. **Proof of a total Linear form** down to primitives (every form of the Construct is rewritten in primitives, without remainder);
2. Honest **dating** (date of appearance of the form, without antedating);
3. **Primitive boundary**: a Construct *mobilizes* primitives; it does not *contain* them and does not *create* any. In particular, the relation operators `~`/`^` (primitives #24/#25) remain defined in §3.3bis; this chapter **uses** them without redefining them.

> **Linear form.** The Linear form is the form that results from Compilation, organized in identifiable, hence replayable, sections by means of the characters `[` and `]`. It allows a part of the equation to be replayed, and thus the proof or the refutation to be approached.
>
> **GOLDEN RULE.** No Construct without a Complete Linear Form. Every Construct is presented **WITH its Linear form**: a Construct without a displayed Linear form is a **forbidden black box**. **Admission criterion:** if the Linear form is not **total** (the form is not entirely rewritten in primitives), then the supposed Construct is a **primitive in disguise**, admission is refused and the question **goes back to the P1 debate** (proof of irreducibility required for a primitive).
>
> The catalog (§10bis.11) applies this rule line by line. **Only written exception:** the re-spawn under the Admonition, relocation of the R axis of the relational `{Doubt}`, is a compiler operation, named as such, outside the 25 primitives; the Linear form of `{Doubt}` is total apart from this re-spawn (§6.4, §10bis.9).

*This definition sets the framework **without violating P1**: naming a composition “Construct” confers no primitive status on it, and the count remains 25.*

**Several instances.** The same Construct may appear several times in a Book. Every instance is named, even if it is the only one in the Book. It is declared once under the `[Constructs]` chapter, by its type and its name (`[Guess.Name]`); its sub-paragraphs are written `[Name.Sub]`. The instance name is unique in the Book and is not also a chapter name. Internally, the compiler keeps the full name `Main.Constructs.Guess.Name.Sub` (WhereAmI, trace).

**Function called by Call**. A called Construct (`{Guess}`, `{Within}`, `{Dunn}`) is a **function**: its call is a **Call**, which keeps the return address. The call is written in a pipeline with the short name of the instance, its statements and its outcomes: `>> {Tri}( $Mesure : @Revoir, , @Parier )`.

The chosen outcome executes **inside the instance**; the end of the instance is the **implicit Return**; execution resumes at the step written after the call, which is the **continuation of the outcomes with no slot** (Fallback). A slot that carries a label is a Goto: there is no coming back, except in a Fork branch closed by a Sync, where it counts as a Call (§5.7).

In `{Tri}( $Mesure : @Revoir, , ) >> A`, after `Dehors` execution goes to `Revoir` and `A` is not played; to reach `A` after `Revoir`, the Writer writes it at the end of `Revoir`. An instance counts as **a single Paragraph**: a jump to a label of the instance is a Jump there, allowed; a Long Jump, a Far Jump or a thermal jump targeting the outside, written in the instance, is a compile-time error; an instance is never entered by a jump, it is called.

In an outcome, a Worker is a Call that returns. The values returned by an instance go through `export:`, written once in its header; a variable written in the instance and read after the Call without being exported there is a compile-time error.

The caller routes on the outcome where the instance finished through the slots of the call (§5.5). A RunTime Error raised in an instance is caught by no enclosing Construct: it stops the Book.

**Call form.** A Construct is called by the **short name** of its instance, followed, in parentheses, by its **statements** and then its **outcomes**: `{Name}( Statement1, …, Statementn : Outcome1, …, Outcomen )`. The short name suffices because the instances and the Workers are declared before `[Pipeline]` (§4.1) and their short names are unique in the Manifest; the compiler keeps the long name, `Main.Constructs.Within.Tri`, for its internal organization. The call reads from left to right: what is judged, then by which criteria, then where to go.

- **Statements.** Before the `:`, separated by commas. The statement is written only at the call, never in the header of the instance. A statement is a string, or a variable: the value that the Book has produced and that the Construct judges.
  `{Tri}( $Mesure : … )` · `{Achat}( "c established", "c refuted" ) >> A` (without routing, the call carries only its statements)
- **Criteria.** A `{Within}` or a `{Guess}` may receive its two criteria at the call, just after its statement: first the inside criterion (`{Within}`) or acceptance criterion (`{Guess}`), then the opposable criterion, that of the `_Dehors`, written without negation. A criterion never reads a Variable (GF5): a Global or a local in place of a criterion is a compile-time error.
  `{Filtre}( $Mesure, "the measurement stays below the announced threshold", "the measurement exceeds the announced threshold" : … )`
- **Text or Constant.** A criterion, or a statement written as text, used only once in the Book, is written as explicit text or, if the writer prefers, as a Constant of type `texte`, declared in `[Constraints]` with its value and read by `$Name`. Used in several places in the Book, it is a Constant.
  `{Filtre}( $Mesure, $SourceCitee, $SourceContredite : … )`
- **Outcomes.** After the `:`, the call has as many slots as the Construct has outcomes, neither more nor less: by position, one slot per outcome, empty if need be, `{Tri}( $Mesure : @Revoir, , )`; `{Tri}( $Mesure : @Revoir, @Parier )` is a compile-time error.

  A call without any outcome (`{Achat}( "c established", "c refuted" ) >> A`) and named outcomes, of which a single one may be written, do not change. A slot carries the label where execution goes when the instance finishes on this outcome, like a routing route.

  In a Fork branch closed by a Sync, a filled slot counts as a Call: in `|{ {Tri}( $Mesure : @Revoir, , ) >> W3 : W2 } + >> A`, `Revoir` executes, returns, `W3` receives its result, then the branch reaches the Sync, which receives what `W3` returns; `A` is played in all cases. The slots strictly follow the order of reflected binary.
  `{Tri}( $Mesure : @Revoir, , @Parier )`
- **Fallback.** The Fallback of a Construct covers every untreated or unforeseen outcome: a slot left empty, or an outcome that the call does not name, takes the Fallback. It is not the backstop paragraph of the instance (`[Name.PariNonEtabli]` of a `{Guess}`), which executes inside the instance before the implicit Return and must still be written (non-floating rule, §10bis.10): the Fallback is the absence of a redirection.

  The 11 of a `{Guess}` and the 00 of a `{Within}` with a `Decidable` criterion are not unforeseen outcomes: they remain execution errors, which the Fallback does not mask.
- **Named outcomes.** A slot may also name the outcome.
  `{Lien}( "plausible link" : "PariTenu" >> @Debattre, "PariRefute" >> @Revoir )`
- **Withdrawn notations.** The bare call (`{Tri}` or `{Within.Tri}` without parentheses) and the statement written in the header of the instance are withdrawn in v1.0.2: compile-time error (§1bis). `export:` stays in the header of the instance.
- A Construct with more outcomes, declared by the Manifest Writer, has no notation in v1.0.2.

**Rules of the call.** The following points complete the call form.
1. *Statements.* Each statement is bound, by its position, to a reserved local of the instance: one or three for `{Guess}` and for `{Within}`, the statement alone (`$Pari`, `$Enonce`) or the statement then its two criteria, `{Parier}( "The measurement is stable", "small deviation", "large deviation" : @Tenu, @Refute )`; two for `{Dunn}` (`$Pour` then `$Contre`); any other number is a compile-time error.

   The compiler knows this number when it reads the call, because a Construct is written before being used, like a function (§4.1). The compiler writes the statement received at the head of the Linear form.
2. *Criteria.* An instance receives its criteria through its paragraphs (`[Name.Critere]` and `[Name.Critere_Dehors]`, or `[Name.CriteresAcceptation]` and `[Name.CriteresAcceptation_Dehors]`) or at each call, never both; when they are passed at the call, these paragraphs are not written, and the compiler writes them in the Linear form with the text received.

   “Never both” targets the pair criterion and opposable criterion; `Critere_Detail` remains a paragraph; the criteria received are specific to each call, like the statement (rule 7). A criterion passed as text is judged like a semantic Check, even on a numeric measurement; a criterion as a constraint, like a discrete Check; the `Decidable` line is written only in `[Name.Critere]`. A `{Dunn}` receives no criterion: its two statements are its texts.
3. *Repeated text.* The same text written in several calls is a compile-time error, whose message asks for a Constant.
4. *Order of the slots,* skipping the codes without an outcome: `{Dunn}` 00 `NonEtabli`, 01 `Refute`, 11 `Incertain`, 10 `Tenu` (four slots); `{Within}` 01 `Dehors`, 11 `Incertain`, 10 `Dedans` (three slots); `{Guess}` 01 `PariRefute`, 10 `PariTenu` (two slots); the backstop `PariNonEtabli` (00) falls under the Fallback and remains routable by its name; the 00 of `{Dunn}` is an outcome, with its slot; the 11 of a `{Guess}` and the 00 of a `{Within}` with a `Decidable` criterion remain execution errors, which the Fallback does not mask.

   The number of slots is that of the type: a `{Within}` instance that finishes on `Detail` or `Portee` (S3 default for the 11) is routed with named outcomes.
5. *Fallback.* It continues at the step written after the call, which is the continuation of only the outcomes with no slot; a slot that carries a label is a Goto, without return, except in a Fork branch closed by a Sync, where it counts as a Call (§5.7): the step written after the call then receives the result of the outcome played, and the branch reaches the Sync, `|{ {Tri}( $Mesure : @Revoir, , ) >> W3 : W2 } + >> A`. When the call is the last step, the frame ends, as after any last step; the step after the call receives the output of the last step of the outcome played (rule of the Call, §5.7); a named value goes through `export:`.
6. *Named outcomes.* In one and the same call, the outcomes are all named or all by position; an outcome that is not cited takes the Fallback; the named routing written after the call, `{Tri}( $Mesure ) >> |{ "Dehors" >> @Revoir }`, is still read as the same named outcomes.
7. *Withdrawn notations.* The long form `{Within.Tri}( … )` and the call by the label of the entry paragraph (`@Tri`) are also withdrawn; a Check exit, a routing route or a `Digg(@…)` that leads to a Construct goes through a Paragraph that writes the call; the locals of the instance are specific to each call; `lia: "1.0.1"` Books do not change.

**Examples of calls.** The three Constructs are called in the same way. The Book below shows:
1. `{Tri}( $Mesure : @Revoir, , @Parier )`: one statement, the Global `$Mesure`, and three slots by position, 01 `Dehors`, 11 `Incertain`, 10 `Dedans`; the slot of the 11 is empty: `Incertain` takes the Fallback;
2. `{Lien}( "plausible link" : "PariTenu" >> @Debattre, "PariRefute" >> @Revoir )`: named outcomes; the backstop `PariNonEtabli`, not cited, takes the Fallback;
3. `{Achat}( "c established", "c refuted" )`: two statements, `$Pour` then `$Contre`, and no outcomes; the four outcomes are wired in the instance; the Global `Score` leaves through the `export:` of the instance header, the only means of returning a named value on return from a Construct;
4. `{Filtre}( $Mesure, "the measurement stays below the announced threshold", "the measurement exceeds the announced threshold" : @Conclure, , @Recouper )`: the statement then its two criteria, as explicit text, because they are used only once; the instance `Filtre` writes no criterion paragraph;
5. `{Filtre}( $Mesure, $SourceCitee, $SourceContredite : … )`: the same criterion slots, filled by two Constants of `[Constraints]`, because these criteria are used in two places in the Book.

Outside a Construct, `$Mesure = W1` directly writes the Global, which `{Tri}` reads immediately.

```lia
Code(Ex_Appels_Constructs) {
    version: "0.1.0",
    lia: "1.0.2",
    intention: Analytique
}

[Constraints]
    SourceCitee : Reliability criterion : texte = "the source is cited and dated"
    SourceContredite : Opposable criterion : texte = "another dated source contradicts the measurement"
[Globales]
    Mesure : Result of the analysis : texte
    Score : Risk score : float : range[0,1]

[Workers]
    W0 : Observation
    W1 : Analyse
    W2 : Etude
    A : Attention

[Constructs]
[Within.Tri]
[Tri.Critere]
    W2
[Tri.Critere_Dehors]
    W2
[Tri.Dehors]
[Tri.Incertain]
    W2
[Tri.Dedans]
    W2
[Guess.Lien]
[Lien.Operation]
    W2
[Lien.CriteresAcceptation]
    W2
[Lien.CriteresAcceptation_Dehors]
    W2
[Lien.PariRefute]
    A
[Lien.PariTenu]
    A
[Lien.PariNonEtabli]
    A
[Dunn.Achat]
    export: [Score]
[Achat.NonEtabli]
    A
[Achat.Refute]
    $Score = W2
[Achat.Incertain]
    A
[Achat.Tenu]
    $Score = W2
[Within.Filtre]
[Filtre.Dehors]
[Filtre.Incertain]
    W2
[Filtre.Dedans]
    W2

[Pipeline]
    W0 >> @Examen
[Raisonnement.Examen]
    ## 1. one statement, three slots by position (01 Dehors, 11 Incertain empty, 10 Dedans)
    $Mesure = W1 >> {Tri}( $Mesure : @Revoir, , @Parier )
[Raisonnement.Revoir]
    W2 >> @Verifier
[Raisonnement.Parier]
    ## 2. named outcomes; the backstop PariNonEtabli, not cited, takes the Fallback
    {Lien}( "plausible link" : "PariTenu" >> @Debattre, "PariRefute" >> @Revoir )
[Raisonnement.Debattre]
    ## 3. two statements, For then Against, without outcomes; Score leaves through export:
    {Achat}( "c established", "c refuted" ) >> A
[Raisonnement.Verifier]
    ## 4. the statement then its two criteria, as explicit text (only once in the Book)
    {Filtre}( $Mesure, "the measurement stays below the announced threshold", "the measurement exceeds the announced threshold" : @Conclure, , @Recouper )
[Raisonnement.Recouper]
    ## 5. criteria as Constants: they are used here and in Conclure
    {Filtre}( $Mesure, $SourceCitee, $SourceContredite : @Conclure, , @Conclure )
[Raisonnement.Conclure]
    $Mesure = W2 >> {Filtre}( $Mesure, $SourceCitee, $SourceContredite ) >> A
```

**Writing the parameters.** In a written form, “…” abbreviates all the parameters: it is not a hole, and the form does not exempt one from supplying them all.

### 10bis.1 `{Doubt}`, the Canonical Construct

`{Doubt}` is the **canonical Construct** of LIA-Code. Built ON TOP OF the existing primitives, it has its Linear form in the Manifest. Analogy: macro-assembler; the opcodes do not change, the composition vocabulary expands.

Notation in `[Pipeline]`: `{Doubt}`. Deployment: resolved through the `[Doubt]` chapter (§4.1).

**`{Doubt}` is LIA-Code's Construct of doubt**, questioning *after* the operation. Its three thermal actions (Stay, Digg, Fly) cover the challenge on the ΔT axis (thermal regime, §10bis.8); its relational regime (§10bis.9) covers the Context/Intention axes.

Its **sibling** `{Guess}` (§10bis.10) carries the symmetrical gesture, the wager *before* the operation. P1 applies at the Construct level as at the primitive level: **each Construct has an integral Linear form in primitives** (golden rule §10bis.0). **Primitive cardinality unchanged. Zero additions.**

**Manifest obligation.** Since `{Doubt}` is a **Construct**, any program that invokes it **MUST supply its `[Doubt]` block** in the manifest, otherwise **compile-time error**. This is the **parallel** of the non-floating rule of `{Guess}` (verdict with wired destinations): a Construct without its resolution table is a forbidden black box (§10bis.0).

### 10bis.2 EBNF Grammar: Manifest Extension

```ebnf
(* Main chapter: §4.1. *)
doubt_section   ::= '[Doubt]' doubt_entry*
doubt_entry     ::= 'B(' entier ')' ':' condition '>>' action
(* POSITIONAL targeting by branch B(k); at most one entry per branch *)
condition       ::= constraint_expr
action          ::= 'Stay' | 'Digg' | 'Fly' | 'Digg(' label ')' | 'Fly(' label ')'
```

> `doubt_comment` is withdrawn (§4.6). A comment at the end of a `B(k)` entry is placed on a separate line starting with `#`.

### 10bis.3 Construct `{Doubt}`: Format and Invariants

Doubt is **one condition per branch** of the affected Fork, not a global state. The condition IS the doubt.

**Deployment rule** for each entry Wi:

```
condition held + Stay      →  Wi << [condition && D=0]
condition held + Digg      →  Wi << [condition && D<0]
condition held + Fly       →  Wi << [condition && D>0]
condition not held         →  Wi unchanged
fork not cited             →  never doubted
```

**The three actions:**

| Action | ΔT | Semantics |
|--------|----|-----------|
| `Stay` | D=0 | Same T, **TERMINAL confirmation**: the branch **leaves the doubt** (not iterable). Criterion: the output is **invariant** under perturbation of both axes (enriched context AND refined intention); it is then obvious, converged. |
| `Digg` | D<0 | T goes down, **Rigor**: dig deeper, reduce uncertainty |
| `Fly`  | D>0 | T goes up, **Alternative**: explore, generate something new |

**ABSOLUTE INVARIANT:** y axis = Intention **UNCHANGED** in all three cases. Only the x axis = ΔT is modulated. z axis = Context: optional through `C(ctx)`.

**Table per branch.** The `[Doubt]` block is a **table per branch**: `B(k) : bounds >> Digg | Fly`. **POSITIONAL targeting** by `B(k)` (the branch index in the Fork), never by Worker name (a source of ambiguity). **Uniqueness:** at most **one** entry per branch per `[Doubt]` section. **Invariant `Digg AND Fly = 0`** carried at the **nominal** level (parity with the mask of §10bis.8): a branch cannot be both `Digg` and `Fly`; violation = **compile-time error**.

**Doubt engine (generator).** The generator of doubt is the **output out of Range**: a branch whose output falls **outside** the declared Range makes a **finding**, constructed on the Dehors side, which triggers the doubt; a branch **without output** is **not held** (LIST R3); **inside** the Range = **Stay**. Same verdict engine for `{Doubt}` and for `{Guess}` (§10bis.10); `{Within}` tests in the same way inside, outside or at the frontier (§10bis.15).

**Design constraint, sequential modulation:** the doubted branches are processed sequentially, in the order of declaration. *Formal justification:* under parallel modulation, `Divg(Wi, Sigma[-])` depends on the consensus, which depends on all the branches, a circular dependency that invalidates independent termination per branch (Theorem D1). *Cognitive justification:* consistent with the Miller 1956 limit (7±2).

### 10bis.4 Theorem D1: Termination by Construction

**Statement:** for every fork Wi subjected to `{Doubt}`, the sequence of Shump- terminates in a finite number of iterations.

**Proof (thermal bound, discrete spectrum):**

```
The thermal spectrum is DISCRETE: 7 levels {0.05,0.20,0.35,0.50,0.65,0.80,0.95},
of quantum δT = 0.15 = MINIMUM step (no finer step). Zeno impossible.
Each Digg/Fly consumes at least δT_min = 0.15 of a FINITE thermal budget.
N_Digg ≤ ⌊(T − T_min)/δT⌋ ≤ 6 < ∞   → thermal floor.
N_Fly  ≤ ⌊(T_max − T)/δT⌋ ≤ 6 < ∞   → thermal ceiling.
Stay is TERMINAL: it takes the branch out of the doubt (not iterable), it ends the branch.
At the bound, D<0 (resp. D>0) can no longer be satisfied → stop. D1 immediate (at most 7 levels). □
```

**P4 link:** D1 is the formal proof that “every divergent process has an intrinsic mechanism of correction”, through the geometry of the discrete and finite thermal spectrum.

### 10bis.5 Conjecture C1: Contractivity and the Attractor ! (Banach)

**Statement (conjecture, not proved):** under Digg-dominant conditions (majority of D<0, Divg decreasing toward 0), `{Doubt}` is a contracting operator with constant k < 1 in [0,1]² = Divg × T, converging toward the attractor `!` as its unique fixed point (Banach).

**Status:** k < 1 is not established for the general case (Fly can be expansive). C1 is not required for D1. Line of research.

### 10bis.6 Fractality of `{Doubt}`

A `{Doubt}` may contain `{Doubt}`s → P3 (Fractality) applied to Constructs. Each level bounded by D1 → finite recursion. The reference from a `[Doubt]` entry to an external Manifest has no form in v1.0.2: it is postponed to v1.0.3.

### 10bis.7 Complete Canonical Example

```lia
Code(Analyse_Strategique) {
    version:   "1.0.0",
    lia:       "1.0.2",
    intention:  Technique,
    contextes: [Infrastructure, Tresorerie, Gouvernance],
    gravity:    0.7
}

[Constraints]
    eps  : Divergence threshold           : float : range[0,1] = 0.2
    tau  : Minimum confidence threshold   : float : range[0,1] = 0.7
[Globales]
    Divg : Distance fork / Sync consensus : float : range[0,1]
    Conf : Confidence score of the fork   : float : range[0,1]
[Doubt]
## POSITIONAL table per branch, sequential modulation (§10bis.3)
## Fork |{ W2 : W3 : W4 } → B(1)=W2, B(2)=W3, B(3)=W4
## B(1) : missed consensus → rigor
    B(1) : Divg(B(1), Sigma[-]) > $eps  >> Digg
## B(2) : useful divergence → explore
    B(2) : Divg(B(2), Sigma[-]) > $eps  >> Fly
## B(3) : low confidence → confirm
    B(3) : Conf(B(3)) < $tau        >> Stay

[Workers]
    W0 : Routeur
    W1 : Reframeur @3
    W2 : Reducteur @!2
    W3 : Challengeur << D<0
    W4 : Explorateur @I
    A : Attention

[Pipeline]
    W0 >> W1 >> {Doubt}|{ W2 : W3 : W4 } - >> A
```

> **§10bis.2 and §10bis.7.** The comments at the end of a `B(k)` entry are placed on a separate line; the identifiers `Réducteur`, `ε`, `τ` are replaced by `Reducteur`, `eps`, `tau`; `lia:` is declared; the thresholds are written `$eps`, `$tau` (§4.5). The corrected form is derivable in v1.0.2; Workers with a modifier are written in line under `[Workers]` (`W1 : Reframeur @3`).

**Anchoring of the doubt.** Parametric doubt binds to an **OPEN** Fork: `{Doubt}` modulates the branches *before* the closing, never after. The form `} op >> {Doubt}` (doubt after the Sync) is **forbidden**: after the closing there are no branches left to doubt.

**Normative order:** doubt **per branch** THEN aggregate (Sync `op`). **Loop (MODEL A, iterative, fixed point):** provisional Sync, doubt per branch, `Digg`/`Fly`, re-Sync, bounded by the thermal budget D1 (§10bis.4); at **stability**, the final aggregate moves forward (`Flow`).

A “not established” (00) coming up from a branch leaves loop A and goes to the calling frame: one does not doubt what is not established.

### 10bis.8 Thermal Mask `{Doubt}(0b…)`, Construct

**Notation.** **Compact** form of `[Doubt]` for a Fork of N branches (N ≤ 8):

```
{Doubt}(0b<active>) : [ Digg:0b<m_d>, Fly:0b<m_f> ]
```

One **bit per branch**, weight `2^(k−1)` for branch `B(k)`, k from 1 to N (read **from right to left**; least significant bit = `B(1)`). `active` designates the doubted branches; `Digg`/`Fly` carry the action on these branches. **`Stay` is implicit**: it covers the doubted branches that are neither in `Digg` nor in `Fly`.

**BLOCKING invariant.** No rank has its bit at 1 both in `Digg` and in `Fly`: a branch cannot be simultaneously cooled (`Digg`) and heated (`Fly`), an insoluble contradiction. Violation → **compile-time error**.

**NON-blocking filter.** A bit set **outside `active`** but designating an **existing branch** (within the bounds) is cleared (`Digg` and `Fly` keep only the bits of `active`): a slip that is **reported (WARNING)**, non-blocking, consistent with P0 (the language magnifies, reality decides).

**Bounds of the mask.** (i) A bit with index **≥ N** (**non-existent** branch) is a **compile-time error** (and not a WARNING). (ii) *Not applicable*: a Fork has at most 8 branches (§4.7). v1.0.0 provided here for the compile-time error of a compact mask on a Fork N > 8 and the reference to the nominal `[Doubt]`. (iii) The **effective compact range** is therefore `[2, 8]` (lower bound: `n ≥ 2`, §4.2; upper bound: `N ≤ 8`).

**P1 proof, total Linear form down to the nominal `[Doubt]` (§10bis.3).** For each branch k from 1 to N, bit k−1 (least significant bit = B(1)) (v1.0.0 numbered the branches here from 0 to N−1, and from `B(1)` to `B(n)` in the `[Doubt]` table):

```
active[k−1]=0                               →  B(k) unchanged             (fork not cited)
active[k−1]=1 and Digg[k−1]=1               →  B(k) << [cond_k && D<0]    (Digg)
active[k−1]=1 and Fly[k−1]=1                →  B(k) << [cond_k && D>0]    (Fly)
active[k−1]=1 and Digg[k−1]=0 and Fly[k−1]=0 →  B(k) << [cond_k && D=0]   (implicit Stay)
```

Only one numbering is visible to the writer, `B(1)` to `B(n)`; the mask remains an encoding.
Each bit at 1 produces **exactly** one nominal `[Doubt]` entry; the invariant (no bit common to `Digg` and `Fly`) excludes any fifth case. The Linear form is therefore **total**: the mask is an **admissible Construct, zero new primitives**, pure syntactic sugar over `{Doubt}` (§10bis.0).

**Example.** Fork `|{ W0 : W1 : W2 : W3 }`, doubt W0/W1/W3, dig deeper into W0 and W3, explore W1:

```
{Doubt}(0b1011) : [ Digg:0b1001, Fly:0b0010 ]
```

has the Linear form `B(1)=W0 ← Digg`, `B(2)=W1 ← Fly`, `B(4)=W3 ← Digg`, `B(3)=W2` intact (bit 2 of `active` at 0; numbering `B(1)` to `B(n)`). Here `Stay = 0b0000` (no confirmation); no bit is common to `Digg` and `Fly` (invariant respected).

### 10bis.9 Relational `{Doubt}`, Linear Form

**Notation.** The relational `{Doubt}` is written with the relation operator, without brackets, followed by the axis, then by the Fork: `~ C |{ … }` or `^ C |{ … }` to doubt the **Context**, `~ I |{ … }` or `^ I |{ … }` to doubt the **Intention**, `~ R |{ … }` or `^ R |{ … }` to doubt the **Role**.

Both the Role and the identity of the Agent are contained in its **Admonition**: to doubt the Role is to call the Admonition into question. On re-spawn, **the identity remains the same: the Role and the remit are those of the new Admonition**. The axes combine: `~ ICR |{ … }` doubts the Intention, then the Context, then the Role, by tiers; each letter appears at most once, in whatever order one likes: the tiers always follow the frugal escalation (§7.9.4).

Such a pipeline line is not a section header. When the question is not resolved, one does not call into question the result, what comes out of the Fork: one calls into question the Context, the Intention or the Role.

The **relational regime** of `{Doubt}` (doctrine §7.7) localizes *where* to doubt on the Context / Intention / Role grid, **then applies**. **Total** P1 Linear form for the C and I axes, mobilizing only existing primitives, apart from the `⟨re-spawn⟩` relaunch common to the three axes; for the R axis, the relocation is the **re-spawn under the Admonition** found, a **compiler operation**, outside the 25 primitives, which has no Linear form in LIA-Code: it is the machinery beneath the language, which the spec does not describe:

```
{Doubt} C  ≡  ^ C |{ contexts }    >> C(_)  >> ⟨re-spawn⟩     (Specify / Generalize)
{Doubt} I  ≡  ^ I |{ intentions }  >> @!_   >> ⟨re-spawn⟩     (reassign the Intention)
{Doubt} R  ≡  ^ R |{ roles }       >> ⟨re-spawn under the Admonition _⟩  (reassign the Role)
```

**Combined doubt, by tiers.** A combined doubt does not set all its axes at once: it climbs by tiers (P1, §7.9.4), the cheapest first, the Intention, then the Context, then the Role, whatever the order in which the letters are written (`ICR` or `CRI`). The measurement is made once: `^`/`~` locate the coordinate `_` on all the cited axes, and each tier reads its share of it. Each tier relocates one axis, then relaunches. If the question is then resolved (output within the Range: Stay, terminal, §10bis.3 and §10bis.4), the doubt stops at that tier; the next tier is played only if the doubt remains. An axis once set stays set as one climbs; at the last tier, all the cited axes are set. The cost of an axis is its rank in the escalation, not a count of instructions.

```
{Doubt} ICR  ≡  ^ ICR |{ … }  >> @!_   >> ⟨re-spawn⟩                   (tier 1: the Intention)
                              >> C(_)  >> ⟨re-spawn⟩                   (tier 2: the Context, if the doubt remains)
                              >> ⟨re-spawn under the Admonition _⟩     (tier 3: the Role, if the doubt still remains)
```

A two-axis doubt keeps only its own tiers: `~ IC` stops at the Context, `~ CR` starts at the Context.
- **Measurement:** `^`/`~` (primitives §3.3bis) locate the coordinate of E (argmin/argmax of the divergence field).
- **Relocation:** a **context switch** `C(_)` (C axis), an **Intent-Force** `@!_` (I axis) or the re-spawn under the Admonition found (R axis) brings the frame **to** the coordinate `_` computed upstream by `^`/`~`. The frame is **relocated** (the value of the axis is set), the branches of the Fork are **not re-swept**: **no pleonasm** (§7.6). This is what answers “why not just `C(ctx)`”: it is `C`, but at a coordinate *computed* by the doubt.
- **Typing (Axiom O).** The coordinate of E (context, intention or role) **is** the argument expected by `C(_)`, `@!_` or the re-spawn; Axiom O makes `^ >> C(_)` the **only legal route** to this coordinate. Well-typed form.
- **Boundary.** The Construct **mobilizes** `^`/`~` (and the switch `C` / the Intent-Force); it does not **contain** them (defined in §3.3bis / §3.1). Zero new primitives: the re-spawn of the R axis is a compiler operation, not a primitive.

### 10bis.10 `{Guess}`, Construct

**Role.** The **sibling** of `{Doubt}`: `{Guess}` **wagers BEFORE** (with a criterion), where `{Doubt}` **questions AFTER**.

**Form.** `{Name}( "wager" : … )`, or `{Name}( "wager", acceptance criterion, opposable criterion : … )`, is a **Call** (§10bis.0): its statement is the wager, received in `$Pari`, a reserved local of the instance. A `{Guess}` is a **Fork of two Checks**. The instance is declared under `[Constructs]` by `[Guess.Name]`. Its paragraphs are written `[Name.Sub]`:
- `[Name.Operation]` carries the **resolving operation**: the wager stays to the left of the operation;
- `[Name.CriteresAcceptation]` carries the acceptance criteria of the wager; `[Name.CriteresAcceptation_Dehors]`, written by the Manifest Writer, carries the opposable criterion, that of the refutation; these two paragraphs are not written when the criteria are passed at the call (§10bis.0);
- the outcomes `[Name.PariTenu]` (10), `[Name.PariRefute]` (01) and the backstop `[Name.PariNonEtabli]` (00).

An operation of `{Guess}` written outside `[Name.Operation]` is a compile-time error; so is a `[Guess.Name]` instance without a `[Name.Operation]` paragraph. A step written after the call `{Name}( … )` in the calling pipeline is not the backstop: it is the **caller's continuation**, reached after the outcomes with no slot (Fallback).

**Prove or refute.** `{Guess}` is a two-way routing with a backstop for the third; it does not consume the Surprise (a Construct that consumes it is a `{Dunn}`). It asks two questions of what is asserted: can it be proved, and can it be refuted? The proof queries `@CriteresAcceptation` and leads to `PariTenu`; the refutation, by a constructed counter-example, queries `@CriteresAcceptation_Dehors` and leads to `PariRefute`.

With neither proof nor refutation, execution takes the backstop `PariNonEtabli`, inside the instance. If both the proof and the refutation succeed, it is the criteria that must be revised: this is an **execution error** (RunTime Error), which stops the Book; no outcome is taken.

**`_Dehors` paragraph.** The opposable criterion is written in a `<Criterion>_Dehors` paragraph, written by the writer, without negation: it is a constructed refutation, not the contrary of the criterion. It is required: a `{Guess}` whose `_Dehors` paragraph is missing, with no opposable criterion passed at the call, is a compile-time error. Same rule for `{Within}` (§10bis.15).

**Linear form (P1, total).** It is an assignment, the operation and a Fork, written by the compiler **inside the instance**:

```
{Name}( "P" : … )     with   [Name.Operation]
   has Linear form, inside the instance
$Pari = "P" >> @Operation >> |{ Check("$Pari tient @CriteresAcceptation") >> @PariTenu : Check("$Pari tient @CriteresAcceptation_Dehors") >> @PariRefute } >> @PariNonEtabli
```

The assignment sets `$Pari`, a local of the instance, with the statement received from the call (§5.11). `@Operation` targets the `[Name.Operation]` paragraph of the instance (written bare, `Operation` would be a Worker); the operation executes; the Fork of two Checks returns the verdict. `$Pari` is a text: both Checks are **semantic** (§3.2); each is an assertion: held, it continues to the jump of its branch; not held, it stops the branch.

This Fork is **without a Sync**: each branch is a jump, and these jumps are **Jumps within the instance**. Both Checks are evaluated before a jump leaves: this is the **evaluation barrier**; the general rule of the Fork without a Sync is not changed.

At most one jump leaves. The continuation of the Fork, the backstop `@PariNonEtabli`, is reached only if no jump has left, with neither proof nor refutation (case 00). Proof and refutation at once (case 11): execution error. The chosen outcome executes inside the instance; a Worker in it is a Call that returns; the end of the instance is the **implicit Return**, and execution resumes at the step written after the call, unless the slot of the outcome carries a label (Goto, §10bis.0).

The Linear form mobilizes only an assignment, the Fork, two Checks (#13) and labels: no new primitive; the count remains 25.

Codes, in reflected binary: backstop `PariNonEtabli` 00, `PariRefute` 01, `PariTenu` 10; 11 (proof and refutation at once): execution error. **Order of the bits.** In the three Constructs with a 2-bit mask (`{Guess}`, `{Within}`, `{Dunn}`), the **left bit** is the Held side: the proof (`{Guess}`), Dedans (`{Within}`) or the For (`{Dunn}`); the **right bit** is the **Opposable** side: the refutation, Dehors or the Against; the Linear form always writes the Held side in the left branch, and a held Check sets the bit of its position.

The case 11 of a `{Guess}` signals that the statement of the proof, that of the refutation, or both, are **badly formulated**: this is an execution error. It stops the Book and is recorded in the trace; it is caught by no enclosing Construct (§5.6).

**Backstop.** The backstop `[Name.PariNonEtabli]` is always written, empty if need be; its absence is a compile-time error. `{Guess}` has no S3 default: `Detail` and `Portee` serve only the 11 of `{Within}` (§10bis.15).

**Routing in the caller.** The caller routes on the outcome through the slots of the call (§10bis.0, §5.5): `{Name}( "P" : "PariRefute" >> @Revoir )`. A single named outcome is allowed; an outcome that is not cited continues.

**Fork of two Checks.** A four-way routing is a Fork of two Checks, one Established, the other Refuted, each with its exit route: this is the original notation of `{Dunn}`. In v1.0.1, it was read as a Fork of two `{Guess}`; in v1.0.2, a `{Guess}` is itself a Fork of two Checks, and this reading no longer applies.

At the level of this Fork, and only there, the state 11 exists: established and refuted at the same time, it is Surprise; 00, neither one nor the other, is Frustration. It is the Fork of two Checks of §5.5, which is the Linear form of `{Within}` and `{Dunn}`.

**Verdict.** The Linear form of `{Guess}` is unique; only the type of the verdict is **inherited from the operation**: operation with a discrete verdict → `Check`; value → `Divg` (deviation from the wager); coordinate → wager on a branch (R4).

**BLOCKING INVARIANT, non-floating.** `{Guess}` is **well formed iff** its instance carries a **resolving operation** (`[Name.Operation]`), its two criteria and its outcomes: a **continuation** for **HELD** (`PariTenu`), a **consumer** for **REFUTED** (`PariRefute`) and a **backstop** for **not established** (`PariNonEtabli`, always written).

A **dangling verdict** = **compile-time error**. Without an operation, no verdict can be produced: a *floating wager* is an abstraction, not a wager; rejected counter-examples: “I wager that God exists”, “… when Humanity meets other species”.

The **anteriority** of the wager is **structural**, its position to the left of the operation (non-commutative), **not** a Phoenix-temporal order.

**Criteria.** The criteria of `{Guess}` never read a Variable: a criterion is a **Constant**, frozen before the judgment, or an **explicit text** passed at the call (GF5, §10bis.0). The criterion carries a **measurable statement**, distinct from the statement it judges; a discrete criterion is written as a constraint (§3.2): this is a **writing rule** in v1.0.2; its static check will come in v1.0.3.

**Coupling with `{Doubt}`.** A `{Guess}` may carry a `{Doubt}` in its operation, or write one in its `PariRefute` outcome (the refutation is a natural entry point for doubt); this coupling is never required.

**Status.** Zero primitives. **Pure Construct** (mobilizes an assignment, a Fork of two `Check` (#13) and, where applicable, `Divg`, all of which exist).

A falsifiable `{Guess}` follows `@I` (check §4.7): the question of the refutation makes it falsifiable.

Example: §10bis.12.

### 10bis.11 Catalog of the Constructs

**The pair of rigor.** `{Guess}` **commits before**, `{Doubt}` **tests after**: the two temporal bounds of rigor, both carried by the `>>`.

| Construct | Regime / form | Linear form | Blocking invariant |
|---|---|---|---|
| Thermal `{Doubt}` | `{Doubt}(0b…):[Digg/Fly]` (mask) | bitmask → nominal `[Doubt]` (§10bis.8) | no branch both in `Digg` and `Fly`; overflow filtered (WARNING) |
| Relational `{Doubt}` | `~`/`^` prefix + declared axis (`C`, `I`, `R`, combinable) | `^ axis \|{…} >> C(_) / @!_ / re-spawn under the Admonition` (§10bis.9); combined: by tiers, one relaunch after each tier | well typed under Axiom O; relocates without re-forking; R axis: exception written into the golden rule, the re-spawn is a compiler operation (§10bis.0) |
| `{Guess}` | call `{Name}( "wager" : … )`; instance `[Guess.Name]`, `[Name.Operation]`, `[Name.CriteresAcceptation]`, `[Name.CriteresAcceptation_Dehors]`, outcomes `PariTenu`, `PariRefute`, backstop `PariNonEtabli` | inside the instance: `$Pari = "wager" >> @Operation >> \|{ Check("$Pari tient @CriteresAcceptation") >> @PariTenu : Check("$Pari tient @CriteresAcceptation_Dehors") >> @PariRefute } >> @PariNonEtabli`: prove or refute (§10bis.10) | non-floating (resolving operation in the instance; two outcomes and a backstop); `_Dehors` paragraph required; 11 of a `{Guess}`: execution error; Call, implicit Return; named instance |
| `{Dunn}` | call `{Name}( for, against : … )`; instance `[Dunn.Name]`, outcomes `NonEtabli`, `Refute`, `Incertain`, `Tenu` | Fork of two Checks, inside the instance; contextual: `\|{ C(Pour) >> Check("$Pour") : C(Contre) >> Check("$Contre") } +`; text: `\|{ Check("$Pour") : Check("$Contre") } +` in the current Context (§10bis.13) | four outcomes, in reflected binary order: 00 NonEtabli, Frustration: relaunch (Fork Dig deeper \| Widen, Sync `+`, masks joined by Union bit by bit, re-routing), then acquisition (Phoenix; fast or slow route via LIA; Internal Validation bench = `{Dunn}`; human confirmation, engraving; 8 iterations and budget); 01 Refute; 11 Incertain, Surprise: same relaunch, then outcome Incertain (P0); 10 Tenu; Call, implicit Return; named instance |
| `{Within}` | call `{Name}( statement : … )`; instance `[Within.Name]`, `[Name.Critere]`, `[Name.Critere_Dehors]`, outcomes `Dehors`, `Incertain`, `Dedans` | inside the instance: `$Enonce = … >> \|{ Check("$Enonce tient @Critere") : Check("$Enonce tient @Critere_Dehors") } + >> \|{ @Dehors : @Incertain : @Dedans }` (§10bis.15) | three outcomes (01 Dehors, 11 Incertain, 10 Dedans; S3 default for the 11); `_Dehors` paragraph required; 00: the compiler does not report it; at Run, execution error if the criterion is marked `Decidable`, otherwise implicit “not established” Return, without an outcome; Call; named instance |
| Digg/Fly Constructs | sequential `X << D<0 >> X << D>0`, `X << D>0 >> X << D<0`; parallel `\|{ X << D<0 : X << D>0 } +`; Dig deeper/Rise identity `\|{ … : … } op` | written in primitives (resumption `<<`, flow `>>`, Fork, Sync) (§10bis.14) | the sequential form is non-commutative; Fork branch = whole sequence up to the `:`, without grouping |

> **Golden rule (§10bis.0) applied:** each row displays its total **Linear form** down to primitives; these Linear forms are written in full in their own paragraph (§10bis.10, §10bis.13, §10bis.15). The same Construct may appear several times in a Book (§10bis.0).
>
> **NOT in the catalog:** `~`/`^` (primitives §3.3bis, *mobilized* by the Constructs) and `!` (primitive §3.1); a Construct without a total Linear form would be a primitive in disguise, to be sent back to the P1 debate. Only written exception: the re-spawn of the R axis of the relational `{Doubt}` (§10bis.0, §10bis.9).

### 10bis.12 `@I{C1 : … : Cn}`, Construct

**Status.** `@I{C1 : … : Cn}` is a Construct only when it is reducible: all the target Contexts are foreseen (§5.10) and the Linear form is displayed. Otherwise it is not a Construct: it is the primitive `@I`, which opens the unforeseen. The form `@I{D1::C1 : … : Dn::Cn}` performs a change of Domain, hence of Book (§5.9).

**Linear form.** The reducible form has as its Linear form a Fork of the cited Contexts, then a verdict on what the branches have in common and what sets them apart. Writing of the Linear form, where `W` is the Worker that carried the `@I`: each branch switches into its Context by `C(Ci)`, then `W` reasons (`^`: convergence coordinate, in E; `-`: intersection of the results, in S). No new primitive:

```
W @I{ C1 : … : Cn }   has Linear form   ^ C |{ C(C1) >> W : … : C(Cn) >> W } -
```

The branches follow the order in which the Ci are written.

**Common and distant.** After the Sync, what is **common** to the branches is returned by the Intersection `-`, what is **distant** by the Difference `/`; both are returned. The verdict then comes back to the next step of the calling frame; a change of Chapter is written by a Long Jump, nothing is implicit.

**One Agent per Book.** When `@I{…}` opens several Books (qualified targets `D::C`), each opened Book is carried by its own Agent: each branch is an instance of its own (strict re-entrance, §5.11), named by its Context, which lives until the Sync and returns the result of its `Go`.

**A single target, primitive.** `@I{C}` with a single target is a simple jump: there is nothing to aggregate, and a reducer written after it is a compile-time error. The reducer exists only on the reducible form: written after a **primitive** `@I` (unforeseen targets), it is a compile-time error. An unqualified Context is taken in the calling Domain. The other guardrails of `@I` are those of §4.7: 1 to 8 targets, `@I` never as the last step, every target declared in `contextes`.

Example (reducible form: the three Contexts are declared, and named outside a target of `@I` by a Turn, hence foreseen; `{Guess}` follows `@I`; its instance is `[Guess.Lien]`, its operation `[Lien.Operation]`):

```lia
Code(Ex_I_Reductible) {
    version: "0.2.0",
    lia: "1.0.2",
    intention: Technique,
    domain: "Medecine",
    domaines: [Medecine],
    contextes: [BioMecanique, OxygenationSang, TroublesCoronariens]
}

[Workers]
    W0 : Routeur
    W1 : Analyste
    W2 : Analyste
    A : Attention

[Constructs]
[Guess.Lien]
[Lien.Operation]
    W2
[Lien.CriteresAcceptation]
    W2
[Lien.CriteresAcceptation_Dehors]
    W2
[Lien.PariRefute]
    A
[Lien.PariTenu]
    A
[Lien.PariNonEtabli]
    A

[Pipeline]
    W0 >> W1 @C(BioMecanique : OxygenationSang : TroublesCoronariens) >> W1 @I{ BioMecanique : OxygenationSang : TroublesCoronariens } >> {Lien}( "plausible link" )
```

Linear form of the targeted form in the example:

```
W1 @I{ BioMecanique : OxygenationSang : TroublesCoronariens }
   has Linear form
^ C |{ C(BioMecanique) >> W1 : C(OxygenationSang) >> W1 : C(TroublesCoronariens) >> W1 } -
```

Book in Linear form: identical to the Book of the example, except that `W1 @I{ BioMecanique : OxygenationSang : TroublesCoronariens }` is replaced in it by its Linear form (the `{Guess}` stays folded; its Linear form: §10bis.10):

```lia
Code(Ex_I_Reductible) {
    version: "0.2.0",
    lia: "1.0.2",
    intention: Technique,
    domain: "Medecine",
    domaines: [Medecine],
    contextes: [BioMecanique, OxygenationSang, TroublesCoronariens]
}

[Workers]
    W0 : Routeur
    W1 : Analyste
    W2 : Analyste
    A : Attention

[Constructs]
[Guess.Lien]
[Lien.Operation]
    W2
[Lien.CriteresAcceptation]
    W2
[Lien.CriteresAcceptation_Dehors]
    W2
[Lien.PariRefute]
    A
[Lien.PariTenu]
    A
[Lien.PariNonEtabli]
    A

[Pipeline]
    W0 >> W1 @C(BioMecanique : OxygenationSang : TroublesCoronariens) >> ^ C |{ C(BioMecanique) >> W1 : C(OxygenationSang) >> W1 : C(TroublesCoronariens) >> W1 } - >> {Lien}( "plausible link" )
```

Example (`Buccal` is declared but unforeseen, `Agriculture::Sols` is qualified: the form is not reducible, here it is the primitive `@I`, without a reducer; `{Guess}` follows `@I`):

```lia
Code(Ex_I_Cibles) {
    version: "0.2.0",
    lia: "1.0.2",
    intention: Technique,
    domain: "Medecine",
    domaines: [Medecine, Agriculture],
    contextes: [Cardio, Buccal, Agriculture::Sols]
}

[Workers]
    W0 : Routeur
    W1 : Analyste
    W2 : Analyste
    A : Attention

[Constructs]
[Guess.Lien]
[Lien.Operation]
    W2
[Lien.CriteresAcceptation]
    W2
[Lien.CriteresAcceptation_Dehors]
    W2
[Lien.PariRefute]
    A
[Lien.PariTenu]
    A
[Lien.PariNonEtabli]
    A

[Pipeline]
    W0 >> C(Cardio) >> W1 @I{Buccal : Agriculture::Sols} >> {Lien}( "plausible link" )
```

### 10bis.13 `{Dunn}`, Construct

**Status.** `{Dunn}` is a Construct, not a primitive; the count remains 25 (§3.7). Grammar: `construct_appel` (§4.2). It is the third named Construct of reasoning, after `{Doubt}` and `{Guess}`: `{Doubt}` modulates, `{Guess}` dares, `{Dunn}` investigates both sides of the case.

**Fork of two Checks.** A `{Dunn}` is a Fork of two Checks, the For and the Against (§5.5). Each branch reads held or not held; in intuitionistic language, there is no Not: “not held”, “not established”, never “false”. The two bits form the mask, read in reflected binary (00, 01, 11, 10), and give the four exits: multiple routes come from the Fork of two Checks, never from a Check alone.

**Statements at the call.** Like `{Guess}` and `{Within}`, `{Dunn}` is called by the short name of its instance (§10bis.0); its two statements are written at the call, the For then the Against: `{Name}( "c established", "c refuted" )`. They are bound to `$Pour` and `$Contre`, reserved locals of the instance. **Contextual notation**: when the Book declares the Contexts `Pour` and `Contre` (`contextes: [Pour, Contre]`), each Check executes in its Context. Linear form displayed:

```
{Name}( "c established", "c refuted" )
   has Linear form, inside the instance
$Pour = "c established" >> $Contre = "c refuted" >> |{ C(Pour) >> Check("$Pour") : C(Contre) >> Check("$Contre") } +
```

**Text notation.** Without these Contexts, the Linear form is `|{ Check("$Pour") : Check("$Contre") } +`, in the current Context. The v1.0.1 call with arguments, `{Dunn.Name}( … : … )`, is a notation withdrawn in v1.0.2: compile-time error (§1bis).

**Mask.** The Fork of `{Dunn}` is parallel; its closing returns a 2-bit mask. The mask has its own encoding: left bit = For, right bit = Against; the For is always written in the left branch. It does not enter into the numbering `B(1)`…`B(n)` of Fork branches, which serves `{Doubt}`. The four states are read in reflected binary, in the order 00, 01, 11, 10.

| Mask (For, Against) | Verdict | State | Outcome |
|---|---|---|---|
| 00 | NonEtabli | **Frustration**: nothing holds | relaunch (Dig deeper and Widen in a Fork, supplied by the compiler), then acquisition if the Writer writes it |
| 01 | Refute | Against alone: constructed refutation | outcome Refute |
| 11 | Incertain | **Surprise**: both sides of the case hold, the reasoning has not been carried through | relaunch (Dig deeper and Widen in a Fork, supplied by the compiler), then, if the verdict does not change, outcome Incertain (escalation to P0) |
| 10 | Tenu | For alone: established | outcome Tenu |

Only one side held (01 or 10) settles the matter: that is the decision. Surprise (11) and Frustration (00) are not errors: they are two states of the reasoning, and each has its relaunch. The reasoning remains within intuitionistic language: a side that is not held is not a false side.

**Verdicts and outcomes.** The four verdicts bear the names `NonEtabli` (00), `Refute` (01), `Incertain` (11), `Tenu` (10), without accents. “Not held” remains the reading of the not-held exit of a Check (§3.2); 01, Against alone, is a constructed refutation, like the `@PariRefute` of `{Guess}` and the `@Dehors` of `{Within}`.

“Not established” is 00 in all the Constructs. The Authors of the language freely name the outcome paragraphs: these are those four names, which are imposed on the Manifest Writer. The four outcomes are all written; any other sub-paragraph of the instance carries the Linear form and is reached only by an internal Jump; a paragraph that is never consumed remains an error (§4.7).

**Paragraphs of the instance.** The instance is declared under `[Constructs]` by `[Dunn.<Name>]`; its outcomes are written `[<Name>.NonEtabli]`, `[<Name>.Refute]`, `[<Name>.Incertain]`, `[<Name>.Tenu]`, and its internal paragraphs `[<Name>.Interne_…]` (depth at most 8, §4.1).

**Relaunch and acquisition.** The relaunch is supplied by the compiler: it is always the Fork Dig deeper | Widen. Acquisition (Phoenix, search, bench, question to the human) exists only if the Manifest Writer writes it as internal paragraphs `Interne_…`, with the assistance of the Composer.

Without acquisition paragraphs, after the relaunch, a 00 that persists exits through `NonEtabli` and an 11 through `Incertain`; the question to the human is part of the acquisition: the Writer writes it; a `{Dunn}` called as a bench has a bench only if one is written for it.

Within the instance, they target one another by their short name, `@Tenu` (Jump). The variables of the instance are locals of the instance (§5.11).

**Four outcomes.** `{Name}( … )` is a Call (§10bis.0); its four outcomes are wired in the instance, in reflected binary order, 00, 01, 11 (after the relaunch), 10; the compiler deduces them from the reserved names of the instance; the call has four outcome slots, in the same order.

The four names `NonEtabli`, `Refute`, `Incertain`, `Tenu` are supplied by the Authors of the language: they are **imposed**, the writer neither chooses nor renames them; they are reserved for the outcomes; any other sub-paragraph of the instance carries the Linear form and is reached only by an internal Jump; a freely named sub-paragraph that no Jump targets would be a freely named outcome: compile-time error. `{Dunn}` is well formed if and only if its four outcomes are written (non-floating, like `{Guess}`); an outcome that merely hands control back is written empty, reduced to its header.

A jump to an outcome from outside the instance is a compile-time error; the named routing written after the call is read as the same outcomes named inside the call (§10bis.0).

**Routing on the outcome.** The caller routes on the outcome in which the instance ended through the slots of the call, by position or by name, without an exit operator:

```
{Name}( "c established", "c refuted" : , @Revoir, @Escalade, )
{Name}( "c established", "c refuted" : "Refute" >> @Revoir, "Incertain" >> @Escalade )
```

Rules: by position, the slots follow the order 00, 01, 11, 10, and an empty slot takes the Fallback; by name, a single outcome is allowed, the order is free (the name carries the meaning), the outcome name is written as a string, without `@`, and is not a label; an outcome that is not cited continues at the step that follows the call; no Sync. This form holds for every Construct.

**Several `{Dunn}`.** A Book may carry several `{Dunn}` (§10bis.0). Each instance is named, even when it is the only one in the Book, and carries its own outcomes and paragraphs. Everything that refers to an instance (paragraphs, labels, variables) goes through its name.

**The relaunch (00 and 11).** Frustration and Surprise have the same relaunch: a **Fork of two scenarios**, starting from the same Context at the same temperature. **Dig deeper** (Digg, zoom in): the Context is tightened and one goes into detail, in order to understand the proof.

**Widen** (Fly, zoom out): the Context is widened and one looks for synergies between neighboring domains, in order to see their Meaning. Each of the two relaunches may establish or refute. The two branches are joined by the Sync `+`: the two 2-bit masks are joined **bit by bit by Union** (a bit held in Dig deeper or in Widen is held in the joint verdict), and the Union also carries the **mask from before the relaunch**: a bit held before the relaunch stays held; a proof or a constructed refutation is never lost; then the joint verdict is **re-routed** by the same four-way routing. “The evaluation has evolved” is read on this joint verdict: it is a **change of verdict**.
- 01 or 10 (only after a Frustration): the relaunch has settled the matter, outcome Refute or Tenu;
- 11: the Surprise persists; after a Surprise, the mask that is kept means that 11 stays 11: the relaunch enlightens the human, it does not decide: outcome Incertain, the **escalation to P0** (HumanQuery): the human decides (“AI does not think in place of the human”). P0 is reached only as a last resort;
- 00: the Frustration persists: what is missing goes to **acquisition**.

**Frustration (00).** Neither side of the case holds. Frustration gives rise to the need for context: where is the information that is missing to understand the situation? One relaunches first; if the 00 persists, one acquires. There is no “definitive” Check of the double not held.

Each 00 increments the **frustration counter** and records the gap named by the side concerned (what it would have needed to know, consult or measure). A side that falls while naming its gap counts too, even when the other side settles the matter: an agreement won can carry a frustration. The counter is trace data (P0, replayability), not a route.

**Acquisition routes of Frustration.** Frustration is a lack of knowledge: its answer is an **acquisition**. The goal is an **Agent base** that carries **incremental knowledge**: fast route in Learning Mode, slow route in Run Mode, through LIA.

The acquisition chain is: **Search, Get, Filter, Crawl, Extract, Validate, HumanQuery, Memorize**. **Get** takes, from the `$Search` response, the items to be filtered; the **Filter** therefore comes before the **Crawl**; **Memorize** is the engraving. These Workers are local: their implementation is outside the spec, which knows them only as Workers, lines of `[Workers]`, with the scope of the Manifest (§5.11).

| Order | Route | When | Who carries it | Action |
|---|---|---|---|---|
| 1 | **Phoenix** | always, first | the Agent | search the Agent's Phoenix Base; what is found is injected and re-investigated |
| 2 | **Fast route** | in Learning Mode; in Run Mode too when the Agent is LIA itself | the Agent | Search, Get, Filter, Crawl, Extract; the leads are **candidates**; any integration of an external component goes through the audit and then human validation (**Learning Surveillance**) |
| 2 | **Slow route** | in Run Mode, for an Agent other than LIA | LIA, upon permission | the Agent asks LIA for permission, with a message such as “I need to access the Internet to run a search on `$ObjetCherche`”; LIA, which always has Internet access in Run, checks whether the search is forbidden by the `Recherches_Bloquees` list; if it is not, LIA carries Search, Get, Filter, Crawl, Extract, and the Crawl, exported to the Agent, consumes budget |
| 3 | **Validate** | after each route | Internal Validation bench | the acquired knowledge is judged by a `{Dunn}` (below) |
| 4 | **HumanQuery** | potential knowledge | the Agent | the human confirms the knowledge; once confirmed, it is **engraved** (**Memorize**): in **a single base**, the **Agent's Phoenix Base**, the memory that never forgets, the one that Phoenix First consults first; then re-investigation |

Rules of the route:
- a blocked search is **reported to the human**, then ignored;
- an unreliable source (`$Confiance`) is ignored, nothing more: **no Crawl** in that source;
- the Crawl of a search result is exported to the consumer and **consumes budget**;
- the acquired information goes to the **Internal Validation bench**, which confirms its relevance and its value;
- once validated by the bench, the information becomes **potential knowledge**, not validated by the human (NonHumanValidated);
- potential knowledge leads to **human confirmation**, which allows the **memorization** of the knowledge obtained: this is acquisition;
- acquired knowledge is **never forgotten**.

**Judgment of the acquired knowledge.** The Internal Validation bench is a `{Dunn}` played on the acquired knowledge, with its four verdicts, whose outcomes keep their imposed names; they are read as follows: **Validated** = `Tenu` (10), the knowledge is relevant: it becomes potential and goes to human confirmation; **Refuted** = `Refute` (01), the knowledge is not retained; **Frustrating** = `NonEtabli` (00), a new acquisition opens; **Surprising** = `Incertain` (11), after the relaunch, the human decides.

The Construct is fractal: the Frustration of a `{Dunn}` opens an acquisition, whose result is judged in turn by a `{Dunn}`.

**Bound.** The loop Frustration, acquisition, Frustration is bounded twice: **8 iterations at most**, like the Threads of thought, and the **thermal budget D1** (§5.2: spending in instructions has no ceiling, D1 remains a bound). The 8 iterations form **a single counter**, kept by the compiler outside the writer's variables, like the D1 budget, and shared by the whole acquisition chain, `{Dunn}` included, like the shared D1 budget (§5.6).

The first bound reached stops the loop: the `{Dunn}` returns **NonEtabli** (00), and what has been acquired is **recorded**; a relaunch may resume later.

When the acquiring Agent is LIA itself, the route is short in Learning Mode as in Run Mode: LIA does not go through itself.

A gap that the system already knows how to fill (Phoenix) is neither a question for the human nor a search. The HumanQuery of Frustration is asked in the state 00: it does not exit through `Incertain` (11).

**Doctrine.** Frustration belongs to the cross-cutting Doctrine (§2bis, paragraph **Frustration**).

**Termination.** Each re-investigation (relaunch, acquired knowledge) is a jump: it consumes the shared D1 budget (§5.6). The loop is finite by construction.

`{Dunn}` counts as an explicit Check (§5.5): it is a Fork of two Checks.

**Invariant.** The four outcomes of a `{Dunn}` are written in the instance (non-floating); the caller routes on their name.

Including a `{Dunn}` in a `{Dunn}` does not make them recursive: `{Savoir}( … )` calls another named instance, declared `[Dunn.Savoir]` (§10bis.0), by Call, with its own Linear form, that of every `{Dunn}`, displayed below. The shared counter of 8 iterations keeps the chain finite.

“The mode is learning”, “the search is allowed”, “the source is reliable” are **discrete conditions**: the Linear form writes them as a **simple Jump** (§5.7), a discrete Check on a value (`$Mode`, `$Permise`, `$Confiance`). These values are Globals written by the Workers that produce them, through an assigned pipe (`$Connu = [ $ObjetCherche >> P ]`), under the `export:` of the instance header.

The bound of 8 iterations is not a variable: the compiler keeps it and returns NonEtabli when it is reached. The statements to be judged go through the Construct's Fork of two Checks.

**Route B3+B4.** Mixed detail and reach diagnoses lead to the route B3+B4, compiled as a parallel Fork with thermal doubt: `{Doubt}(0b11) : [ Digg:0b01, Fly:0b10 ] |{ W3 : W4 } op`. The routing remains exclusive. The `op` operator is written by the writer according to the objective. Without an operator, the Sync is the default one of R7, `}` (Union, like `} +`).

**Catalog.** Row in the catalog §10bis.11.

Example (contextual notation, four outcomes):

```lia
Code(Ex_Dunn_Contextuel) {
    version: "0.3.0",
    lia: "1.0.2",
    intention: Analytique,
    contextes: [Pour, Contre]
}

[Workers]
    W0 : Routeur
    A : Attention

[Constructs]
[Dunn.Achat]
[Achat.NonEtabli]
    A
[Achat.Refute]
    A
[Achat.Incertain]
    A
[Achat.Tenu]
    A

[Pipeline]
    W0 >> {Achat}( "c established", "c refuted" )
```

Total Linear form (relaunch and acquisition; labels without quotation marks; the two Checks, For and Against, are placed in a Fork, followed by a four-way routing in the order 00, 01, 11, 10; the Linear form is written in the instance; the relaunch is a Fork of two Calls, Dig deeper and Widen, joined by `+` and then re-routed; the discrete conditions (bound, Phoenix base, mode, permission, reputation of the source, confirmation) are written as a discrete Check followed by a Goto; the Internal Validation bench is the called instance `Savoir`, whose outcomes NonEtabli (Frustrating), Refute, Incertain (Surprising) and Tenu (Validated) are routed by position in the call):

```lia
Code(Ex_Dunn_Lineaire) {
    version: "0.5.0",
    lia: "1.0.2",
    intention: Analytique,
    contextes: [Pour, Contre]
}

[Constraints]
    ConfianceMin : minimum reputation of a source : float : range[0,1] = 0.5
[Globales]
    ObjetCherche : object of the search, named by the gap : texte
    Confiance : reputation of the source : float : range[0,1]
    Mode : execution mode, Learning or Run (LIA counts as Learning) : enum : enum[Apprentissage,Run]
    Confirmation : answer of the human on the potential knowledge : enum : enum[Oui,Non]
    Connu : the Phoenix base of the Agent covers the gap : enum : enum[Oui,Non]
    Permise : answer of LIA to the access request : enum : enum[Oui,Non]

[Workers]
    W0 : Routeur
    P : Phoenix
    Search : Recherche_Web
    Get : Selection
    Crawl : Collecte
    Filter : Filtrage
    Extract : Extraction
    LiaAsk : Demande_LIA
    LiaSearch : LIA_Recherche_Web
    LiaGet : LIA_Selection
    LiaCrawl : LIA_Collecte
    LiaFilter : LIA_Filtrage
    LiaExtract : LIA_Extraction
    Signal : Signalement
    H : HumanQuery
    Memorize : Gravure_Base_Phoenix_Agent
    Mesure : Mesure_Critere
    A : Attention

[Constructs]
[Dunn.Savoir]
[Savoir.NonEtabli]
    ## Frustrating: new acquisition, under the same counter (routing in the caller)
[Savoir.Refute]
    ## the knowledge is not retained
    A
[Savoir.Incertain]
    ## Surprising: after the relaunches, the human decides (routing in the caller)
[Savoir.Tenu]
    ## Validated: potential knowledge, not validated by the human (routing in the caller)
[Dunn.Achat]
    export: [Connu, Mode, Confiance, Permise, Confirmation]
    ## both statements come from the call; Linear form: entry, then the Fork of the For and the Against
    @Interne_Instruire
[Achat.Interne_Instruire]
    |{ C(Pour) >> Check("$Pour") : C(Contre) >> Check("$Contre") } + >> |{ @Interne_Relance : @Refute : @Interne_Surprise : @Tenu }
[Achat.Interne_Relance]
    ## Frustration (00): Fork Dig deeper | Widen, same Context, same T, Sync +, then re-routing on the joint verdict
    |{ @Interne_Creuser : @Interne_Elargir } + >> |{ @Interne_Manque : @Refute : @Incertain : @Tenu }
[Achat.Interne_Surprise]
    ## Surprise (11): the same relaunch; Union keeps the mask from before, 11 stays 11: outcome Incertain
    |{ @Interne_Creuser : @Interne_Elargir } + >> @Incertain
[Achat.Interne_Creuser]
    ## zoom in: Context tightened, detail
    { |{ C(Pour) >> Check("$Pour") : C(Contre) >> Check("$Contre") } + } << D<0
[Achat.Interne_Elargir]
    ## zoom out: Context widened, synergies between neighboring domains
    { |{ C(Pour) >> Check("$Pour") : C(Contre) >> Check("$Contre") } + } << D>0
[Achat.Interne_Manque]
    ## bound: the compiler keeps the 8 iterations and the D1 budget; once reached, the instance returns NonEtabli, what was acquired is recorded
    @Interne_Phoenix
[Achat.Interne_Phoenix]
    ## Phoenix first: the Knowledge base of the Agent; what is found re-investigates
    $Connu = [ $ObjetCherche >> P ]
    >> Check( $Connu : @Interne_Critere_Phoenix : @Interne_Instruire ) >> @Interne_Mode
[Achat.Interne_Mode]
    ## short route in Learning Mode, and in Run Mode when the Agent is LIA
    $Mode = [ W0 ]
    >> Check( $Mode : @Interne_Critere_Apprentissage : @Interne_VoieRapide ) >> @Interne_Permission
[Achat.Interne_VoieRapide]
    ## fast route: the Agent searches by itself; Get takes from $Search the items to filter; unreliable source ignored, no Crawl
    $Confiance = [ $ObjetCherche >> Search >> Get >> Filter ]
    >> Check( $Confiance : @Interne_Critere_Confiance : @Interne_CollecteRapide ) >> @NonEtabli
[Achat.Interne_CollecteRapide]
    Crawl >> Extract >> @Interne_Banc
[Achat.Interne_Permission]
    ## slow route (Run Mode): the Agent asks LIA for Internet access for a search on $ObjetCherche
    $Permise = [ $ObjetCherche >> LiaAsk ]
    >> Check( $Permise : @Interne_Critere_Permise : @Interne_VoieLente ) >> @Interne_Bloquee
[Achat.Interne_Bloquee]
    ## blocked search (Recherches_Bloquees): reported to the human, then ignored
    Signal >> @NonEtabli
[Achat.Interne_VoieLente]
    ## LIA carries Search, Get, Filter, Crawl, Extract; unreliable source ignored, no Crawl
    $Confiance = [ $ObjetCherche >> LiaSearch >> LiaGet >> LiaFilter ]
    >> Check( $Confiance : @Interne_Critere_Confiance : @Interne_CollecteLente ) >> @NonEtabli
[Achat.Interne_CollecteLente]
    ## the Crawl is exported to the Agent and consumes budget
    LiaCrawl >> LiaExtract >> @Interne_Banc
[Achat.Interne_Critere_Phoenix]
    ## criterion: the base of the Agent covers the gap
    Mesure << [$Connu = Oui]
[Achat.Interne_Critere_Apprentissage]
    ## criterion: the mode is learning (the LIA Agent counts as Learning)
    Mesure << [$Mode = Apprentissage]
[Achat.Interne_Critere_Permise]
    ## criterion: the object searched for is not in the Recherches_Bloquees list
    Mesure << [$Permise = Oui]
[Achat.Interne_Critere_Confiance]
    ## criterion: the reputation of the source is sufficient
    Mesure << [$Confiance >= $ConfianceMin]
[Achat.Interne_Critere_Confirme]
    ## criterion: the human confirms the knowledge
    Mesure << [$Confirmation = Oui]
[Achat.Interne_Banc]
    ## Internal Validation bench: the acquired knowledge is judged by a {Dunn}; Tenu = relevant
    ## outcomes by position: 00 NonEtabli, 01 Refute, 11 Incertain, 10 Tenu
    {Savoir}( "the knowledge is relevant and has value", "the knowledge is contradicted" : @Interne_Manque, @NonEtabli, @Interne_Confirmer, @Interne_Confirmer )
[Achat.Interne_Confirmer]
    ## HumanQuery carried by the Agent: the human confirms the potential knowledge
    $Confirmation = [ H ]
    >> Check( $Confirmation : @Interne_Critere_Confirme : @Interne_Graver ) >> @NonEtabli
[Achat.Interne_Graver]
    ## Memorize, the engraving: a single base, the Phoenix Base of the Agent; acquired knowledge is never forgotten
    Memorize >> @Interne_Instruire
[Achat.NonEtabli]
    A
[Achat.Refute]
    A
[Achat.Incertain]
    A
[Achat.Tenu]
    A

[Pipeline]
    W0 >> {Achat}( "c established", "c refuted" )
```

In the Linear form, the routings that follow the Fork `+` remain positional, in the reflected binary order 00, 01, 11, 10, like the positional exits; the free order holds only for routing named by verdict. The paragraph `Interne_Relance` serves Frustration: the Union with the mask from before (00) adds nothing, and its re-routing sends a 00 that persists to acquisition. The paragraph `Interne_Surprise` serves Surprise: the same relaunch is played, then the outcome is `Incertain`, since the Union with the mask from before (11) always returns 11.

Reading of the Linear form. The Linear form mobilizes only Fork, `+`, `C()`, `Check`, labels, exclusive 4-way routing, `<< D<0`, `<< D>0`, Workers and another instance of `{Dunn}`, which writes no acquisition: its Linear form is the relaunch supplied by the compiler (inclusion, not recursion). No new primitive (P1); the count remains 25.

Example (text notation, four outcomes; Linear form in the current Context, above):

```lia
Code(Ex_Dunn_Texte) {
    version: "0.2.0",
    lia: "1.0.2",
    intention: Technique
}

[Workers]
    W0 : Routeur
    A : Attention

[Constructs]
[Dunn.Achat]
[Achat.NonEtabli]
    A
[Achat.Refute]
    A
[Achat.Incertain]
    A
[Achat.Tenu]
    A

[Pipeline]
    W0 >> {Achat}( "argument for", "argument against" )
```

Example (route B3+B4, thermal doubt; here `op` = `+`):

```lia
Code(Ex_Voie_B3B4) {
    version: "0.2.0",
    lia: "1.0.2",
    intention: Technique
}

[Metrics]
    Divg : divergence_argumentative
[Constraints]
    tau  : Solidity threshold : float : range[0,1] = 0.7
[Globales]
    Conf : Solidity of the branch : float : range[0,1]
[Doubt]
    B(1) : Conf(B(1)) < $tau >> Digg
    B(2) : Conf(B(2)) < $tau >> Fly

[Workers]
    W0 : Routeur
    W3 : Analyste
    W4 : Analyste
    A : Attention

[Pipeline]
    W0 >> {Doubt}(0b11) : [ Digg:0b01, Fly:0b10 ] |{ W3 : W4 } + >> A
```

### 10bis.14 Digg/Fly Constructs

**Reminder.** `Digg` is the resumption `X << D<0`, `Fly` the resumption `X << D>0` (Linear form of the readable forms, §4.2). Thermal step δ = 0.15 by default, over the range [0.05 – 0.95]. A resumption `<<` is not a flow `>>`.

**Sequential (non-commutative).** Two Constructs, written linearly:
- resume the reasoning after Digging deeper: `X << D<0 >> X << D>0`;
- resume the reasoning after Rising: `X << D>0 >> X << D<0`.

**Parallel.** `|{ X << D<0 : X << D>0 } +`: the context is enlarged at both edges and one looks at what emerges from `+`. Each branch makes only one resumption.

**Dig deeper/Rise identity.** The two sequential paths in a Fork:

```
|{ X << D<0 >> X << D>0 : X << D>0 >> X << D<0 } op
```

Linear notation **without grouping**: a Fork branch is a whole sequence up to the `:`. Surrounding a branch with `[ … ]` or with `( … )` makes it non-derivable: these groupings contain a composition expression, not a pipeline.

Reading by Sync operator:
- `-`: what does not depend on the order;
- `/`: the effect of the order; if nothing distinguishes the two branches, digging deeper then rising is equivalent to rising then digging deeper for this X; *example, taken to the extreme: the difference between a red apple and a green apple stays the same, whatever the position of the apples*;
- `+`: everything that the two orders bring;
- `*`: the best one wins; in case of a tie, the first branch written (§7.2).

When the branches are too long for the line, each Construct is written in a paragraph of the chapter and the Fork targets the labels: `|{ @Chapter.Paragraph1 : @Chapter.Paragraph2 } op`. Closed by a Sync, each label branch is a Call (§5.7). A Fork may mix Workers and labels in its branches; it is closed by a Sync like the others.

**Swapping the branches.** It is neutral for `+`, `-` and `/`. It remains positional for `*` (order of declaration, §7.2) and for the mask of `{Dunn}` (the swap turns 10 into 01, §10bis.13).

**Scope.** These Constructs are not the relaunch of `{Dunn}`: the relaunch of Frustration and of Surprise is a Fork Dig deeper | Widen, joined by `+` (§10bis.13).

Example (identity written linearly, `/`):

```lia
Code(Ex_Identite_Lineaire) {
    version: "0.1.0",
    lia: "1.0.2",
    intention: Analytique
}

[Workers]
    W0 : Observation
    X : Analyse
    A : Attention

[Pipeline]
    W0 >> |{ X << D<0 >> X << D>0 : X << D>0 >> X << D<0 } / >> A
```

Example (identity through labels):

```lia
Code(Ex_Identite_Labels) {
    version: "0.1.0",
    lia: "1.0.2",
    intention: Analytique
}

[Workers]
    W0 : Observation
    X : Analyse
    A : Attention

[Pipeline]
    W0 >> |{ @Creuser_Elever : @Elever_Creuser } / >> A
[Identite.Creuser_Elever]
    X << D<0 >> X << D>0
[Identite.Elever_Creuser]
    X << D>0 >> X << D<0
```

### 10bis.15 `{Within}`, Construct

**Role.** `{Within}` performs the multi-way routing that a Check alone (§3.2) does not. It tests whether the statement is inside, outside, or at the frontier, like the engine of `{Doubt}`: inside the Range, Stay; out of Range, doubt (§10bis.3). The frontier is Surprise (11): inside and outside hold together. The novelty is in the edges; the Frustrations are the points of the constructed shape.

**Form.** `{Name}( statement : … )`, or `{Name}( statement, inside criterion, opposable criterion : … )`, is a **Call** (§10bis.0): the judged statement is received in `$Enonce`, a reserved local of the instance. The instance is declared under `[Constructs]` by `[Within.Name]`. Its paragraphs are written `[Name.Sub]`:
- `[Name.Critere]` carries the inside criterion, when it is not passed at the call; the `Decidable` line, if the Manifest Writer writes it, is placed there once only and holds for the pair;
- `[Name.Critere_Dehors]`, written by the writer, carries the opposable criterion of the outside, without negation: it is a constructed refutation. It is required when the opposable criterion is not passed at the call: its absence is then a compile-time error (same rule as `{Guess}`, §10bis.10);
- the outcomes `[Name.Dehors]` (01), `[Name.Incertain]` (11) and `[Name.Dedans]` (10). An outcome that merely hands control back is written **empty**, reduced to its header.

**Default for 11 (S3).** Without an `Incertain` paragraph, the 11 follows the default: judgment on `[Name.Critere_Detail]`, held → outcome `Detail`, otherwise outcome `Portee`. If neither `Incertain` nor `Critere_Detail` is written: compile-time error; the writer writes `Critere_Detail`. `Portee` means “detail not established”, never a refutation. `Detail` and `Portee` serve only this 11, with a single meaning: Surprise. The Check with an exit judges the statement there even if it is a text: this is the exception written into the Choice of the Check (§3.2).

**Decidability.** It is the writer who declares that a criterion decides, in the manner of a `Decidable` instance in Lean 4: for every assigned value, the Dedans or the Dehors is constructed in the cited Context (LIST R2). A criterion without this line is read as non-decidable (semantic criterion). A `Decidable` line written anywhere other than on `[Name.Critere]` is a compile-time error.

**Linear form (P1, total, bit form, S8a).** The Linear form is written by the compiler **inside the instance**:

```
{Name}( "E" : … )
   has Linear form, inside the instance
$Enonce = "E" >> |{ Check("$Enonce tient @Critere") : Check("$Enonce tient @Critere_Dehors") } + >> |{ @Dehors : @Incertain : @Dedans }
```

The two Checks have no exit of their own: a held Check sets the bit of its position (left Dedans, right Dehors); not held, it leaves it at 0; no jump leaves before both bits are set. It is the **criterion** that decides: criterion written as a constraint (§3.2), two discrete Checks without an exit, `Check( $Enonce : @Critere )` and `Check( $Enonce : @Critere_Dehors )`; criterion as text, two semantic Checks, even on a numerical measurement, like `{Filtre}( $Mesure, "inside", "outside" : … )`.

The 2-bit mask is read in reflected binary (00, 01, 11, 10), like `{Dunn}` (§10bis.13), but without the relaunches. It is read as **two detections in parallel**, written in a single routing: the **exclusive routing** (only one of the two holds: 01 → `@Dehors`, 10 → `@Dedans`) and the **conjunction** (both hold together: 11 → `@Incertain`, the frontier, Surprise).

The routes of the routing are **Jumps within the instance**. The chosen outcome executes inside the instance; a Worker in it is a Call that returns; the end of the instance is the **implicit Return**, and execution resumes at the step written after the call, unless the slot of the outcome carries a label (Goto, §10bis.0).

**The 00.** When nothing holds (00), neither of the two detections answers: it is a **hypothesis not verified within the defined perimeter**: it is not verified in the cited Context. This 00 is normal: the compiler does not report it. At **Run**:
- criterion marked `Decidable`: **execution error**, which stops the Book: for a criterion that decides, neither inside nor outside can remain without a construction;
- criterion not marked: the 00 remains **not established**; it is not an error, and neither the inside nor the outside is drawn from it: the instance hands control back through the **implicit “not established” Return**, **without a named outcome**; the fact is recorded in the trace.

The 00 therefore has no outcome paragraph in the instance; the caller may give it an outcome named `"NonEtabli"` in the call (§5.5); the Linear form is total in all cases. It mobilizes only an assignment, the Fork, the Sync `+`, two Checks, a three-way routing and labels: no new primitive; the count remains 25.

**Routing in the caller.** The caller routes on the outcome through the slots of the call (§10bis.0, §5.5): by position, `{Tri}( $Mesure : @Revoir, , )`, or by name, `{Tri}( $Mesure : "Dehors" >> @Revoir )`. A single named outcome is allowed; an outcome that is not cited continues at the step that follows the call. After a 00, there is no outcome paragraph: the caller may name `"NonEtabli"`, which receives this 00; without it, the caller continues after the call.

**Reading.** `{Within}` reads like a `{Guess}` in a widened Context: inside (the wager holds), outside (it is refuted), nothing verified (an error if the criterion is decidable, “not established” otherwise). The image stops at 11: an execution error in `{Guess}` alone, Surprise in `{Within}`.

The 11 remains `@Incertain` with its relaunch, whether or not the criterion is marked `Decidable`; on a discrete criterion written as a constraint (§3.2), the 11 is impossible: if it occurs, the bounds overlap, and the compiler reports it.

**Use.** `{Within}` carries the routing of §5.5. It asks its question in the current Domain and does not change it (§5.9). Its criteria never read a Variable: a criterion is a **Constant**, frozen before the judgment, or an **explicit text** passed at the call (GF5, §10bis.0).

Outcome codes, in reflected binary: 00 not established (execution error if the criterion is `Decidable`, otherwise implicit Return without an outcome), 01 `Dehors`, 11 `Incertain`, 10 `Dedans`.

**Catalog.** Row in the catalog §10bis.11.

Example (folded form; the outcome `Dehors` is empty and the caller routes it to `@Revoir`; the two other outcomes continue to `A`):

```lia
Code(Ex_Within) {
    version: "0.3.0",
    lia: "1.0.2",
    intention: Analytique
}

[Globales]
    Mesure : Result of the analysis : texte

[Workers]
    W0 : Observation
    W1 : Analyse
    W2 : Etude
    A : Attention

[Constructs]
[Within.Tri]
[Tri.Critere]
    W2
[Tri.Critere_Dehors]
    W2
[Tri.Dehors]
[Tri.Incertain]
    W2
[Tri.Dedans]
    W2

[Pipeline]
    W0 >> W1 >> {Tri}( $Mesure : @Revoir, , ) >> A
[Raisonnement.Revoir]
    W2 >> A
```

The same Book, with the Linear form written in the instance (only the header `[Within.Tri]` changes, it receives `$Enonce` from the call; the 00 has no route: it hands control back without an outcome):

```lia
Code(Ex_Within_Lineaire) {
    version: "0.4.0",
    lia: "1.0.2",
    intention: Analytique
}

[Globales]
    Mesure : Result of the analysis : texte

[Workers]
    W0 : Observation
    W1 : Analyse
    W2 : Etude
    A : Attention

[Constructs]
[Within.Tri]
    |{ Check("$Enonce tient @Critere") : Check("$Enonce tient @Critere_Dehors") } + >> |{ @Dehors : @Incertain : @Dedans }
[Tri.Critere]
    W2
[Tri.Critere_Dehors]
    W2
[Tri.Dehors]
[Tri.Incertain]
    W2
[Tri.Dedans]
    W2

[Pipeline]
    W0 >> W1 >> {Tri}( $Mesure : @Revoir, , ) >> A
[Raisonnement.Revoir]
    W2 >> A
```

---

## 11. Constraint System

### 11.1 Principle

A constraint is a **discrete, decidable condition**, attached retroactively to an equation through the `<<` operator (R4). The constraint system is the mechanism by which a Manifest expresses invariants.

### 11.2 Variable Namespace: Example (Cyber Domain)

| Variable | Type | Description |
|----------|------|-------------|
| `D` | float [-10,+10] | Detection score |
| `T` | duration | Time elapsed in the current phase |
| `Auth` | enum | Authentication state |
| `Priv` | enum | Privilege level |

**Extensibility:** a finance domain would declare `Volatility`, `Exposure`, `Compliance` in its own `[Globales]`: these are quantities measured during the Run; the thresholds they are compared with are Constants of `[Constraints]`. The parser loads the variables from the Manifest. No modification of the core.

### 11.3 Attack / Defense Pairs: Absence of NOT

LIA-Code has no NOT operator. A deliberate design decision. The logic underlying the constraints is **intuitionistic**, not classical (R0). NOT is unnecessary because each scenario is described from the point of view of its actor. Negation is replaced by the change of perspective: a refutation is a construction, written from the point of view of the other actor.

**Two levels of comparison (R5).**
- **Discrete**: declared Constants and variables, comparison by value. This level is decidable: with the value present, the comparison decides; `!=` and `||` are allowed in it (§4.5). “Not established” does not amount to “refuted” here (R0): a discrete Check alone whose variable has no value raises a RunTime Error; in a `{Guess}` or a `{Within}`, an absent measurement remains not held, hence 00 (§3.2).
- **Semantic** (`Check("…")`): non-decidable by default; “not established” is never “refuted” there. A semantic criterion decides only if the Manifest Writer declares it `Decidable` (§10bis.15).

*Canonical examples of application equations illustrating this mechanism: see preprint.*

---

## Annex C, Derivation Table (Proof of Closure)
**Forms marked “separate semantic validation” (outside the context-free grammar, like §7.5):**

- Precondition “E declared, finite or meshed” of `~`/`^` (§7.5): semantic check, not expressible in EBNF.
- Matching relation → combination (`~ … } +` parses but may be unusable, §7.6): semantic WARNING, not a grammatical rejection.
- Non-composability “coordinate of E + output of S” (§7.5, §7.6): type mismatch, separate validation.
- **Axis always written:** in prose as in a Book, a relational scope is written with its axis (`~ C |{…}`, `^ R |{…}`, `~ ICR |{…}`); without an axis, it cannot be derived (§4.2).
- **Non-reserved bare key** (`meta_champ → identifiant ':' valeur`, §4.1): derivable; the **typing** of the reserved keys and the **rejection** of badly typed values fall under separate semantic validation (§7.5, cf. note §4.1).

**Result.** Every normative form of §9 and §10bis is derivable from `programme`; the only reservations are explicitly semantic validations, in accordance with doctrine §7.5. Closure re-certified on v1.0.2: 125 nonterminals (121 in §4, 4 in §10bis.2), 0 orphans, 0 unreachable from `programme`; executable grammar `lia_v102.lark` rev18 (header line `Ancillary[Name] = "address"`, Global with a value). All the `lia` blocks of this spec can be derived, except those it gives as non-derivable (§4.2 grouping between parentheses, template §10.2) and the fragments that are not Books.

---

## Annex D, Glossary of Codes

The codes link the spec, the compiler CookBook and the verifier. A bare code `R1`…`R12` always designates a reduction rule of §5.2; a rewriting from LIST v1.0.2 is cited as “LIST R2”, except R0.

| Code | Meaning | Where |
|---|---|---|
| P0 to P6 | Founding principles; P0: AI does not think in place of the human; P1: economy (no new primitive); P3: fractality | §2 |
| R0 | Intuitionistic framework: a statement is held only if it is constructed; no excluded middle, no double negation elimination, no proof by contradiction, no NOT | §1, §11.3 |
| R1 to R12 | Reduction rules of execution (Flow, Digg, Fly, Reframe, Rotate, Fork, Sync, Check, Compute, Go, Verb[op], relation operators); sub-rules R5b, R5f, R8b | §5.2 |
| LIST R2, R3 | Rewritings from LIST v1.0.2: R2 decidability (`Decidable`), R3 output out of Range and branch without output | §10bis.3, §10bis.15 |
| S1 | A Construct was called bare (bare call withdrawn, statements and outcomes at the call); the compiler deduces its outcomes from the reserved names of the instance | §10bis |
| S2 | Statements and wager were assigned in the instance header (withdrawn: they are written at the call) | §10bis.10, §10bis.13, §10bis.15 |
| S3 | Default for the 11 of `{Within}` (Surprise): judgment on `Critere_Detail`, `Detail` or `Portee` | §5.5, §10bis.15 |
| S5 | Simple Worker in line under `[Workers]`; Worker with a body through its paragraph alone | §4.1 |
| S6 | A Constant read on the right of a comparison is a threshold; the word “Threshold” is optional | §4.5 |
| S8a, S8b | Linear form of `{Within}` in bits; Fork of two Checks with `@SiTenu` closed by a Sync, allowed with a warning | §5.5 |
| S9a, S9b | Coordinate `_` of the axis of the operator that reads it; `@C(_)`: error | §4.2 |
| GF1 to GF6 | Data guardrails: GF1 threshold = Constant; GF2 trace of the judged values and of the assignments; GF3 a Fork branch does not write a Global directly, what it exports is a proposal handled at the Sync; GF4 computation by a deterministic Worker; GF5 criteria of the Constructs: Constant or explicit text, never a Variable; GF6 `$Pari` | §5.11 |
| D1 | Termination theorem: bounded thermal budget | §10bis.4 |
| Authors of the language | Those who supply the language and its Constructs (Yoda and Claude); they impose the reserved names, including the outcomes of the Constructs | §10bis.13 |
| Manifest Writer | The one who writes a Manifest (a Book), human or AI; named in full at the first mention in a section, then “the writer” | throughout |
| Author of the Manifest | The Writer who wrote this Manifest; the term is used only in §2bis (Replayability) | §2bis |

## 15. Event-Driven Manifests (EDM): *(Reference)*

> The reactive manifest (`on_match`, `on_complete`, `on_schedule`) belongs to event-driven orchestration above the language. Specified in **MDA-Spec-v1.1**. Outside the formal scope.

## 15bis. Compiler Document: *(Reference, Outside the Spec)*

> Mechanisms of the **compiler document**. The spec keeps only their observable properties (§5.5 to §5.11):
> - resolution of label paths;
> - Jumps and consumption of D1;
> - stacks and local frames; transactions;
> - implicit labels at the opening of each `{ }` grouping;
> - authorization of rewriting by the AI and generation of the child manifests;
> - order of application of the asynchronous exports;
> - tracing by PUID;
> - detail / reach criterion, established by the composer.
