# Purpose of the Provider Session

Before the Provider's Application can offer the "Login by Open Console" service, it need to authenticate itself.  One of the main reasons to require this dynamic Session, is to hide internal static Open Console identifiers from the nasty outside world.  Internal identifiers will live long, external identifiers live short.

## Logging-in for the Application

The Application of the Provider relates to (one or more) Service definitions in Open Console.  When a Service definition is created, it will create a bearer `$service_token`.  You need to copy this token into the configuration of your Application.

First, send this REST message:

```
  GET /application/login
  Host: $oc_connect
  Authentication: Bearer $service_token
```

Its response will be something like

```
  HTTP/1.1 200 OK
  Content-Type: application/ld+json

  { '@context': $context,         # may differ between _live and _test
    'session': {
       'bearer': $app_session,    # this is important: the Session ID
       'expires': $expires,       # YYYY-mm-DDTHH:MM:SSZ  (always Zulu time)
    },
    'service': {                  # some convenience service information
       'name': 'My AppName in OC'
    },
    'connect': {                  # configuration of Open Console Connect
       'new_grant':     $myaccess,    # absolute URL (access_token_path)
       'refresh_grant': $myrefresh,   # absolute URL (refresh_token_path)
       'userinfo':      $myuserinfo,  # absolute URL (userinfo_path)
       'owner_website': $myowner      # absolute URL
    }
  }
```

The Application can use the `$app_session` (ID) until it `$expires` (datetime in Zulu). Expiration is in the order of 24 hours.
You may establish multiple visitor logins with this single Session, and keep them in your database.

The Provider may create multiple Sessions for the same Service.  For instance, when you run the Application on multiple hosts, each instance should create its own Session.

## Log-out for the Application

When you do not need a Session anymore, you MAY explicitly remove it: when leaked, no-one will be able to use it anymore.
```
  GET /application/logout
  Host: $oc_connect
  Authentication: Bearer $session
```
This leads to a response like
```
  HTTP/1.1 200 OK
  Content-Type: application/ld+json

  { '@context': $context
  }
```
  
