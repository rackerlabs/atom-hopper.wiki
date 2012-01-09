h3. Preliminary Performance Metrics

These tests should not be taken as the absolute truth at this point but are some good *preliminary* numbers to look over.

Something to keep in mind: This test used the default settings for the databases (H2, MySQL, Postgresql), Tomcat 7 and Atom Hopper version 0.9.5.&nbsp; A production deployment of Atom Hopper will be using actual servers and tuned master/slave databases in addition to a caching layer.


The specs of the testing hardware is as follows:
* MacBook Pro (2011)
* 2.2 GHz Intel Core i7
* 4 GB 1333 MHz DDR3
* L2 Cache per Core: 256 KB
* L3 Cache: 6 MB
* 7200 RPM Hard Drive


The *POST* tests (inserts) used a 4K payload taken from the NOVA team's feed.

|| Database || POST (Requests Per Second) || GET (Requests Per Second) ||
| Postgresql | 1341.0 | 13.6 |
| MySQL | 746.0 | 40.3 |
| H2 | 654.0 | 6.7 - 50.1 * |





\*H2 performance greatly varied on the size of the database - the larger it grew the worse performance.


The best results for *POST* against Postgresql was *1560 requests per second*.&nbsp; Each test was conducted with JMeter.