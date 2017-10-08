# Applying C++20 Concepts to the Standard Library

## Background

The Library Extensions Working Group (LEWG) in Toronto asked for a white paper:

* How can the C++ Concepts core language feature best be applied to the standard library?
* What policies should the LEWG and LWG adopt to guide and facilitate such adoption?
* What questions about such adoption need further study?
* What other actions are needed to facilitate smooth adoption both by the committee and the broad C++ community?

Walter Brown, Nico Josuttis, Bob Steagall, and Beman Dawes volunteered to lead this effort. They recruited Eric Niebler and Casey Carter to contribute [_Ranges TS_](wg21.link/ranges) expertise.

## Big Picture Questions

### How can the C++ Concepts core language feature best be applied to the standard library?
* The basis for introducing concepts to the standard library has to be the [_Ranges TS_](wg21.link/ranges). It encapsulates the committee's knowledge and experience with fundamental library concepts and how these library concepts can be applied to improve the existing standard library.
* The _Ranges TS_ has two separable components; the fundamental concepts library (TS Clauses 6 & 7), and revisions of existing library components (TS Clauses 8-12, also known as STL2). **The characteristics of these two components are quite different, so they need to be adopted separately.**

The fundamental concepts are mature and well-known, being based on standard library requirements that have been developed and refined from C++98 onward. Because concepts are an entirely new core language feature, these fundamental concepts can be defined in the standard library without breaking any existing C++ code that follows recommended namespace conventions.  Failure to standardize these fundamental concepts quickly is likely to result in proliferation of similar but subtly different user-supplied concepts, often with the same names. Confusion seems inevitable.

**Recommendation:** _Ranges TS_ clauses 6 (Library introduction) and 7 (Concepts library) should go into the C++20 WP as soon as a proposal can be prepared and processed by LEWG/LWG. Casey Carter and Eric Niebler are suggested to lead this effort, and further suggested they be given leeway to include other fundamental material from the _Ranges TS_. 

The STL2 portion of the Ranges TS introduces numerous improvements over the traditional STL, but it has the potential to break existing code. It has not yet been deployed in large codebases, so the extent of code breakage is not yet known. STL2 needs to develop more real-world usage experience. Meanwhile, the LEWG/LWG needs to develop more concepts expertise and needs to develop a library breakage mitigation policy as suggested in [P0684](wg21.link/p0684) before STL2 can be proposed for the standard library.

**Recommendation** LEWG/LWG should develop a library breakage mitigation policy as suggested in [P0684](wg21.link/p0684) before STL2 can be proposed for the standard library. Titus Winters and Howard Hinnant are suggested to lead this effort.

**Recommendation** LEWG/LWG members need to develop their expertise and experience with the Ranges TS.

**Recommendation** Develop trial implementation of mitigated standard library STL2.

**Recommendation** Recruit user codebases large and small to test the trial implementation against.
 
### Should TS Clause 6, _Library introduction_ be part of the fundamental concepts proposal or the stl2 proposal?
**The fundamental concepts proposal.** Without the _Library introduction_ changes there is no authorization or structure for standard library conceptification.
 
### Should TS Clause 8, _General utilities library_, be part of the fundamental concepts proposal or the stl2 proposal?
**To Be Decided**

## Library Policy

### Stages of Conceptification

#### New Library Components

1. Concepts usage not acceptable. We are in this stage until the LEWG/LWG has established policies for Concept usage. The point of this paper is to help us through this stage as fast as possible.
2. Concepts transition stage. Each proposal for a new library component will be evaluated by the LEWG on its merits. As the LEWG, proposal authors, and users gain experience with Concepts, it is likely that the LEWG will require conceptification more and more often, and then eventually wherever the LEWG deems it applicable..
3. Like every other language feature, conceptification will be required wherever the LEWG deems it applicable.

#### Existing Library Components

> [Here be dragons](en.wikipedia.org/wiki/Here_be_dragons).
