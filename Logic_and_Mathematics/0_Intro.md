# Logic and Mathematics

Source: Mainly LICS by Ryan and Huth

## The parts:
1. Propositional Logic 
    - what it is
    - proofs and natural deduction
    - semantic of prop logic
    - SAT solvers

SMT solvers, extend SAT to other domains, enabling us to work with 

2. Predicate Logic / First Order Logic 

Then we will work with  - Model Checking (CTL and LTL)
                        - Program Verification (Hoare Logic)


## Overview

### What is logic?
- Aim: develop a language to model real situations encountered in computer science
- Modeled so we can reason formally
- Focus: logical structure of sentences
- Hence we build on propositions

### What is propositional logic?
- First step of logic
- Built from propositions
- Combined using logical connectives, connectives form expressions
- Final outcome: logical arguments


## How does it relate to Theorem Provers, and Verification
- Rules of decution, and proofs -- allow us to prove thigns by hand 
- Proof Assitants helps both formalise mathemtics, and also porgrams
- Each Proof Assistant has some sort of underlying fromal system - tAype theory, set theory or lgocai stsem - higher order logic
- to prove programs - we need language sematics, wahjt things really mean 
    - so mathematical foudnations of PL laid down
    - now you can state properties about it's programs as theormes

- The SAT problem is deciding whether a formula in propositional classical logic can be satisfied. 
- Given a propositional formula P(x1, x2, …, xn), the general problem of finding if there exists or not an evaluation (i.e., a truth assignment to the variables involved) such that the formula evaluates to true is called the Boolean Satisfiability problem.

- ITP tho are manual reall, SMT solvers are not.

- also other ways like Model Checking, or Automated Theory Provers(ATPs) exist
- large body of formalisms to reaons baout porgam -  hoare logic, seperation lgoic





