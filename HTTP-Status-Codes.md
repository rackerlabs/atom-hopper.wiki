# HTTP Status Codes

AH will return the appropriate HTTP Status Codes based on the request.

Based on the Atom Publishing Protocol, RFC 5023: [http://bitworking.org/projects/atom/rfc5023.html] and the HTTP specification, RFC 2616: [http://tools.ietf.org/html/rfc2616]

The Atom Protocol uses the response status codes defined in HTTP to indicate the success or failure of an operation. Consult the HTTP specification [RFC2616|http://tools.ietf.org/html/rfc2616] for detailed definitions of each status code. Implementers are asked to note that according to the HTTP specification, HTTP 4xx and 5xx response entities SHOULD include a human-readable explanation of the error.

The following codes may be returned by Atom Hopper:
<table>
<tr><th>Code Category</th><th>Code</th><th>Code Description</th><th>Example Request</th><th>Example Response </th><th>Test ID</th><th>Notes</th></tr>
<tr><td>Successful</td><td>200</td><td>OK</td><td>GET to Collection URI.</td><td>200 + Atom Feed Document</td><td> Passed</td><td> </td></tr>
<tr><td>Successful</td><td>200</td><td>OK</td><td></td><td>GET to Member URI.</td><td>200 + Member Representation </td><td>Passed </td><td> </td>
<tr><td>Successful</td><td>201</td><td>Created</td><td>POST to Collection URI with Member Representation.</td><td>Location: Member Entry URI</td><td> </td><td> </td></tr>
<tr><td>Successful</td><td>204</td><td>No Content</td><td> </td><td> </td><td> </td><td>Valid response, but only for DELETE. </td></tr>
<tr><td>Redirection</td><td>304</td><td>Not Modified</td><td> </td><td> </td><td> </td><td>Valid response. We don't do PUT, so not sure here.  </td></tr>
<tr><td>Client Error</td><td>405</td><td>Method Not Allowed</td><td> </td><td> </td><td> </td><td>Valid response.&nbsp; A PUT or DELETE trigger possibly.  </td></tr>
<tr><td>Client Error</td><td>422</td><td> </td><td>Typically this error occurs when malformed ATOM XML is passed to Atom Hopper </td><td> </td><td>Passed</td><td>Valid response.  Syntax errors in body may trigger this. </td></tr>
<tr><td>Server Error</td><td>500</td><td>Internal Server Error</td><td>POST while database is offline. </td><td> </td><td>Passed</td><td>This is returned for the network failure scenario - if the database server is rebooted, Atom Hopper will return a 500 until the database is ready again.  When the database comes online, Atom Hopper begins to save entries again. </td></tr>

</table>

*What's returned for a PUT to Member URI with Member Representation?* AH doesn't support PUT, so return 405 or 501?
*What's returned for a DELETE to Member URI?* AH doesn't support DELETE, so return 405 or 501?

The following codes will never be returned by Atom Hopper:
<table>
<tr><th>Code Category<th></th>Code<th></th>Code Description</th></tr>
<tr><td>Informational</td><td>100</td><td>Continue</td></tr>
<tr><td>Informational</td><td>101</td><td>Switching Protocols</td></tr>
<tr><td>Successful</td><td>202</td><td>Accepted</td></tr>
<tr><td>Successful</td><td>203</td><td>Non-Authoritative Information</td></tr>
<tr><td>Successful</td><td>205</td><td>Reset Content</td></tr>
<tr><td>Successful</td><td>206</td><td>Partial Content</td></tr>
<tr><td>Redirection</td><td>300</td><td>Multiple Choices</td></tr>
<tr><td>Redirection</td><td>301</td><td>Moved Permanently</td></tr>
<tr><td>Redirection</td><td>302</td><td>Found</td></tr>
<tr><td>Redirection</td><td>303</td><td>See Other</td></tr>
<tr><td>Redirection</td><td>305</td><td>Use Proxy</td></tr>
<tr><td>Redirection</td><td>306</td><td>(Unused)</td></tr>
<tr><td>Redirection</td><td>307</td><td>Temporary Redirect</td></tr>
<tr><td>Client Error</td><td>401</td><td>Unauthorized</td></tr>
<tr><td>Client Error</td><td>402</td><td>Payment Required</td></tr>
<tr><td>Client Error</td><td>403</td><td>Forbidden</td></tr>
<tr><td>Client Error</td><td>404</td><td>Not Found</td></tr>
<tr><td>Client Error</td><td>406</td><td>Not Acceptable</td></tr>
<tr><td>Client Error</td><td>407</td><td>Proxy Authentication Required</td></tr>
<tr><td>Client Error</td><td>408</td><td>Request Timeout</td></tr>
<tr><td>Client Error</td><td>409</td><td>Conflict</td></tr>
<tr><td>Client Error</td><td>410</td><td>Gone</td></tr>
<tr><td>Client Error</td><td>411</td><td>Length Required</td></tr>
<tr><td>Client Error</td><td>412</td><td>Precondition Failed</td></tr>
<tr><td>Client Error</td><td>413</td><td>Request Entity Too Large</td></tr>
<tr><td>Client Error</td><td>414</td><td>Request-URI Too Long </td></tr>
<tr><td>Client Error</td><td>415</td><td>Unsupported Media Type</td></tr>
<tr><td>Client Error</td><td>416</td><td>Requested Range Not Satisfiable</td></tr>
<tr><td>Client Error</td><td>417</td><td>Expectation Failed</td></tr>
<tr><td>Server Error</td><td>501</td><td>Not Implemented </td></tr>
<tr><td>Server Error</td><td>502</td><td>Bad Gateway</td></tr>
<tr><td>Server Error</td><td>503</td><td>Service Unavailable</td></tr>
<tr><td>Server Error</td><td>504</td><td>Gateway Timeout </td></tr>
<tr><td>Server Error</td><td>505</td><td>HTTP Version Not Supported</td></tr>
</table>
Note 1:
POST with malformed request could be 400 or 422. AtomServer uses the following codes:
* 400 BAD REQUEST Invalid request URI or header, or unsupported nonstandard parameter.
* 422 BAD CONTENT The Entry <content> is not valid

*AtomServer* HTTP STATUS CODES - may or may not correspond with Atom Hopper HTTP Status Codes

* Code                                     Explanation
* 200 OK                     No error.
* 201 CREATED                 Creation of a resource was successful.
* 304 NOT MODIFIED           The resource hasn't changed since the time specified in the request's If-Modified-Since header.
* 400 BAD REQUEST             Invalid request URI or header, or unsupported nonstandard parameter.
* 401 UNAUTHORIZED         Authorization required.
* 403 FORBIDDEN                Unsupported standard parameter, or authentication or authorization failed.
* 404 NOT FOUND                Resource (such as a feed or entry) not found.
* 409 CONFLICT                 Specified version number doesn't match resource's latest version number.
* 422 BAD CONTENT              The Entry <content> is not valid
* 500 INTERNAL SERVER ERROR Internal error. This is the default code that is used for all unrecognized errors.
Details at: [http://atomserver.codehaus.org/docs/protocol_reference.html#http-status-codes]