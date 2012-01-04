# HTTP Status Codes

AH will return the appropriate HTTP Status Codes based on the request.

Based on the Atom Publishing Protocol, RFC 5023: [http://bitworking.org/projects/atom/rfc5023.html] and the HTTP specification, RFC 2616: [http://tools.ietf.org/html/rfc2616]

The Atom Protocol uses the response status codes defined in HTTP to indicate the success or failure of an operation. Consult the HTTP specification [RFC2616|http://tools.ietf.org/html/rfc2616] for detailed definitions of each status code. Implementers are asked to note that according to the HTTP specification, HTTP 4xx and 5xx response entities SHOULD include a human-readable explanation of the error.

The following codes may be returned by Atom Hopper:
<table>
<tr><th>Code Category</th><th>Code</th><th>Code Description</th><th>Example Request/Response Contents</th><th>Tested</th><th>Notes</th></tr>
<tr><td>Successful</td><td>200</td><td>OK</td><td>_Request:_ GET to Collection URI. _Response:_ 200 + Atom Feed Document</td><td> Passed</td><td> </td></tr>
<tr><td>Successful</td><td>200</td><td>OK</td><td>_Request:_ GET to Member URI. _Response:_ 200 + Member Representation </td><td>Passed </td><td> </td>
<tr><td>Successful</td><td>201</td><td>Created</td><td>_Request:_ POST to Collection URI with Member Representation. _Response:_ Location: Member Entry URI</td><td> </td><td> </td></tr>
<tr><td>Successful</td><td>204</td><td>No Content</td><td> </td><td> </td><td>Valid response, but only for DELETE. </td></tr>
<tr><td>Redirection</td><td>304</td><td>Not Modified</td><td> </td><td> </td><td>Valid response.&nbsp; We don't do PUT, so not sure here.  </td></tr>
<tr><td>Client Error</td><td>405</td><td>Method Not Allowed</td><td> </td><td> </td><td>Valid response.&nbsp; A PUT or DELETE trigger possibly.  </td></tr>
<tr><td>Client Error</td><td>422</td><td> </td><td>Typically this error occurs when malformed ATOM XML is passed to Atom Hopper  </td></tr>Passed</td><td>Valid response, but should be a 422.  Syntax errors in body may trigger this. </td></tr>
<tr><td>Server Error</td><td>500</td><td>Internal Server Error</td><td>_Request:_ POST while database is offline.</td><td>Passed</td><td>This is returned for the network failure scenario - if the database server is rebooted, Atom Hopper will return a 500 until the database is ready again.  When the database comes online, Atom Hopper begins to save entries again. </td></tr>

</table>

*What's returned for a PUT to Member URI with Member Representation?* AH doesn't support PUT, so return 405 or 501?
*What's returned for a DELETE to Member URI?* AH doesn't support DELETE, so return 405 or 501?

The following codes will never be returned by Atom Hopper:
|| Code Category || Code || Code Description || Notes ||
| Informational | 100 | Continue | |
| Informational | 101 | Switching Protocols | |
| Successful | 202 | Accepted | |
| Successful | 203 | Non-Authoritative Information | |
| Successful | 205 | Reset Content | |
| Successful | 206 | Partial Content | |
| Redirection | 300 | Multiple Choices | |
| Redirection | 301 | Moved Permanently | |
| Redirection | 302 | Found | |
| Redirection | 303 | See Other | |
| Redirection | 305 | Use Proxy | |
| Redirection | 306 | (Unused) | |
| Redirection | 307 | Temporary Redirect | |
| Client Error | 401 | Unauthorized | |
| Client Error | 402 | Payment Required | |
| Client Error | 403 | Forbidden | |
| Client Error | 404 | Not Found | |
| Client Error | 406 | Not Acceptable | |
| Client Error | 407 | Proxy Authentication Required | |
| Client Error | 408 | Request Timeout | |
| Client Error | 409 | Conflict | |
| Client Error | 410 | Gone | |
| Client Error | 411 | Length Required | |
| Client Error | 412 | Precondition Failed | |
| Client Error | 413 | Request Entity Too Large | |
| Client Error | 414 | Request-URI Too Long | |
| Client Error | 415 | Unsupported Media Type | |
| Client Error | 416 | Requested Range Not Satisfiable | |
| Client Error | 417 | Expectation Failed | |
| Server Error | 501 | Not Implemented | |
| Server Error | 502 | Bad Gateway | |
| Server Error | 503 | Service Unavailable | |
| Server Error | 504 | Gateway Timeout | |
| Server Error | 505 | HTTP Version Not Supported | |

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