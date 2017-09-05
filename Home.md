# Applying C++20 Concepts to the Standard Library

## Background

The Library Extensions Working Group (LEWG) in Toronto asked for a white paper on:

* How can the C++ Concepts core language feature best be applied to the standard library?
* What policies should the LEWG and LWG adopt to guide and facilitate such adoption?
* What questions about such adoption need further study?

Walter Brown, Nico Josuttis, and Beman Dawes volunteered to lead this effort. Eric Niebler and Casey Carter were recruited to provided their _Ranges TS_ based expertise.

## Big Picture Questions

### How can the C++ Concepts core language feature best be applied to the standard library?
* The basis has to be the _Ranges TS_. It encapsulates the committee's knowledge and experience with fundamental library concepts and how these library concepts can be applied to improve the existing standard library.
* The _Ranges TS_ has two separable components; the concepts library (TS Clauses 6 & 7), and revisions of existing library components (TS Clauses 8-12, also known as stl2). **The characteristics of these two components are quite different, so they need to be adopted separately. The fundamental concepts can and should go into the WP as soon as a proposal can be prepared and processed by LEWG/LWG. The stl2 portion of the TS needs more time to develop real-world usage experience and PXXXX mitigation policy before it can be proposed for the standard library.**

> Characteristics of the Concepts library [TS concepts.lib]:
> * The Concepts library is a new standard library component; adding it will break no existing code (modulo code already broken by the new keywords).
> * The Concepts library is based for the most part on existing library requirements, many of which have been used by the standard library since its C++98 inception.
> * Failure to standardize these fundamental concepts quickly is likely to result in proliferation of similar but subtly different user-supplied concepts, often with the same names. Confusion seems inevitable.   
   
> Characteristics of the STL2 changes to existing standard library components:
> * These changes may break existing user code; the extent and specifics of the breakage is not yet known.
> * These changes require major revisions to existing standard library related books, tutorials, training material, and web sites.
> * These changes can't even be evaluated by many C++ users, including LEWG/LWG members, until they have developed more expertise by actually using concepts, but (as of summer 2017) no existing compilers support the exact concepts feature set voted into the WP, and several major compilers don't support concepts at all.
> * These changes are likely to be poster children for the mitigation techniques being developed in LINK-NEEDED, which will need more time to mature enough for standard library use.

### Should TS Clause 6, _Library introduction_ be part of the fundamental concepts proposal or the stl2 proposal?
**The fundamental concepts proposal.** Without the _Library introduction_ changes there is no authorization or structure for standard library conceptification.
 
### Should TS Clause 8, _General utilities library_, be part of the fundamental concepts proposal or the stl2 proposal?
**To Be Decided**

## Library Policy

### Stages of Conceptification

#### New Library Components

1. Concepts usage not acceptable. We are in this stage until the LEWG/LWG has established policies for Concept usage. The point of this paper is to help us through this stage as fast as possible.
2. Concepts transition stage. Each proposal for a new library component will be evaluated by the LEWG on its merits. As the LEWG, proposal authors, and users gain experience with Concepts, it is likely that the LEWG will require conceptification more often.
3. Like every other language feature, conceptification will be required wherever the LEWG deems it applicable.

#### Existing Library Components

> [Here be dragons](en.wikipedia.org/wiki/Here_be_dragons).
