# Data Layer Improvements (1/DLI)

(button) status: draft

- Name: https://github.com/cyverse/troposphere/wiki/1-DLI
- URI: `troposphere/spec:1/DLI`
- Status: draft
- Editor: Andrew Lenards @lenards / lenards@cyverse.org
- Contributors: Julian Pistorius @julianp; ... _(please add as one edits)_

Data Layer Improvements (DLI) defines a process for replacing the existing [Flux](https://facebook.github.io/flux/docs/in-depth-overview.html) implementation handling data within the [Troposphere](https://cyverse.github.io/atmosphere-guides/project_contribution_guide.html#troposphere-ui) user interface to [Atmosphere(1)](https://cyverse.github.io/atmosphere-guides/project_contribution_guide.html#what-is-atmosphere) and improving the overall handling of response data from the Atmosphere (1) API. 


# Change Process

This specification models the Consensus-Oriented Specification System (COSS) (see "[Consensus-Oriented Specification System](https://rfc.unprotocols.org/spec:2/COSS/)"). Changes shall be in accordance with the statements outlined in COSS.


# Language

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in RFC 2119 (see "[Key words for use in RFCs to Indicate Requirement Levels](https://tools.ietf.org/html/rfc2119)").


# Goals

DLI aims to remove the existing Flux implementation and replace it with a robust implementation.

This Specification looks to address the following challenges:

- Fetching Conveyance
- Optimistic Updates
- Error Handling
- Caching
- Filtering & Pagination

These challenges contribute to and describe aspects of issues with the existing implementation. They will be explored in more detail within the "Common Problems" section.

This Specification states these specific goals as a minimum criteria for a robust, new implementation:

1.  Ensure there is a distinction between a data fetch returning "no data" and a data fetch resulting in "error" (sometimes called the "Null Data Render" pattern).
2. Provide a solution to Instance state _"flop back"_ (where an operation is requested & subsequent polling responses put the Instance **back** into a _final_ state).
3. Give developers more control during debugging
4. Reduce the number of lines of code & complexity (e.g. "boilerplate")

The current implementation has _caching_, _filtering_, and _pagination_ functionality. A new implementation must also have this functionality. A new implementation without these is not robust, and also is not a valid implementation.


# Quality Aspirations

The goal of DLI is to increase the "testability" of the data layer and the components that depend on values held & returned by the data layer.  We define "high quality" primarily thus:

- the code is easy to read and understand (even if you are not familiar with the libraries, frameworks, & patterns).
- the code is easy to reuse, either in partial or constituent definitions.
- the code is easy to write correctly, and errors are rapidly found/fixed.


# Common Problems

With this Specification we minimally aim to address a problems associated with the existing data layer; while enabling agility, rapid feature development, and a better development experience. Some common problems are:

- Fetching problems (Null Data Render, etc.)
- Issues Managing Optimistic state ("Flop Back")
- Handling Error States
- Managing, Evicting Cache
- Dealing with large resultsets 
- Avoid re-fetching data

## Fetching problems (Null Data Render, etc.)
 ... Error? No Data? Who knows?
- Fetching Conveyance

## Issues Managing Optimistic state ("Flop Back")
- Optimistic Updates

## Handling Error States
- Error Handling

## Managing/Evicting Cache
- Caching

## Dealing with large resultsets 
- Filtering & Pagination

## Avoid re-fetching data
- Caching

# Provision Replacement

The new data layer should resolve current issues and position the PROJECT (Troposphere) in a position to deliver value to the supported community.

# Determination

... steps for review

# The "Nirav" Rule

# 