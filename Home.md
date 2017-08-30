# Applying Concepts to the C++20 Standard Library

## Abstract
This paper suggests a plan for integrating use of the newly approved C++ core language Concepts feature [**ref needed**] into the C++ standard library. The plan has several major components:

* Proposed C++20 working paper changes based on the Ranges TS library front matter and fundamental concepts sections. These changes break no existing code. They are mature enough to go into the WP very soon since they are derived from existing standard library prose requirements and follow the recommendations of the Palo Alto group [**ref needed**].

* A suggested strategy to move the remainder of the Ranges TS, often referred to as "STL2", into the standard library in a staged way designed to ease the transition of the standard library itself, the existing C++ codebase, and of C++ programmers.

* Identification of transition questions that remain to be answered. 

## Background
At the July 2018 meeting, the C++ Standards Committee's Library Evolution Working Group (LEWG) 
