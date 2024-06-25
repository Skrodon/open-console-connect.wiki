
# Get a new Grant

The Authorization Request is described in [[OAuth2 RFC6749 section 4.1.1|https://datatracker.ietf.org/doc/html/rfc6749#section-4.1.1]].

This request message contains the following fields.

  * `response_type`. Value MUST be set to "code".
  * `client_id`, use the `$app_session` ID
  * `redirect_uri`: not used, because the Service definition knows where to redirect to
  * `scope`: might be used in the future, to specify sub-Service access
  * `state`: may be used by Application to pass on some data

The endpoint is `$myaccess` from the application login (field `connect.new_grant`)

The request looks like this:
```
  GET $myaccess(path)?response_type=code&client_id=$app_session&state=$yourref HTTP/1.1
  Host: $myaccess(host)
```
A positive response will go to the `$endpoint` URL configured in the Service definition in Open Console.
```
  HTTP/1.1 302 Found
  Location: $endpoint?code=$grant&state=$yourref
```
Relate the received `$grant` with `$yourref`.  Probably, put the `$grant` in the visitor's cookie.

# Refresh a Grant

On any moment, the Application can require the visitor to upgrade its Grant to a newer version.  This will happen when the Grant has expired, but may also happen when the Application expects that the Contract data has changed.
The Authorization Request is described in [[OAuth2 RFC6749 section 4.1.1|https://datatracker.ietf.org/doc/html/rfc6749#section-4.1.1]].
