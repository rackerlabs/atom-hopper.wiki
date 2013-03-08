Atom Hopper uses [Yammer Metrics](http://metrics.codahale.com/) to capture metrics.

## Metrics captured in Atom Hopper and published via JMX ##

### Counters ###

* entries-created-for-NAMESPACE/FEED
<pre>Running count of entries posted for each namespace/feed</pre>

### Timers ###

* post-entry
<pre>Time it takes to post an entry</pre>
* db-post-entry
<pre>Time it takes to write an entry in the database</pre>

Note: In all the timers below the value of XXX is one of "tiny, small, medium and large".

* get-feed-head-XXXX, get-feed-head-with-cats-XXX
<pre>Time it takes to process a get feed head request (with and without search)</pre>
* db-get-feed-head-XXXX, db-get-feed-head-with-cats-XXX
<pre>Time it takes to retrieve the feed head entries from the database</pre>

* get-feed-page-XXXX, get-feed-page-with-cats-XXX
<pre>Time it takes to process a get feed page request (with and without search categories)</pre>
* db-get-feed-page-XXXX, db-get-feed-page-with-cats-XXX
<pre>Time it takes to retrieve the feed page entries from the database (with and without search categories)</pre>

* get-last-page-XXXX, get-last-page-with-cats-XXX
<pre>Time it takes to process a get last page request (with and without search categories)</pre>
* db-get-last-page-XXXX, db-get-last-page-with-cats-XXX
<pre>Time it takes to retrieve the last page entries from the database (with and without search categories)</pre>