# Applying Concepts to the C++20 Standard Library

## Background

The Library Extensions Working Group (LEWG) in Toronto asked for a white paper on:

* How can the C++ Concepts core language feature best be applied to the standard library?
* What policies should the LEWG and LWG adopt to guide and facilitate such adoption?
* What questions about such adoption need further study?

Walter Brown, Nico Josuttis, and Beman Dawes volunteered to lead this effort. Eric Niebler and Casey Carter were recruited to provided their _Ranges TS_ based expertise.

## Big Picture Questions

### How can the C++ Concepts core language feature best be applied to the standard library?
* The basis has to be the _Ranges TS_. It encapsulates the committee's knowledge and experience of fundamental Concepts and how they can improve the existing standard library.
* The _Ranges TS_ has two separable components; fundamental concepts and so-called STL2 revisions of existing library components. **The characteristics of these two components are quite different, so they need to be adopted separately.**

> Characteristics of fundamental concepts [TS REF]
> * These are new language constructs; adding them to the standard library will break no existing code (modulo code already broken by the new keywords).
> * They are based for the most part on existing Requirements, many of which have been used by the standard library since its inception.
> * Failure to standardize them quickly is likely to result in proliferation of similar but subtly different user-supplied concepts, often with the same names. Confusion seems inevitable.   
   


## Library Policy

### Stages of Conceptification

#### New Library Components

1. Concepts usage not acceptable. We are in this stage until the LEWG/LWG has established policies for Concept usage. The point of this paper is to help us through this stage as fast as possible.
2. Concepts transition stage. Each proposal for a new library component will be evaluated by the LEWG on its merits. As the LEWG, proposal authors, and users gain experience with Concepts, it is likely that the LEWG will require conceptification more often.
3. Like every other language feature, conceptification will be required wherever the LEWG deems it applicable.

#### Existing Library Components

> [Here be dragons](en.wikipedia.org/wiki/Here_be_dragons).
