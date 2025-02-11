# Contract

Usually, the Contract will be established when the visitor clicks on a "Login via Open Console" button on the website of the Application for the first time.  The visitor gets directed to a "Create Contract" page, which shows a smart form to be filled-in and signed.

The contract form is created based on the "Service Description". To Be Designed.

# Create a Grant

Once an interactive visitor requires access to a certain Application, it gets to a process which decides whether the needs maintenance (next section).  When the Contract is valid, it will take the Account, personal Identity, and group Identity and merges selected facts into a Grant structure.  This happens before the visitor is redirected back to the Application.

How the data is transformed into a Grant is To Be Designed.

# Contract Maintenance

A Grant structure is the result of Service rules applied to the current Account and Contract information.  This means that a Grant may change over time, while the contract stays valid.  Also, the Service rules may change.

When the Contract is needed to produce a new Grant, it is checked whether things have changed.  There are many facts which may require a reconfirmation of the Contract:

  * when the structure of the Service has a new version (the Application has changed its rules), which need human intervention.

    For instance, the "Terms and Conditions" have changed or the Service requires an additional piece of information.

  * when the supplied account data is not available anymore: proof expired, email-address withdrawn, etc.

  * when the contract expired: payment required, etc.

# The Grant content

The highest level of Grant looks like below.  It can be wrapped into a large JSON document, and will probably be signed via JWT.
```
  {
    'id': 'WDJ@OI@JOJiqjodihohOhoh', # may change over time (is comply id)
    'expires': $expires,
    'contract': {
        'id': 'xyz:C:WDJ@OI@JOJWqjqljdoiqjodihohOhoh', # never changes
        'signed_on': '2022-12-21T15:34:12Z',
    },
    'account': {            # Optional: selected facts of the Account
       'created': '2022-12-21T15:34:12Z',
       'oc_instance': '001'
    },
    'person': {             # Optional: selected facts of a personal Identity
       'name': 'John Doe',
       'email': 'joe@example.com'
    },
    'group': {              # Optional: selected facts of a Group identity
    },
    'assets': {             # Optional: the selected assets for the service
        'emailaddrs': [ 'joe@doe.org' ],
        'websites': [ 'https://www.doe.org' ],
    },
    'proofs': [ ... ]
  }
```

The `proofs` ARRAY contains proofs for the selected facts, as far as required by the Service specification.  Proofs look like this:
```
  { 'asset': 'emailaddr',
    'algorithm': 'email',
    'score': 50,
    'name': 'joe@doe.com',
    'created': '2024-08-04T12:23:34Z',
    'expires': '2024-08-04T12:23:34Z',
  }
```

  * A `score` of `0` means: "not proven".  A higher `quality` means more trust.
  * The `algorithms` will be explained elsewhere in this wiki.
  * The `proofs` will only contain proofs for values which are included in the `person`, `group`, and `assets` structures.
  * The structures will not show any ID, except the contract ID.