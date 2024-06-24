The Authorization Request is described in [[OAuth2 RFC6749 section 4.1.1|https://datatracker.ietf.org/doc/html/rfc6749#section-4.1.1]].

This request message contains the following fields.

  * `response_type`. Value MUST be set to "code".
  * `client_id`, use the `$service_session` ID
  * `redirect_uri`: not used, because the Service definition knows where to redirect to
  * `scope`: might be used in the future, to specify sub-Services
  * `state`: may be used by Application to pass on some data

The endpoint is `$myowner` from the application login.