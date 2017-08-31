# Applying Concepts to the C++20 Standard Library

## Abstract
This paper suggests a plan for integrating use of the newly approved C++ core language Concepts feature [**ref needed**] into the C++ standard library. The plan has several major components:

* Proposed C++20 working paper changes based on the Ranges TS library front matter and fundamental concepts sections. These changes break no existing code. They are mature enough to go into the WP very soon since they are derived from existing standard library prose requirements and follow the recommendations of the Palo Alto group [**ref needed**].

* A suggested strategy to move the remainder of the Ranges TS, often referred to as "STL2", into the standard library in a staged way designed to ease the transition of the standard library itself, the existing C++ codebase, and of C++ programmers.

* Identification of transition questions that remain to be answered. 

## Background
At the July 2018 meeting, the C++ Standards Committee's Library Evolution Working Group (LEWG) ...

## Library Policy

### Stages of Conceptification

#### New Library Components

1. Concepts usage not acceptable. We are in this stage until the LEWG/LWG has established policies for Concept usage. The point of this paper is to help us through this stage as fast as possible.
2. Concepts transition stage. Each proposal for a new library component will be evaluated by the LEWG on its merits. As the LEWG, proposal authors, and users gain experience with Concepts, it is likely that the LEWG will require conceptification more often.
3. Like every other language feature, conceptification will be required wherever the LEWG deems it applicable.

#### Existing Library Components

> [Here be dragons](en.wikipedia.org/wiki/Here_be_dragons).
