This page describes the design of extended category filtering, which is **not yet implemented**.

# Requirements:
1. Need to allow AND category searches
1. Need to allow OR category searches
1. Need to allow NOT category searches

# Nice to haves:
1. Backward compatibility
1. Complex search ability
1. Ease of Use

# Proposed Search Format
Use LDAP query structure, and also allow the use of the words AND, OR and NOT in place of &, | and !. Also allow lowercase and, or, and not.
Showing both acceptable structures below.

## AND Search Example
Returns all entries that have both cat1 AND cat2 categories:
`search=(&(cat=cat1)(cat=cat2))`
or
`search=(AND(cat=cat1)(cat=cat2))`
or
`search=(and(cat=cat1)(cat=cat2))`

## OR Search Example
Returns all entries that have cat1 OR cat2 categories:
`search=(|(cat=cat1)(cat=cat2))`
or
`search=(OR(cat=cat1)(cat=cat2))`
or
`search=(or(cat=cat1)(cat=cat2))`
## NOT Search Example
Returns all entries that do NOT have cat1 category:
`search=(!(cat=cat1))`
or
`search=(NOT(cat=cat1))`
or
`search=(not(cat=cat1))`

## Complex Search Example
Returns all entries that have:
Category (cat 1 OR cat 2) AND have category (cat3 OR cat4) and do NOT have category (cat5 OR cat6)

`search=(&(|(cat=cat1)(cat=cat2))(|(cat=cat3)(cat=cat4))(!(|(cat=cat5)(cat=cat6))))`
or
`search=(AND(OR(cat=cat1)(cat=cat2))(OR(cat=cat3)(cat=cat4))(NOT(OR(cat=cat5)(cat=cat6))))`
or
`search=(and(or(cat=cat1)(cat=cat2))(or(cat=cat3)(cat=cat4))(not(or(cat=cat5)(cat=cat6))))`
 
## Advantages
1. Since we're using a standard LDAP format for our searches, we can use an open source library to parse the search string.
1. Since we're using a standard LDAP format, we can encourage consumers to use the same library to build the search string.
1. We can extend this search format to include date searches in the future.
1. Prototype already written and tested to build SQL query from LDAP search filter.
1. Since this new search pattern always begins with a "(" character, we can support backward compatibility with our old search pattern since those search strings always begin with a "+" character.

## Possible Disadvantages
1. Search pattern not intuitive (requires some training to understand LDAP searching), but this can be mitigated by encouraging consumers to use standard LDAP library to build searches and by the fact that we'll still be backwards compatible.
1. Possible performance degradation, due to non optimized searches. Need testing to see effect.