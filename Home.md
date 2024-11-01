# Open Console connection provider

Another word to describe this feature is "log-in service".

In the Open Console philosophy, a right to access data is not always (and often not only) based on personal identities.  For instance, when a Service wants to show information about a website, it may only require a proof of website ownership without the need to know personal data of the visitor.

Compared to [[OpenID|https://openid.net/specs/openid-connect-core-1_0.html]], there are many additional ways to establish access rights. Besides, it uses mainly RFCs and IANA based field specifications, because they are stricter defined.  OpenID compatible output may be provided in the future.

## Terms

* **ID**, identifier assigned the Open Console data object.  IDs are cryptographically random, and max 128 printable ASCII characters long, a [[Bearer token (RFC6750)|http://tools.ietf.org/html/rfc6750]].  They show the application which created them, and the class of the object.  We MAY implement [[token introspection (RFC7662)|https://datatracker.ietf.org/doc/html/rfc7662]] on those IDs.

* **Account**, one login in Open Console.  Collects personal Identities, memberships of Groups, collected Proofs, own published Services, and established Contracts.

* (Personal) **Identity**, a collection of personal data for the owner of the Account.

* **Group** (Identity), a collection of identities which together maintain organization data. 

* **Provider** (represented by Group), owns one or more Service definitions within Open Console.

* **Application**, is an instance of the (web)service which is operated by the Provider. One service may run in a cloud of servers, which can each separately login as Application.

* **Service**, describes which requirements need to be fulfilled for an Identity to get access to an Application of the Provider

* **Session**, is linking the Application with the Service definition.

* **Contract**, contains the agreement between the Provider and a personal Identity or a group to use a Service.  The Contract lists which information is needed, and states license and other facts typically found in a paper contract.

* **Comply** groups the information which is actually used to apply the Contract: it contains the actual data which is shared with the Application.

* **Grant**, is a token which represents the access to the Application. It captures facts from the Account, personal and optional group Identity, the Contract, and administrative facts like expiration. The Application may wish to refer to the Grant as "user" or "identity" in the OpenID sense.

Only Sessions and Grants (both are temporary) and Contracts (long lasting) are visible: all other IDs stay internal in Open Console.

## The flow

A connection is established via OAuth2, which results in a visitor Session(-ID):

1. In preparation, the Provider logs-in to Open Console, with a nickname and secret key specifically set for one Service which describes the data needs for that Application.  Returned is a Session(-ID), which can be reused for considerable time: you may save it. See [[Application Session]]

2. the Provider has a website which hosts an Application.  That Application contains a "Login via Open Console" button. See [[Login Button]]

3. A click on that login button starts an OAuth2 authentication process for the visitor (user).  The visitor gets redirected to the Open Console "Connect" interface, with the Session (ID) of the Provider's Service. See [[Authorization Request]]

4. When the visitor is not yet logged-in or registered, it needs to take that action.  Once the visitor is logged-in, we know the Account.

5. The provider's Application Session leads to a Service definition.

6. When the Account has no Contact for the Service, it will be asked to create one.  The Contract is assigned to a personal Identity or a group.

7. The Account may have a personal Identity which has a Contract for the Service.  In which case, the active personal Identity is known.

8. The Account might be member of a group Identity, which has a Contract for the Service.  In this case, we have both an active personal and group Identity.

9. Based on the rules of the Contract, Open Console extracts personal and group details into a Grant.  The Grant may contain proofs, for instances about email-address and website ownership.  See the [[Structure of a Grant]].

10. Coming back to the Application, the visitor presents its Grant. The Application may require additional authorization infrastructure, because the Contract offers few features to support this.  See [[Authorization Response]].

11. The Application can ask for details in the Grant: the Contract ID, who uses it (selected personal and group details), etc.  See [[Request Grant]]

12. As long as a Contract between an Account and a Service exists, the Contract's ID will not change: the Provider can use it to related visitor sessions over time.  Provided visitor details, however, may change each time a new Grant is established.



## Technology

  * The visitor is directed around using [[OAuth2 (RFC6749)|https://datatracker.ietf.org/doc/html/rfc6749]]
  * The side-channel messages use [[JSON-LD v1.1|https://www.w3.org/TR/json-ld11/]] for serialization, and [[JWT (RFC7519)|https://datatracker.ietf.org/doc/html/rfc7519]] for signing
  * Messages are transported over a REST interface to the Connect server.
  * Open Console Connect actions run separately from the Open Console Owner website.

## Constants

Examples on all pages show certain constants, which may change over time (as long as Open Console under this fast level of development):

  * `$oc_connect` is either `$oc_connect_live` or `$oc_connect_test` (OAuth2 Authorization Endpoint)
  * `$oc_connect_live` is `https://connect.open-console.eu`, but not yet available
  * `$oc_connect_test` is `https://connect-test.open-console.eu`
  * `$oc_context` is `https://connect.open-console.eu/schema/v001`

Values presented at Application login:
  * `$myowner`, refers to the website where people can enter Open Console.  Can be used for creating links to docs etc,
  * `$myaccess`, endpoint to get a new Grant (OAuth2 Token Endpoint, access token)
  * `$myrefesh`, endpoint to refresh your Grant content (refresh token)
  * `$myuserinfo`, endpoint to collect the details of a Grant (OpenID-like)

## Index of REST commands offered by the Connect server(s)

  * [[/application/login|https://github.com/Skrodon/open-console-connect/wiki/Provider-Session#logging-in-for-the-application]]
  * [[/application/logout|https://github.com/Skrodon/open-console-connect/wiki/Provider-Session#log-out-for-the-application]]
  * [[/grant/userinfo|https://github.com/Skrodon/open-console-connect/wiki/Request-Grant#get-the-information-about-a-grant]]