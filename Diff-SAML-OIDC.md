OpenID Connect (OIDC) and Security Assertion Markup Language (SAML) are both authentication protocols that allow identity providers (IdP) to implement user validation and access control. Each defines its own mechanism to maintain virtual identities of verified users, which are then used to grant or reject access to protected applications.

What are OIDC and SAML?
An IdP maintains a database of user identity information. A service provider (SP) relies on this information to authenticate a user, sometimes only once for multiple applications (single sign-on). Both OIDC and SAML are standards that define just how this information is to flow between these two parties. The end goal for both is the same: user authentication. But the underlying methodology to achieve the goal is different.

What Does Authentication Mean?
Authentication is a process by which the identity of a user, or a process, can be validated. This is usually done to restrict access to protected applications and/or resources.

**SAML**
SAML 2.0, which is the current version of the standard, has been around since 2005. It uses XML to format identity information. XML is an established information-formatting standard which encodes documents, such that they are easily understandable by both humans and computers. For transferring or receiving XML-encoded information, it uses basic SOAP or HTTP requests. The service requesting identity information is defined by the SAML contract, as a service provider (SP). Here’s what a typical SAML authentication flow looks like:

Before the SP can talk to the IdP for identity verification, the two parties must first get to know each other better. They do so by exchanging preliminary information, via metadata, which includes details like:

  Public keys (used for encryption)

  Supported encryption algorithms

  Endpoint URLs (where to send SAML messages)

  Supported connection methods, and

  Supported XML attribute formats

Once both the SP and the IdP know these specifics about each other, they reconfigure themselves accordingly.

As a user tries to log in, the SP sends an authentication request to the IdP. This request is known as SAML AuthnRequest.

The IdP checks the user identity, creates an encoded SAML response, known as a SAML assertion, and sends it back to the SP.

The SP parses the SAML assertion XML and, based on the response, either grants or rejects user access to the application.

saml flow


OIDC
A relatively newer, but well-maintained protocol, OIDC is built on top of the OAuth 2.0 framework. OIDC uses JSON-based web tokens (JWT) to structure data. JWT is an industry standard which defines the rules to represent and securely transfer claims between two parties. Think of claims as encrypted, sensitive user data, used to support identity management and verification. For transportation, OIDC uses default HTTPS flows.

OIDC Scopes
OIDC scopes define the claims (the user attributes) that an application can have access to. The IdP maintains a list of acceptable scopes, and an application can choose which to request, depending on its needs. After a user explicitly consents to sharing their details (which includes the scopes), the IdP makes the scopes available to the application.

To better understand how scopes work in a typical OIDC flow, let’s consider a web application that authenticates a user based on their username and password. Post-authentication, it also sends them a sequence of welcome emails.

(Note: OIDC supports a number of different authentication flows. Below is an example of the simplest OIDC flow, known as the implicit flow.)

Just like in SAML, the Relying Party (RP) and the IdP must exchange metadata before they can start communicating. For OIDC, however, the minimum metadata exchange requirements are relatively simpler. Both parties must agree on possible scopes, the IdP must assign a secret and client-ID to the RP, and the RP must share the endpoint it wants to receive codes and/or tokens on.

When a user logs in to the application, the application redirects them to the IdP. It includes the client-ID, along with the requested scopes, which in our case, will be the user’s email address.

The IdP, in turn, redirects the user to the login screen.

Once the user’s identity has been successfully verified, they are prompted to grant the application access to their data (specified by the requested scopes).

If the user grants the access, the scope values are made available to the application via the preconfigured endpoint.

The application can now use the user's email address to send them the welcome sequence.

oidc flow
What’re the Differences Between OIDC and SAML?
Since SAML is an older standard, it is very hard to use it for authenticating modern application types like single-page applications (SPAs) and smartphone applications. It simply wasn’t built for them. Conversely, OIDC is ideal for such apps.

OIDC uses JWTs, which are smaller in size, and require lightweight processing. On the other hand, the XML documents used by SAML are much larger, and relatively difficult to process.

OIDC supports user consent by default. The same can be achieved with SAML, but requires extensive manual development.

Since SAML has been around for much longer, it’s still trusted by a lot of organizations, including government entities. It’s certainly more feature-rich, but OIDC is now starting to catch up.

OIDC is much easier to set up, especially in a consumer-centric environment, where the basic identity features are required.
