Close to all logins will be followed by collecting the Grant details.

# Get the information about a Grant

The request will be
```
  GET /grant/get&id=$grant
  Host: $oc_connect
  Authentication: Bearer $service_token
```

The response contains a [[Grant specification|https://github.com/Skrodon/open-console-connect/wiki/Structure-of-a-Grant#the-grant-content]]
```
  HTTP/1.1 200 OK
  Content-Type: application/ld+json

  { '@context': $oc_context,
    '@type': 'Grant',
    '@id': 'WDJ@OI@JOJiqjodihohOhoh', # expires after some time
    'expires': $expires,
    'service':  { ... },
    'account':  { ... },
    'person':   { ... },
    'group':    { ... },
    'contract': { ... },
    'proofs': [ ... ]
  }