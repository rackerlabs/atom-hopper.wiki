##Using Atom Hopper##

###Adding a New Entry###

The following is an example of a simple ATOM entry (with three categories):

```xml
<entry xmlns="http://www.w3.org/2005/Atom">
  <title type="text">This is the title</title>
  <updated>2011-09-22T21:39:49.904Z</updated>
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
* An HTTP/HTTPS POST is used to insert new ATOM entries into Atom Hopper. You will need to make the appropriate changes to Apache Tomcat (or whatever application server you are using) to support HTTPS/SSL.

Once you have posted the above ATOM XML to the correct Atom Hopper endpoint you should receive an **HTTP 201** (Created) response back along with the ATOM XML you posted in the body.

##Complex ATOM Entry Example##

The following is an example of a complex ATOM entry:

```xml
    <entry xmlns="http://www.w3.org/2005/Atom">
        <author>
            <name>Entry Author 1 of 2</name>
            <email>Author 1 email.</email>
            <uri>http://author.uri/1</uri>
        </author>
        <author>
            <name>Author 2 name.</name>
            <email>Author 2 email.</email>
            <uri>http://author.uri/2</uri>
        </author>
        <category term="Entry category 1 term." scheme="Category_Scheme_1" label="Entry category 1 label"/>
        <category term="Entry category 2 term." scheme="Category_Scheme_2" label="Entry category 2 label."/>
        <content type="text">Entry content, whooo hoooo!</content>
        <contributor>
            <name>Entry contributor 1 of 2.</name>
            <email>Contributor 1 email.</email>
            <uri>http://contributor.uri/1</uri>
        </contributor>
        <contributor>
            <name>Contributor 2 name.</name>
            <email>Contributor 2 email.</email>
            <uri>http://contributor.uri/2</uri>
        </contributor>
        <link href="http://entry.link/1"/>
        <link href="http://entry.link/2"/>
        <published>2011-11-14T16:32:12.800Z</published>
        <rights type="text">Entry copyright info.</rights>
        <source>
            <author>
                <name>Source author 1 name.</name>
                <email>Source author 1 email.</email>
                <uri>http://source.author.uri/1</uri>
            </author>
            <author>
                <name>Source author 2 name.</name>
                <email>Source author 2 email.</email>
                <uri>http://source.author.uri/2</uri>
            </author>
        <category term="Source category 1 term." scheme="Source_Category_Scheme1" label="Source category 1 label"/>
        <category term="Source category 2 term." scheme="Source_Category_Scheme2" label="Source category 2 label."/>
        <contributor>
            <name>Source contributor 1 of 2.</name>
        </contributor>
        <contributor>
            <name>Source contributor 2 of 2.</name>
        </contributor>
            <generator uri="Generator_IRI." version="Generator_version.">Generator_value.</generator>
            <icon>Source_icon_IRI.</icon>
            <id>Source_ID.</id>
            <link href="Source_link_1_of_2"/>
            <link href="Source_link_2_of_2"/>
            <rights type="text">Source rights.</rights>
            <subtitle type="text">Source subtitle.</subtitle>
            <title type="text">Source Title.</title>
            <updated>2011-11-14T16:32:12.800Z</updated>
        </source>
        <summary type="text">Entry summary.</summary>
        <title type="text">Entry title - entryWithComplexAuthorAndContributor.</title>
        <updated>2011-11-14T16:32:12.800Z</updated>
    </entry>
```

###Adding One or More Categories###

Atom Hopper can query based upon **Categories** (see further below for an example).

To add categories to an ATOM entry you must include the category element along with a **term** attribute:

**Single Category**
```xml
<category term="mycategory1" />
```

**Multiple Categories**

```xml
<category term="mycategory1" />
<category term="mycategory2" />
```

###Getting the Feed###

An **HTTP GET** is used to retrieve the ATOM feed (or a single entry) from Atom Hopper. The HTTP GET request supports asking for a specific entry, forward and backward paging, category searches, and JSON feed returns.

To get the feed on a default installation perform an HTTP GET against the following URL:
```
http://localhost:8080/namespace/feed/ 
```

Within the feed head are several links similar to those below:
```
<link href="http://localhost/ah-war-0.10.2-SNAPSHOT/namespace/feed/entries/urn:uuid:75ff4c06-aeda-4981-a608-ea257149ee51" rel="last" />
<link href="http://localhost:8080/ah-war-0.10.2-SNAPSHOT/namespace/feed/" rel="current" />
<link href="http://localhost:8080/ah-war-0.10.2-SNAPSHOT/namespace/feed/?marker=urn%3Auuid%3A75ff4c06-aeda-4981-a608-ea257149ee51" rel="next" />
```

* The **last** links to the oldest (very first) ATOM entry in the database for the specified feed.  This can be useful for finding the first ATOM entry ever inserted for a given feed.

* The **current** link brings back the entry you're currently viewing.  Keep in mind: in the example above we are hitting the feed with no options; if any new ATOM entries have been entered, then those will appear as well.

* The **next** link allows you to page to the next page of ATOM entries. 

A **previous** link may also appear, allowing you to page backwards if there are ATOM entries prior to the entries you're currently viewing.

###Self Referencing Links with HTTP/HTTPS###

You will notice when the ATOM feed is returned each ATOM entry will have a self-referencing link. The appearance of your self-referencing ATOM entry links will depend upon whether you use HTTP or HTTPS.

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
    <td>marker</td><td>The unique id of an ATOM entry</td><td>Valid ID</td><td>(none)</td>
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

The limit parameter may be used to specify the number of entries to return. By default this limit is set to 25.  the minimum limit is 1 and te maximum is 1000.

**This example shows a marker set and the limit set to 50, paging forward**
```
 http://localhost:8080/namespace/feed/?marker=urn:uuid:8439541b-b40e-4c23-b290-2820bd64257d&direction=forward&limit=50
```

**This example shows a marker set and the limit set to 50, paging backward**
```
http://localhost:8080/namespace/feed/?marker=urn:uuid:8439541b-b40e-4c23-b290-2820bd64257d&direction=backward&limit=50
```

###Getting a Single Entry###

**Note:** The uuid keyword is the unique ID of the ATOM entry and will be entered by Atom Hopper.

Entries return one ATOM XML entry which can be used to return a specific entry by itself.

```
http://localhost:8080/namespace/feed/entries/urn:uuid:8439541b-b40e-4c23-b290-2820bd64257d 
```

###Filter Entries by Category (Experimental)###

**Note:** The category search functionality is experimental at this time and does not work well with paging feeds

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

###JSON Feed Returns (Experimental)###

You can receive a feed in [JSON](http://json.org/) format by doing the following:

```
http://localhost:8080/namespace/feed/?format=json
```

We use the [Abdera JSON Writer](https://cwiki.apache.org/ABDERA/json-serialization.html) to translate simple ATOM entries to JSON. Make sure to fully test this with your ATOM entries to ensure the JSON is properly matched.

**Note:** If you want to embed JSON into an ATOM XML entry then make sure to wrap the JSON content in an XML CDATA section.

###Weak eTag Support###

Atom Hopper supports weak eTags.  Weak eTags are sent back in the HTTP header with a name of Etag.  A weak eTag for a feed containing more than one ATOM entry looks like this:

```
W/"urn:uuid:21d39ce9-940b-4277-baa3-7daa3f209e76:urn:uuid:def3ba91-799f-4347-833e-d9a97d3359dc"
```

A weak eTag for a feed with only one ATOM entry looks like this:
```
W/"urn:uuid:21d39ce9-940b-4277-baa3-7daa3f209e76:urn:uuid:21d39ce9-940b-4277-baa3-7daa3f209e76"
```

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