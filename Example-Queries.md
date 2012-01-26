# Example Queries

## Query Parameters

<table>
<tr><th>Parameter Name</th><th>Description</th><th>Acceptable Values</th><th>Default</th><th>Required</th></tr>
<tr><td>marker</td><td>The unique ID of an Atom Entry</td><td>Valid ID</td><td>(none)</td><td>No</td></tr>
<tr><td>direction</td><td>The direction from the current marker (or entry) to start getting more entries from</td><td><b>forward</b> or <b>backward</b></td><td>forward</td><td>No</td></tr>
<tr><td>limit</td><td>How many entries are returned.  If the entered limit is greater than the actual number of entries, the actual number of entries will be used.</td><td>0 to n</td><td>25</td><td>No</td></tr>
<tr><td>format</td><td>Returns the feed in JSON format</td><td><b>json</b></td><td>(none)</td><td>No</td></tr>
</table>

## POST

An HTTP/HTTPS POST is used to insert new ATOM entries into Atom Hopper.

### HTTP/HTTPS

Depending on whether you use HTTP or HTTPS will determine how your self referencing ATOM entry links will appear.

With HTTPS POST:

    <link href="https://domain.com/namespace/feed/entries/urn:uuid:9b850562-d357-4cf8-8811-048a6730e869" rel="self" />

With HTTP POST:

    <link href="http://domain.com/namespace/feed/entries/urn:uuid:9b850562-d357-4cf8-8811-048a6730e869" rel="self" />

### Add Entry

The following is an example of a simple ATOM entry (with three categories):

    <entry xmlns="http://www.w3.org/2005/Atom">
      <title type="text">This is the title</title>
      <updated>2011-09-22T21:39:49.904Z</updated>
      <author>
        <name>John Doe</name>
      </author>`
      <content type="text">Hello World</content>
      <category term="MyCategory 1" />
      <category term="MyCategory 2" />
      <category term="MyCategory 3" />
    </entry>

The ATOM XML is sent to Atom Hopper via an HTTP POST along with the following HTTP Header:

    Content-Type: application/atom+xml

### Add Category

To add categories to an ATOM entry you need to include the *category* element along with a *term* attribute:

    <category term="mycategory1" />

Multiple categories:

    <category term="mycategory1" />
    <category term="mycategory2" />

The category data will be converted and stored as *lowercase* so that searches will not be case sensitive.  For example, if the following *category* element is sent to Atom Hopper:

    <category term="MyCategory1" />

It will be stored in the Atom Hopper database and sent to subscribers as:

    <category term="mycategory1" />

## GET

An HTTP GET is used to retrieve ATOM entries from Atom Hopper.  The HTTP GET request supports asking for a specific entry, forward and backward paging, category search, and JSON feed returns.

     http://localhost:8080/namespace/feed/ 

Note: Entry order (LIFO or FIFO) is specified in the configuration file when Atom Hopper is installed.  See: [Installing Atom Hopper](https://github.com/rackspace/atom-hopper/wiki/Installing-Atom-Hopper)


### Select Entry by Marker

The *uuid* keyword is the unique ID of the entry.

The *direction* parameter is either *forward* or *backward*. If the *marker* is used without a direction, then the direction will default to *forward*.&nbsp; When paging forward keep in mind the marker entry is also returned with the feed.&nbsp; When paging backwards the marker entry is not returned with the feed.

    http://localhost:8080/namespace/feed/?marker=urn:uuid:8439541b-b40e-4c23-b290-2820bd64257d&direction=forward

    http://localhost:8080/namespace/feed/?marker=urn:uuid:8439541b-b40e-4c23-b290-2820bd64257d&direction=backward

#### Limiting Results in Forward and Backward Paging

The *limit* parameter may be used to specify the number of entries to return. When paging forward keep in mind the marker entry is also returned with the feed.  When paging backwards the marker entry is not returned with the feed.

To return the marker entry and the next two entries:
    http://localhost:8080/namespace/feed/?marker=urn:uuid:8439541b-b40e-4c23-b290-2820bd64257d&direction=forward&limit=2 

To return the two entries prior to the marker entry:
    http://localhost:8080/namespace/feed/?marker=urn:uuid:8439541b-b40e-4c23-b290-2820bd64257d&direction=backward&limit=2 

### Return a Single Entry

The *entries* path may be used to return one specific ATOM XML entry, as opposed to a feed with multiple entries.

    http://localhost:8080/namespace/feed/entries/urn:uuid:8439541b-b40e-4c23-b290-2820bd64257d

### Filter Entries by Category

*Single category:*
The entry category must be an exact match, although it is not case sensitive. No wild cards are currently supported.*&nbsp;* The following is an example of searching on a category entered as *CAT1*.

    http://localhost:8080/namespace/feed/?search=%2BCAT1 

{*}Note:* the *%2B* is the encoded value of the *+* operator.


*Multiple categories:*

To perform a search on multiple categories simply append additional categories examine the following example that search for two categories (*CAT1* and *CAT5*):

    http://localhost:8080/namespace/feed/?search=%2BCAT1%2BCAT5

### JSON Feed Returns

You can receive a feed back in JSON format by doing the following:

    http://localhost:8080/namespace/feed/?format=json

{*}Note:* If you do want to embed JSON into an ATOM XML entry then make sure to wrap the JSON content in an XML CDATA section.


## Weak eTag Support

Atom Hopper supports weak eTags.&nbsp; Weak eTags are sent back in the HTTP header name of *Etag*.  A weak eTag for a feed containing more than one ATOM entry looks like this:

    W/"urn:uuid:21d39ce9-940b-4277-baa3-7daa3f209e76:urn:uuid:def3ba91-799f-4347-833e-d9a97d3359dc" 

A weak eTag for a feed with only one ATOM entry looks like this:

    W/"urn:uuid:21d39ce9-940b-4277-baa3-7daa3f209e76:urn:uuid:21d39ce9-940b-4277-baa3-7daa3f209e76" 


## Complex ATOM Entry Example


This is an example of a complex ATOM entry:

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

