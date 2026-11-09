# Context-Free Languages

## 1. Introduction: A More Powerful Model

Regular languages are not expressive enough (e.g. `0ⁿ1ⁿ` is out of reach), so we move to a bigger class of languages: **context-free languages (CFLs)**. The pattern is the same as before: one tool *generates* the language, another *recognizes* it.

| Language class | Generator | Recognizer |
|---|---|---|
| Regular languages | Regular expressions | Finite automata |
| Context-free languages | Context-free grammars (CFGs) | Non-deterministic pushdown automata (PDAs) |

Regular ⊂ context-free. The containment (every regular language is a CFL, but not the reverse)

Path so far: regular languages → context-free languages → (next) Turing machines.

## 2. Context-Free Grammars

A CFG is a 4-tuple **G = (V, Σ, R, S)**:
- **V**: a finite set of *variables* (non-terminals).
- **Σ**: a finite set of *terminals* (the alphabet), disjoint from V.
- **R**: a finite set of *rules*, each of the form `A → w`, where A ∈ V and w is a string of variables and terminals.
- **S ∈ V**: the *start variable*.

A **derivation** starts from S and repeatedly replaces a variable using a rule, until only terminals remain. L(G) is the set of all terminal strings derivable from S.

**Example:** `S → 0S1 | ε` generates `0ⁿ1ⁿ`.

Notes:
- Grammars **generate** context-free languages.
- A grammar can be **ambiguous**: some string has more than one parse tree (more than one way to derive it).
- Another category exists, **context-sensitive grammars**, where rules can depend on the surrounding context. They are more powerful than CFGs.

## 3. Pushdown Automata

A PDA is a **non-deterministic finite automaton with a stack** as extra memory.

We also have determinitic PDAs. But unlike DFA, and NFA, DPDA and NPDA are not equivalent. NPDA are more powerful.

On each transition, the machine can:
1. Read an input symbol (or read nothing).
2. Optionally **pop** the top of the stack.
3. Move to the next state.
4. Optionally **push** a symbol onto the stack.

**Example, `0ⁿ1ⁿ`:** push a marker `$` first. For each 0 read, push a 0. On the first 1, switch states and for each 1 pop a 0. Accept if the input ends exactly when the 0s are used up (the `$` is on top). The stack is doing the counting that a finite automaton cannot.

**Question to ponder:** why a stack? Why not random-access memory, or a queue? Part of the answer: a stack is exactly the memory that gives CFLs. The nested, last-in-first-out structure matches how grammars nest (`0S1` wraps one match inside another).

## 4. CFGs and PDAs Are Equivalent

**Theorem:** a language is context-free if and only if some PDA recognizes it.

- **CFG → PDA:** done in lecture. It is the intuitive direction: the PDA uses its stack to simulate a derivation of the grammar.
- **PDA → CFG:** the other direction is more mathematical and complex. To be covered later.

## 5. Pumping Lemma for Context-Free Languages

**Statement:** if A is a CFL, there is a pumping length p such that every string s ∈ A with |s| ≥ p can be split as **s = uvxyz** with:
1. uvⁱxyⁱz ∈ A for every i ≥ 0
2. |vy| > 0
3. |vxy| ≤ p

**Proof idea (cut and paste on the parse tree):** a long enough string forces a tall parse tree, so some variable repeats along a root-to-leaf path. The two subtrees under that variable can be swapped: pasting the bigger one in place of the smaller one pumps up the string (v and y repeat), and pasting the smaller in place of the bigger pumps down.

**Use:** like the regular pumping lemma, it can only prove a language is **not** context-free. It cannot prove that a language is context-free.

## 6. Next up
- closure properties for CFLs
- chomsky normal form
- more detail on ambiguity, and grammars if req

## Interesting Questions

- What if the stack were replaced by a **queue**? What class of languages would that recognize?
