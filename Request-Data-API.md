## Request Data

This is documentation of the Cowmachine Request Data API as embodied
by the `webmachine_req` module. This module is the means by which controllers
access and manipulate the state of the request they are handling.

Given that all [[Cowmachine controller functions|Controller Functions] have
the following signature:

```erlang
f(Context) -> {Result, Context}
```

The request `Context` argument and return value is one of:

 * A map, then it is assumed to be a `cowboy_req:req()` request map
 * A tuple, then the 2nd field must be the `cowboy_req:req()` request map

Example of such a tuple definition:

```erlang
-record(context, { req :: cowboy_req:req(), ... }.
```

After the `req` you can add any fields for your application.
Cowmachine can modify the cowboy request in your request context state.

The request in the `Context` must only be accessed and manipulated
using the `cowmachine_req` functions.

Application specific fields in the `Context` record must be accessed
directly, without calling `cowmachine_req` functions.

## Types

A couple of nonstandard types are assumed here:

<table>
    <thead>
        <tr>
            <th>Type</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><tt>context()</tt></td>
            <td>record (see above) or a <tt>cowboy_req:req()</tt> map</td>
        </tr>
        <tr>
            <td><tt>streambody()</tt></td>
            <td>A Cowmachine [[streamed body format|Streamed Body]]</td>
        </tr>
        <tr>
            <td><tt>headers()</tt></td>
            <td>a structure used in Cowboy for HTTP header storage</td>
        </tr>
    </tbody>
</table>


## Functions

<table>
    <thead>
        <tr>
            <th>Function</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><tt>method(context()) -&gt; &lt;&lt;"GET"&gt;&gt; &lt;&lt;"POST"&gt;&gt;, &lt;&lt;"DELETE"&gt;&gt;, ...</tt></td>
            <td>The HTTP method used by the client.</td>
        </tr>
        <tr>
            <td><tt>version(context()) -&gt; {integer(),integer()}</tt></td>
            <td>The HTTP version used by the client. Most often <tt>{1,1}</tt> or <tt>{2,0}</tt>.</td>
        </tr>
        <tr>
            <td><tt>peer(context()) -&gt; binary()</tt></td>
            <td>The IP address of the client.</td>
        </tr>
        <tr>
            <td><tt>disp_path(context()) -&gt; binary()</tt></td>
            <td>
                The "local" path of the dispatched URI; the part after any prefix used in [[dispatching|Dispatch]].
                Of the three path accessors, this is the one you usually want. This is also the one that will change after
                create_path is called in your [[controller functions|Controller Functions]].
            </td>
        </tr>
        <tr>
            <td><tt>path(context()) -&gt; binary()</tt></td>
            <td>The path part of the URI -- after the host and port, but not including any query string.</td>
        </tr>
        <tr>
            <td><tt>raw_path(context()) -&gt; binary()</tt></td>
            <td>The entire path part of the URI, including any query string present.</td>
        </tr>
        <tr>
            <td><tt>path_info(atom(),context()) -&gt; 'undefined', binary()</tt></td>
            <td>Looks up a binding as described in [[dispatch configuration</Dispatching]].</
        </tr>
        <tr>
            <td><tt>path_info(context()) -&gt; any()</tt></td>
            <td>The dictionary of bindings as described in [[dispatch configuration</Dispatching]].</
        </tr>
        <tr>
            <td><tt>path_tokens(context()) -&gt; list()</tt></td>
            <td>This is a list of binary() terms, the disp_path components split by "/".</td>
        </tr>
        <tr>
            <td><tt>get_req_header(binary(),context()) -&gt; 'undefined', binary()</tt></td>
            <td>Look up the value of an incoming request header. The header must be lower case (example: <tt>&lt;&lt;"content-type"&gt;&gt;</tt>)</td>
        </tr>
        <tr>
            <td><tt>req_headers(context()) -&gt; mochiheaders()</tt></td>
            <td>The incoming HTTP headers. Generally, get_req_header is more useful.</td>
        </tr>
        <tr>
            <td><tt>req_body(context()) -&gt; 'undefined', binary()</tt></td>
            <td>The incoming request body, if any.</td>
        </tr>
        <tr>
            <td><tt>stream_req_body(context(),integer()) -&gt; streambody()</tt></td>
            <td>The incoming request body in [[streamed|Streamed Body]] form, with hunks no bigger than the integer argument.</
        </tr>
        <tr>
            <td><tt>get_cookie_value(binary(),context()) -&gt; binary()</tt></td>
            <td>Look up the named value in the incoming request cookie header.</td>
        </tr>
        <tr>
            <td><tt>req_cookie(context()) -&gt; binary()</tt></td>
            <td>The raw value of the cookie header. Note that get_cookie_value is often more useful.</td>
        </tr>
        <tr>
            <td><tt>get_qs_value(binary(),context()) -&gt; 'undefined', binary()</tt></td>
            <td>Given the name of a key, look up the corresponding value in the query string.</td>
        </tr>
        <tr>
            <td><tt>get_qs_value(binary(),binary(),context()) -&gt; binary()</tt></td>
            <td>Given the name of a key and a default value if not present, look up the corresponding value in the query string.</td>
        </tr>
        <tr>
            <td><tt>req_qs(context()) -&gt; [{binary(), binary()}]</tt></td>
            <td>The parsed query string, if any. Note that get_qs_value is often more useful.</td>
        </tr>
        <tr>
            <td><tt>get_resp_header(binary(),context()) -&gt; binary()</tt></td>
            <td>Look up the current value of an outgoing request header.</td>
        </tr>
        <tr>
            <td><tt>resp_redirect(context()) -&gt; bool()</tt></td>
            <td>the last value passed to do_redirect, false otherwise -- if true, then some responses will be 303 instead of 2xx where applicable</td>
        </tr>
        <tr>
            <td><tt>resp_headers(context()) -&gt; headers()</tt></td>
            <td>The outgoing HTTP headers. Generally, get_resp_header is more useful.</td>
        </tr>
        <tr>
            <td><tt>resp_body(context()) -&gt; 'undefined', binary()</tt></td>
            <td>The outgoing response body, if one has been set. Usually, append_to_response_body is the best way to set this.</td>
        </tr>
    </tbody>
</table>

## Request Modification Functions

The functions for (nondestructive) modification of `context()` terms are:

<table>
    <thead>
        <tr>
            <th>Function</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><tt>set_resp_header(binary(),binary(),context()) -&gt; context()</tt></td>
            <td>Given a header name and value, set an outgoing request header to that value.</td>
        </tr>
        <tr>
            <td><tt>set_disp_path(binary(),context()) -&gt; context()</tt></td>
            <td>The disp_path is the only path that can be changed during a request. This function will do so.</td>
        </tr>
        <tr>
            <td><tt>set_req_body(binary(),context()) -&gt; context()</tt></td>
            <td>Replace the incoming request body with this for the rest of the processing.</td>
        </tr>
        <tr>
            <td><tt>set_resp_body(binary(),context()) -&gt; context()</tt></td>
            <td>Set the outgoing response body to this value.</td>
        </tr>
        <tr>
            <td><tt>set_resp_body(streambody(),context()) -&gt; context()</tt></td>
            <td>Use this [[streamed body|Streamed Body]] to produce the outgoing response body on demand.</td>
        </tr>
        <tr>
            <td><tt>set_resp_headers([{binary(),binary()}],context()) -&gt; context()</tt></td>
            <td>Given a list of two-tuples of <tt>{headername,value}</tt>, set those outgoing response headers.</td>
        </tr>
        <tr>
            <td><tt>remove_resp_header(binary(),context()) -&gt; context()</tt></td>
            <td>Remove the named outgoing response header.</td>
        </tr>
    </tbody>
</table>

