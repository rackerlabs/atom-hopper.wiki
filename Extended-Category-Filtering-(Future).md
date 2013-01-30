This page describes the design of extended category filtering, which is **not yet implemented**.

# Requirements:

            1) Need to allow AND searches

            2) Need to allow OR searches

            3) Need to allow NOT searches

           

Like to haves:

            1) Backward compatibility

            2) Complex search ability

            3) Ease of Use

           

Proposed Search Format

======================

 

Use LDAP query structure, and also allow the use of the words AND, OR and NOT in place of &, | and !. Also allow lowercase and, or, and not.

 

Showing both acceptable structures below.

 

AND Search Example:

-------------------

search=(&(cat=cat1)(cat=cat2))

search=(AND(cat=cat1)(cat=cat2))

 

Returns all entries that have both cat1 AND cat2 categories

 

OR Search Example:

------------------

search=(|(cat=cat1)(cat=cat2))

search=(OR(cat=cat1)(cat=cat2))

 

Returns all entries that have cat1 OR cat2 categories

 

NOT Search Example:

-------------------

search=(!(cat=cat1))

search=(NOT(cat=cat1))

 

Returns all entries that do NOT have cat1 category

 

COMPLEX Search Example:

-----------------------

search=(&(|(cat=cat1)(cat=cat2))(|(cat=cat3)(cat=cat4))(!(|(cat=cat5)(cat=cat6))))

search=(AND(OR(cat=cat1)(cat=cat2))(OR(cat=cat3)(cat=cat4))(NOT(OR(cat=cat5)(cat=cat6))))

 

Returns all entries that have:

            Category (cat 1 OR cat 2) AND have category (cat3 OR cat4) and do NOT have category (cat5 OR cat6)

           

Advantages

----------

            1) Since we're using a standard LDAP format for our searches, we can use an open source library to parse the search string.

            2) Since we're using a standard LDAP format, we can encourage consumers to use the same library to build the search string.

            3) We can extend this search format to include date searches in the future.

            4) Prototype already written and tested to build SQL query from LDAP search filter.

            5) Since this new search pattern always begins with a "(" character, we can support backward compatibility with our old search pattern since those search strings always begin with a "+" character.

           

Possible Disadvantages

---------------------

            1) Search pattern not intuitive (requires some training to understand LDAP searching), but this can be mitigated by encouraging consumers to use standard LDAP library to build searches and by the fact that we'll still be backwards compatible.

            2) Possible performance degradation, due to non optimized searches. Need testing to see effect.
