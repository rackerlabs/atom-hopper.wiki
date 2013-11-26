<hr/>
##### Table of Contents
[Adding a New Entry](#add-new-entry)<br/>
= [Adding One or More Categories](#add-one-or-more-categories)<br/> 
[Getting the Feed](#get-feed)<br/>
= [Response Format](#response-format)<br/>
= [Parsing Atom Links](#parse-links)<br/>
= [Getting an Archived Feed](#get-archived)<br/>
= [Self Referencing Links with HTTP/HTTPS](#self-referencing-links)<br/>
[Query Parameters](#query-params)<br/>
<hr/>

<a name="#add-new-entry"/>
###Adding a New Entry###
The following is an example of a simple Atom entry (with three categories):

```xml
<entry xmlns="http://www.w3.org/2005/Atom">
  <title type="text">This is the title</title>
  <author>
    <name>John Doe</name>
  </author>
  <content type="text">Hello World</content>
  <category term="MyCategory 1" />
  <category term="MyCategory 2" />
  <category term="MyCategory 3" />
</entry>
```

The above ATOM XML can be sent to Atom Hopper via an **HTTP POST** along with the following HTTP Header:

Content-Type: **application/atom+xml**

* You can use whatever tool you feel comfortable with to POST this entry to Atom Hopper
* An HTTP/HTTPS POST is used to insert new Atom entries into Atom Hopper. You will need to make the appropriate changes to Apache Tomcat (or whatever application server you are using) to support HTTPS/SSL.
* Control and illegal characters must be escaped, whether [XML](http://www.w3.org/TR/REC-xml/) or [JSON](http://www.ietf.org/rfc/rfc4627.txt).

Once you have posted the above Atom XML to the correct Atom Hopper endpoint you should receive an **HTTP 201** (Created) response back along with the Atom XML you posted in the body.

<a name="#add-one-or-more-categories"/>
####Adding One or More Categories####

Atom Hopper can query based upon **Categories** (see further below for an example).

To add categories to an Atom entry you must include the category element along with a **term** attribute:

**Single Category**

```xml
<category term="mycategory1" />
```

**Multiple Categories**

```xml
<category term="mycategory1" />
<category term="mycategory2" />
```
Note: Category tags are case sensitive.

<a name="#get-feed"/>
###Getting the Feed###

An **HTTP GET** is used to retrieve the Atom feed (or a single entry) from Atom Hopper. The HTTP GET request supports asking for the most recent entries in a feed (also called the feed head), a specific entry, forward and backward paging, category searches.

* Note: Control and illegal characters must be escaped in the url.

To get the feed on a default installation perform an HTTP GET against the following URL:

```
http://localhost:8080/namespace/feed/ 
```

**Note:** Starting with Atom Hopper version 1.1.0 we have moved to a paging system to navigate through a feed.  You will now see a **previous**, **next**, and **last** set of links when they are applicable.  The feed header in version 1.1.0+ will look like the following, assuming HTTP client sends the "Accept: application/xml" header:

```xml
  <link href="http://localhost:8080/namespace/feed/?marker=urn:uuid:676f3860-447c-40a3-8f61-9791819cc82f&amp;limit=25&amp;search=&amp;direction=forward" rel="previous" />
  <link href="http://localhost:8080/namespace/feed/?marker=urn:uuid:2de9cd50-5665-48f2-be91-d8fe06fdc471&amp;limit=25&amp;search=&amp;direction=backward" rel="next" />
  <link href="http://localhost:8080/namespace/feed/?marker=urn:uuid:580ea828-67a7-4f96-8c69-b4d05e81e0fa&amp;limit=25&amp;search=&amp;direction=backward" rel="last" />
  <link href="http://localhost:8080/namespace/feed/" rel="current" />
  <link href="http://localhost:8080/namespace/feed/" rel="self" />
```

For version 1.1.0 of Atom Hopper these following links will be used:

* The **current** links to the feed.

* The **last** links to the last page of Atom entries in the database for the specified feed.  This can be useful for finding the first Atom entry ever inserted for a given feed.
**NOTE:** The JDBC adapter uses a mock last link marker.  This is done to help move some of the heavier queries off the feed head call.

* The **self** link brings back the entry you're currently viewing.  Keep in mind: in the example above we are hitting the feed with no options; if any new Atom entries have been entered, then those will appear as well.

* The **next** link allows you to page to the next page of Atom entries. When you get to the end of the feed this link will not be present.

* The **previous** link allows you to page to the previous page of Atom entries. This link is always present in the feed header and if you are at the top of the feed and you follow this link it will return an empty feed (assuming no need entries have come in since you last polled).

<a name="#response-format"/>
####Response Format####
By default, if HTTP client sends the header "Accept: */*", Atom Hopper will return an XML document as a response. It is recommended that HTTP client explicitly sends the "application/xml" in the Accept header.

Atom Hopper also supports the experimental JSON response format. HTTP client can send "application/json" in the Accept header to get JSON response format.

<a name="#parse-links"/>
####Parsing Atom Links####
Per [W3C HTML spec](http://www.w3.org/TR/html4/appendix/notes.html#h-B.2.2), it is illegal to not escape '&' in a URL in HTML document. The above link speaks of having the '&' inside HTML document, particularly the anchor element (<A>) with href attribute.

If HTTP client sends in "Accept: */*" or "Accept: application/xml", Atom Hopper response will be an XML document. Here, the same rule will apply. The <link> element with href attribute will contain a URL and all the XML special characters will be escaped.

**Warning:** Note that when viewed in a web browser or web tool such as Poster, each **&** characters in a link is returned as an HTML ampersand character code.  To follow the link in a web browser or web tool such as Poster, you **must** change each HTML ampersand character code to **&**.  When using Atom Hopper from an application, this will not occur.  For example:

When viewed in a web browser, the feed will return:

```xml
  <link href="http://localhost:8080/namespace/feed/?marker=urn:uuid:676f3860-447c-40a3-8f61-9791819cc82f&amp;limit=25&amp;search=&amp;direction=forward" rel="previous" />
```

To follow this link from a web browser:

```
http://localhost:8080/namespace/feed/?marker=urn:uuid:676f3860-447c-40a3-8f61-9791819cc82f&amp;limit=25&amp;search=&amp;direction=forward
```

It must be changed to:

```
http://localhost:8080/namespace/feed/?marker=urn:uuid:676f3860-447c-40a3-8f61-9791819cc82f&limit=25&search=&direction=forward
```

This should not be a concern though when using an XML parser. 

<a name="#get-archived"/>
#### Getting an Archived Feed

An archived feed is accessed with the same URL format as a regular feed, but the feed XML is constructed slightly differently.

The header for an archive feed will look like the following:
```xml
<link href="http://localhost:8080/archive/glance/events/ORD1/?timestamp=2013-10-23T20:45:50.888+0000&uuid=b1ee2b02-b3a9-48c2-bae5-80146f55dd87&direction=backward&limit=100" rel="self" />
<link href="http://localhost:8080/glance/events" rel="current" />
<link href="http://localhost:8080/archive/glance/events/ORD1/?timestamp=2013-10-23T20:40:04.125+0000&uuid=07eb3cd1-6c87-40e3-9645-6d1788ad8de2&direction=backward&limit=100" rel="next-archive" />
<link href="http://localhost:8080/archive/glance/events/ORD1/?timestamp=2013-10-23T20:45:50.912+0000&uuid=57a59556-af53-4414-baed-17efe2fe8594&direction=forward&limit=100" rel="prev-archive" />
<fh:archive />
```

The following links will be used:

* The **current** links to the corresponding regular feed (the one corresponding to the archive feed).
* The **self** link brings back the entry you're currently viewing. 
* The **next-archive** link allows you to page to the next page of Atom entries. When you get to the end of the feed this link will not be present.
* The **prev-archive** link allows you to page to the previous page of Atom entries. 

The feed will also contain an ``<fh:archive>`` node, denoting it as an archive.

----

<a name="#self-referencing-links"/>
####Self Referencing Links with HTTP/HTTPS####

You will notice when the Atom feed is returned each Atom entry will have a self-referencing link. The appearance of your self-referencing Atom entry links will depend upon whether you use HTTP or HTTPS.

With HTTPS POST:

```xml
<link href="https://domain.com/namespace/feed/entries/urn:uuid:9b850562-d357-4cf8-8811-048a6730e869" rel="self" />
```

With HTTP POST:

```xml
<link href="http://domain.com/namespace/feed/entries/urn:uuid:9b850562-d357-4cf8-8811-048a6730e869" rel="self" />
```

##Query parameters that Atom Hopper understands##

<table>
  <tr>
    <th>Parameter Name</th><th>Description</th><th>Data Type/Acceptable Values</th><th>Default</th>
  </tr>
  <tr>
    <td>marker</td><td>The unique id of an Atom entry</td><td>Valid ID</td><td>(none)</td>
  </tr>
  <tr>
    <td>direction</td><td>The direction from the current marker (or entry) to start getting more entries from</td><td>forward | backward</td><td>forward</td>
  </tr>
  <tr>
    <td>limit</td><td>The number of entries returned. If the entered limit is greater than the actual number of entries, the actual number of entries will be used.</td><td>1 to 1000</td><td>25</td>  
  </tr>
  <tr>
      <td>format</td><td>Returns the feed in JSON format (Experimental)</td><td>json</td><td>(none)</td>
  </tr>
  <tr>
      <td>search</td><td>Allows filtering of feed for only events of specified category.</td><td>String</td><td>(none)</td>
  </tr>
</table>

###Select Entries by Marker and Forward and Backward Paging###

The direction parameter is either **forward** or **backward**.  If the marker is used then the direction should be specified or it will default to forward.

**Forward**
```
http://localhost:8080/namespace/feed/?marker=urn:uuid:8439541b-b40e-4c23-b290-2820bd64257d&direction=forward 
```

**Backward**
```
http://localhost:8080/namespace/feed/?marker=urn:uuid:8439541b-b40e-4c23-b290-2820bd64257d&direction=backward 
```

The limit parameter may be used to specify the number of entries to return. By default this limit is set to 25.  The minimum limit is 1 and the maximum is 1000.

**This example shows a marker set and the limit set to 50, paging forward**
```
 http://localhost:8080/namespace/feed/?marker=urn:uuid:8439541b-b40e-4c23-b290-2820bd64257d&direction=forward&limit=50
```

**This example shows a marker set and the limit set to 50, paging backward**
```
http://localhost:8080/namespace/feed/?marker=urn:uuid:8439541b-b40e-4c23-b290-2820bd64257d&direction=backward&limit=50
```

###Getting a Single Entry###

**Note:** The uuid keyword is the unique ID of the Atom entry and will be entered by Atom Hopper.

Entries return one Atom XML entry which can be used to return a specific entry by itself.

```
http://localhost:8080/namespace/feed/entries/urn:uuid:8439541b-b40e-4c23-b290-2820bd64257d 
```

###Filter Entries by Category### 

The JDBC Data Adapter supports advanced filtering by category, including OR, NOT, and AND criteria. See details and examples at the "Advanced Filtering by Category with the JDBC Adapter" section of [Using-the-JDBC-Data-Adapter](https://github.com/rackerlabs/atom-hopper/wiki/Using-the-JDBC-Data-Adapter).

**Note:** The category search functionality using the Hibernate data adapter is limited to one search item (one category term) at this time. If the query string is malformed it will be ignored and return all results with no filter.

**Single category:**

The entry category must be an exact match and is (currently) case sensitive. No wild cards are supported.  

The following is an example of searching on a category entered as **CAT1**:

```
http://localhost:8080/namespace/feed/?search=%2BCAT1 
```

**Note:** The %2B is the urlencoded value of the **+** operator.

**Multiple categories:**

To perform a search on multiple categories simply append additional categories. This is demonstrated in the following example that searches for two categories (**CAT1** and **CAT5**):

```
http://localhost:8080/namespace/feed/?search=%2BCAT1%2BCAT5 
```

**Note:** Current searching with multiple categories is an "OR" search.  Meaning any entry with containing one or more of the categories specified will be returned. This may change in the future.

###JSON Feed Returns (Experimental)###

You can receive a feed in [JSON](http://json.org/) format by doing the following:

```
http://localhost:8080/namespace/feed/?format=json
```

We use the [Abdera JSON Writer](https://cwiki.apache.org/ABDERA/json-serialization.html) to translate simple Atom entries to JSON. Make sure to fully test this with your Atom entries to ensure the JSON is properly matched.

**Note:** If you want to embed JSON into an Atom XML entry then make sure to wrap the JSON content in an XML CDATA section.

###Weak ETag Support###

Atom Hopper supports weak entity tags (ETags).  
An ETag identitifies a specific version of a feed. When the content of the feed changes, a different ETag is assigned. This is an efficient way of checking whether a previously-processed feed has changed.
Weak ETags are sent back in the HTTP header with a name of ETag.  

A weak ETag for a feed containing more than one Atom entry looks like this:

```
W/"urn:uuid:21d39ce9-940b-4277-baa3-7daa3f209e76:urn:uuid:def3ba91-799f-4347-833e-d9a97d3359dc"
```

A weak ETag for a feed with only one Atom entry looks like this:
```
W/"urn:uuid:21d39ce9-940b-4277-baa3-7daa3f209e76:urn:uuid:21d39ce9-940b-4277-baa3-7daa3f209e76"
```

There are a couple scenarios where an eTag will not be returned:

1. If the feed is empty
2. If you use a marker and set the direction as forward and no entries exists after that marker

###Getting the Atom Hopper Version Information###

When Atom Hopper has been deployed via a WAR file (the RPM installs a WAR as well) then you can perform an HTTP GET to find out what version of Atom Hopper you are running by using the following URL (modify the URL to suit your environment):

```
http://localhost:8080/however-you-have-atomhopper-mapped/buildinfo
```

The important thing to note from above is:

```
/buildinfo
```

You will get a response similar to the following:

```
{"version":"0.10.2-SNAPSHOT","groupId":"org.atomhopper","artifactId":"ah-war"}
```

###Ensure that Atom Hopper logging is working###

When Atom Hopper has been deployed via a WAR file (the RPM installs a WAR as well) then you can perform an HTTP GET to verify logging is working (assuming your **Log4J** file is formatted correctly and in the **/etc/atomhopper/** folder) by using the following URL (modify the URL to suit your environment):

```
http://localhost:8080/however-you-have-atomhopper-mapped/logtest
```

The important thing to note from above is:

```
/logtest
```

You will get a response similar to the following:

```
["The following are messages entered into logging","Test entry for INFO logging","Test entry for WARN logging","Test entry for DEBUG logging","Test entry for ERROR logging"]
```