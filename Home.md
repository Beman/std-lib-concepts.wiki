|     |     |
| --- | --- |
| Document Number: | D0802R0 |
| Date: | 2017-10-11 |
| Reply-to: | Beman Dawes \<bdawes at acm dot org\> |
| Audience: | Library, Library Evolution |

# Applying Concepts to the Standard Library [R0]

## Abstract

Questions are asked and actions recommended as to how best to apply [C++ Concepts](wg21.link/p0734r0) to the standard library. The most critical recommendations are that concepts for the standard library be based on the [_Ranges TS_](wg21.link/ranges) and be adopted in two steps; fundamental concepts as soon as possible and other Ranges TS library changes (aka STL2) at a more considered pace. Recommendation details, background and rationale are given.

Caution: This is the initial version of this paper; it has not yet been reviewed by LEWG/LWG and its recommendations will likely change. Updated revisions will be available at [wg21.link/p0734](wg21.link/p0734).

## Background

The Library Extensions Working Group (LEWG) in Toronto asked for a white paper:

* How can [C++ Concepts](wg21.link/p0734r0) best be applied to the standard library?
* What policies should the LEWG and LWG set to guide and facilitate such adoption?
* What questions about such adoption need further study?
* What other actions are needed to facilitate smooth adoption both by the committee and the broad C++ community?

Walter Brown, Nico Josuttis, Bob Steagall, and Beman Dawes volunteered to lead this effort. Eric Niebler and Casey Carter were recruited for their [_Ranges TS_](wg21.link/ranges) expertise. 

## Big Picture Questions

### How can the C++ Concepts core language feature best be applied to the standard library?

* The basis for introducing concepts to the standard library has to be the [_Ranges TS_](wg21.link/ranges). It encapsulates the committee's knowledge and experience with fundamental library concepts and how these library concepts can be applied to improve the existing standard library. The _Ranges TS_ has been implemented and exposed to the C++ community for several years; any other approach would be pure invention and speculation.

* The _Ranges TS_ has two separable components; the fundamental concepts library (TS Clauses 6 & 7), and revisions of existing library components (TS Clauses 8-12, also known as STL2). **The characteristics of these two components are quite different, so they need to be adopted separately.**

The fundamental concepts are mature and well-known, being based on standard library requirements that have been developed and refined from C++98 onward. Because concepts are an entirely new core language feature, these fundamental concepts can be defined in the standard library without breaking any existing C++ code (modulo the usual namespace caveats).  Furthermore, failure to standardize these fundamental concepts quickly is likely to result in proliferation of similar but subtly different user-supplied concepts, often with the same names. Confusion seems inevitable.

**Recommendation:** _Ranges TS_ clauses 6 (Library introduction) and 7 (Concepts library) should go into the C++20 WP as soon as a proposal can be prepared and processed by LEWG/LWG. Casey Carter and Eric Niebler are recommended to lead this effort, and it is further recommended they be given sufficient authority to include other fundamental material from the _Ranges TS_. 

The STL2 portion of the Ranges TS introduces numerous improvements over the traditional standard template library (STL). STL has the potential to break existing code because it does not exactly duplicate the current requirements of the standard library. Trying to exactly duplicate the current library requirements is not desirable; they are too flawed and trying to duplicate them exactly contributed to the failure of the C++11 concept effort. Furthermore, STL2 has not yet been deployed in large codebases, so the extent of code breakage is not yet known. STL2 needs to develop more real-world usage experience. Meanwhile, the LEWG/LWG needs to develop more concepts expertise and needs to develop a library breakage mitigation policy as proposed in [P0684](wg21.link/p0684) before STL2 can be integrated into the standard library.

**Recommendation:** LEWG/LWG develop a library breakage mitigation approach for STL2 as suggested in [P0684](wg21.link/p0684) before STL2 can be adopted into the standard library. Titus Winters and Howard Hinnant are recommended to lead this effort.

**Recommendation:** LEWG/LWG publicize the need for users to test their codebases large and small against the [_Ranges TS_](wg21.link/ranges), and report their results and impressions to the committee. Action plan and Leads needed.

**Recommendation:** LEWG/LWG members themselves need to develop their expertise and experience with the _Ranges TS_. Action plan and Leads needed.
 
### Should TS Clause 8, _General utilities library_, be part of the fundamental concepts proposal or the stl2 proposal?
**To Be Decided**

## Library Policy

### Stages of Conceptification

#### New Library Components

1. Concepts usage not acceptable. We are in this stage until the LEWG/LWG has established policies for Concept usage. The point of this paper is to help us through this stage as fast as possible.

2. Concepts transition. Each proposal for a new library component will be evaluated by the LEWG on its merits. As the LEWG members, proposal authors, and users gain experience with concepts, it is likely that the LEWG will accept concepts based library proposal more and more often, and eventually start rejecting proposal that are not concept based.

3. Concepts transition complete. At some point new library proposals not based on concepts will always sent back to their authors for revision to use concepts. The transition is complete for new library components.

#### Existing Library Components

[Here be dragons](en.wikipedia.org/wiki/Here_be_dragons).
