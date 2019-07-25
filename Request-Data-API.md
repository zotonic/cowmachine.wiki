## Request Data

This is documentation of the Cowmachine Request Data API as embodied
by the `webmachine_req` module. This module is the means by which resources
access and manipulate the state of the request they are handling.

Given that all Cowmachine resource functions have the following
signature:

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
            <td>`context()`</td>
            <td>record (see above) or a `cowboy_req:req()` map</td>
        </tr>
        <tr>
            <td>`streambody()`</td>
            <td>A Cowmachine [[streamed body format</Streamed Body]]</td>
        </tr>
        <tr>
            <td>`headers()`</td>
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
            <td>`method(context()) -> <<"GET">>, <<"POST">>, <<"DELETE">>, ...`</td>
            <td>The HTTP method used by the client. )</td>
        </tr>
        <tr>
            <td>`version(context()) -> {integer(),integer()}`</td>
            <td>The HTTP version used by the client. Most often {1,1} or {2,0}.</td>
        </tr>
        <tr>
            <td>`peer(context()) -> binary()`</td>
            <td>The IP address of the client.</td>
        </tr>
        <tr>
            <td>`disp_path(context()) -> binary()`</td>
            <td>
                The "local" path of the resource URI; the part after any prefix used in [[dispatching|Dispatch]].
                Of the three path accessors, this is the one you usually want. This is also the one that will change after
                create_path is called in your [[resource functions|Resource Functions]].
            </td>
        </tr>
        <tr>
            <td>`path(context()) -> binary()`</td>
            <td>The path part of the URI -- after the host and port, but not including any query string.</td>
        </tr>
        <tr>
            <td>`raw_path(context()) -> binary()`</td>
            <td>The entire path part of the URI, including any query string present.</td>
        </tr>
        <tr>
            <td>`path_info(atom(),context()) -> 'undefined', binary()`</td>
            <td>Looks up a binding as described in [[dispatch configuration</Dispatching]].</
        </tr>
        <tr>
            <td>`path_info(context()) -> any()`</td>
            <td>The dictionary of bindings as described in [[dispatch configuration</Dispatching]].</
        </tr>
        <tr>
            <td>`path_tokens(context()) -> list()`</td>
            <td>This is a list of binary() terms, the disp_path components split by "/".</td>
        </tr>
        <tr>
            <td>`get_req_header(binary(),context()) -> 'undefined', binary()`</td>
            <td>Look up the value of an incoming request header. The header must be lower case (example: `<<"content-type">>`)</td>
        </tr>
        <tr>
            <td>`req_headers(context()) -> mochiheaders()`</td>
            <td>The incoming HTTP headers. Generally, get_req_header is more useful.</td>
        </tr>
        <tr>
            <td>`req_body(context()) -> 'undefined', binary()`</td>
            <td>The incoming request body, if any.</td>
        </tr>
        <tr>
            <td>`stream_req_body(context(),integer()) -> streambody()`</td>
            <td>The incoming request body in [[streamed|Streamed Body]] form, with hunks no bigger than the integer argument.</
        </tr>
        <tr>
            <td>`get_cookie_value(binary(),context()) -> binary()`</td>
            <td>Look up the named value in the incoming request cookie header.</td>
        </tr>
        <tr>
            <td>`req_cookie(context()) -> binary()`</td>
            <td>The raw value of the cookie header. Note that get_cookie_value is often more useful.</td>
        </tr>
        <tr>
            <td>`get_qs_value(binary(),context()) -> 'undefined', binary()`</td>
            <td>Given the name of a key, look up the corresponding value in the query string.</td>
        </tr>
        <tr>
            <td>`get_qs_value(binary(),binary(),context()) -> binary()`</td>
            <td>Given the name of a key and a default value if not present, look up the corresponding value in the query string.</td>
        </tr>
        <tr>
            <td>`req_qs(context()) -> [{binary(), binary()}]`</td>
            <td>The parsed query string, if any. Note that get_qs_value is often more useful.</td>
        </tr>
        <tr>
            <td>`get_resp_header(binary(),context()) -> binary()`</td>
            <td>Look up the current value of an outgoing request header.</td>
        </tr>
        <tr>
            <td>`resp_redirect(context()) -> bool()`</td>
            <td>the last value passed to do_redirect, false otherwise -- if true, then some responses will be 303 instead of 2xx where applicable</td>
        </tr>
        <tr>
            <td>`resp_headers(context()) -> headers()`</td>
            <td>The outgoing HTTP headers. Generally, get_resp_header is more useful.</td>
        </tr>
        <tr>
            <td>`resp_body(context()) -> 'undefined', binary()`</td>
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
            <td>`set_resp_header(binary(),binary(),context()) -> context()`</td>
            <td>Given a header name and value, set an outgoing request header to that value.</td>
        </tr>
        <tr>
            <td>`set_disp_path(binary(),context()) -> context()`</td>
            <td>The disp_path is the only path that can be changed during a request. This function will do so.</td>
        </tr>
        <tr>
            <td>`set_req_body(binary(),context()) -> context()`</td>
            <td>Replace the incoming request body with this for the rest of the processing.</td>
        </tr>
        <tr>
            <td>`set_resp_body(binary(),context()) -> context()`</td>
            <td>Set the outgoing response body to this value.</td>
        </tr>
        <tr>
            <td>`set_resp_body(streambody(),context()) -> context()`</td>
            <td>Use this [[streamed body|Streamed Body]] to produce the outgoing response body on demand.</td>
        </tr>
        <tr>
            <td>`set_resp_headers([{binary(),binary()}],context()) -> context()`</td>
            <td>Given a list of two-tuples of {headername,value}, set those outgoing response headers.</td>
        </tr>
        <tr>
            <td>`remove_resp_header(binary(),context()) -> context()`</td>
            <td>Remove the named outgoing response header.</td>
        </tr>
    </tbody>
</table>

