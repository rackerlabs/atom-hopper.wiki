# HTTP Status Codes

AH will return the appropriate HTTP Status Codes based on the request.

Based on the Atom Publishing Protocol, [RFC 5023](http://bitworking.org/projects/atom/rfc5023.html) and the HTTP specification, [RFC 2616](http://tools.ietf.org/html/rfc2616)

The Atom Protocol uses the response status codes defined in HTTP to indicate the success or failure of an operation. Consult the HTTP specification [RFC2616](http://tools.ietf.org/html/rfc2616) for detailed definitions of each status code. Implementers are asked to note that according to the HTTP specification, HTTP 4xx and 5xx response entities SHOULD include a human-readable explanation of the error.

The following codes may be returned by Atom Hopper:
<table>
<tr><th>Code Category</th><th>Code</th><th>Code Description</th><th>Example Request</th><th>Example Response </th><th>Notes</th></tr>
<tr><td>Successful</td><td>200</td><td>OK</td><td>GET to Collection URI.</td><td>200 + Atom Feed Document</td><td> </td></tr>
<tr><td>Successful</td><td>200</td><td>OK</td><td>GET to Member URI.</td><td>200 + Member Representation </td><td> </td>
<tr><td>Successful</td><td>201</td><td>Created</td><td>POST to Collection URI with Member Representation.</td><td>Location: Member Entry URI</td><td> </td></tr>
<tr><td>Client Error</td><td>405</td><td>Method Not Allowed</td><td> </td><td> </td><td>Valid response.&nbsp; A PUT or DELETE trigger possibly.  </td></tr>
<tr><td>Client Error</td><td>422</td><td> </td><td>Typically this error occurs when malformed ATOM XML is passed to Atom Hopper. It can also occur when no ATOM XML was passed in. </td><td> </td><td>Valid response.  Syntax errors in body may trigger this. </td></tr>
<tr><td>Server Error</td><td>500</td><td>Internal Server Error</td><td>POST while database is offline. </td><td> </td><td>This is returned for the network failure scenario - if the database server is rebooted, Atom Hopper will return a 500 until the database is ready again.  When the database comes online, Atom Hopper begins to save entries again. </td></tr>

</table>

**Note:** POST with malformed request could be 400 or 422. AtomServer uses the following codes:
* 400 BAD REQUEST Invalid request URI or header, or unsupported nonstandard parameter.
* 422 BAD CONTENT The Entry <content> is not valid