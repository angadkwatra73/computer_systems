# Associativity & Commutativity of Logical Connectives

Mixing up digital logic and formal logic, so: define first, then check each side.

## Definitions

Let ∘ be a binary operation (∧, →, ⊕, ...).

- **Commutative:** A ∘ B = B ∘ A
- **Associative:** (A ∘ B) ∘ C = A ∘ (B ∘ C)

## Digital Design
We hvae 7 logic gates we use, as ICs

- AND and OR are both commutative and associative. XOR and XNOR are too, surprisingly. 
- NAND and NOR are the ones we use more, and they are commutative ofc, but not associative per se (De Morgan)
- NOT is unary, so the question is weird for it.

**So:** all gates are commutative; all are associative except NAND, NOR.

#### Operator Precedence
Highest to lowest.

| Operator | Associativity |
|----------|:-------------:|
| NOT | right to left |
| AND | left to right |
| XOR, XNOR | left to right |
| OR | left to right |

NAND, NOR have no standard precedence and aren't associative, so always bracket them.


## Discrete Math
We have 5 ops - negation, conjunction, disjunction, implies, biimplication
XOR etc. exist, but we mostly use conjunction and disjunction. We don't reason about the rest the way we do in digital logic

- XNOR is really the biconditional (↔).
- ∧, ∨ and ↔ are both commutative and associative. → is unique to math, is neither, and is not a standard IC gate.

**So:** except →, everything is commutative and associative. (AND,OR, and XNOR esentially)

#### Operator Precedence
Hightest to lowest.

| Operator | Associativity |
|----------|:-------------:|
| ¬ | right to left |
| ∧ | left to right |
| ∨ | left to right |
| → | right to left |
| ↔ | left to right |

For the associative operators, direction doesn't change the result; it only matters for →, where A → B → C means A → (B → C).
