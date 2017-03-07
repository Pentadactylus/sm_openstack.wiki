## Introduction
What is a component? In order to understand what a component is, DISCO's processing has to be explained - more concisely, the creation part.

# Overview
DISCO's output is in every case a string, it doesn't matter whether this string is programming code, a book's chapters, or a Heat template. This string is usually composed of several different parts that are concatenated to a very long string. DISCO then takes this string and submits it to the deploy method of a class Deployer or one of its subclasses.

# Components
The question now is: where does DISCO get these substrings from, that are inserted into the long string? This is the part where the components come into play. A component is an entity of one or more files, which are read by DISCO and possibly inserted into the final string. Each component can provide one or multiple of these substrings.
[include components.png here]
