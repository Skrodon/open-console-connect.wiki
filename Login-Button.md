Templates for a nice "Login via Open Console" button.

# Bootstrap 5

In your HTML:
```
  #XXX untested
  #XXX Example on https://developers.google.com/identity/sign-in/web/build-button
  <input class="btn btn-primary" type="button" value="Login via Open Console"
    onClick="window.location='[% $myowner %]&response_type=code&state=[% $yourcode %]&client_id=[% $service_session %]'">
```

The `$myowner` and `$service_session` are to be taken from the application login.