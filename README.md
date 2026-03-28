## OAuth 2.0 Security Reflection

### CSRF and the `state` Parameter

A CSRF attack in OAuth basically happens when a user gets tricked into logging in, but it’s not actually _their_ account being used. For example, an attacker could start a login process with GitHub and then send that login link to someone else. If the person clicks it while already logged into GitHub, the app might end up linking the attacker’s account instead of the user’s. So now the user is unknowingly signed in as the attacker.

The `state` parameter fixes this by acting like a unique ID for that specific login request. The app sends it out with the request and expects to get the same value back. If the values don’t match, the app knows something is off and blocks it. Basically, it makes sure the login response matches the exact request the user actually started.

---

### Redirect URI Attacks

A redirect URI attack happens when the app doesn’t strictly control where the OAuth provider is allowed to send users back to. If the app only checks something like the main domain (for example, allowing anything under `example.com`), an attacker could create a fake page like `example.com/malicious`.

During login, the attacker could manipulate things so the authorization code gets sent to that malicious page instead of the real app. Since the domain looks valid, the system allows it. Once the code is there, the attacker can grab it and exchange it for an access token, which basically gives them control over the user’s account.

This is why apps should only allow exact, pre-approved redirect URIs instead of anything loosely matching a domain.

---

### User Experience vs. Security

Using OAuth (like “Login with Google”) makes things way easier for users because they don’t have to create or remember another password. That’s a big plus for user experience.

But the downside is that it adds more responsibility on the developer side. Now you have to correctly handle tokens, secure redirects, and protect against different types of attacks. If anything is misconfigured, it can create serious security issues.

So the trade-off is convenience vs. complexity. OAuth makes things smoother for users, but it requires developers to be more careful and follow best practices to keep everything secure.
