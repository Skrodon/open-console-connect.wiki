Close to all logins will be followed by collecting the Grant details.

# Get the information about a Grant: userinfo

The commonly used term for the data which is exchanged between the Application and the Authentication server is `userinfo`, so this name is used here.  However, with Open Console, the Grant contains much more information than only some personal user data.

The request will be
```
  GET /grant/userinfo&grant=$mygrant
  Host: $oc_connect
  Authentication: Bearer $bearer
```

The `$bearer` originates from your application instance login reply: `session/bearer` (some token containing `:T:`)

The response contains a [[Grant specification|https://github.com/Skrodon/open-console-connect/wiki/Structure-of-a-Grant#the-grant-content]]
```
  HTTP/1.1 200 OK
  Content-Type: application/ld+json

  { '@context': $oc_context,
    '@type': 'Grant',
    '@id': $mygrant,
    'expires': $expires,
    'service':  { ... },
    'account':  { ... },
    'person':   { ... },
    'group':    { ... },
    'contract': { ... },
    'proofs': [ { ... }, ... ]
  }