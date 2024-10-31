Templates for a nice "Login via Open Console" button.

# Bootstrap 5

In your HTML:
```
  #XXX untested
  #XXX Example on https://developers.google.com/identity/sign-in/web/build-button
  <input class="btn btn-primary" type="button" value="Login via Open Console"
    onClick="window.location='[% $new_grant %]?response_type=code&state=[% $your_secret %]&client_id=[% $bearer %]'">
```

Parameter `$new_grant` is taken from the login answer: the url in `connect/new_grant`.  The `$bearer` is also taken from your application login session: the value of `session/bearer`.

The `state` value is a security measure, as advised by the OAuth2 spec: you should use a random value to fight replay attempts.  Relate that value to the cookie of the user of your application website, and check it when the user comes back to you via the Open Console authentication.