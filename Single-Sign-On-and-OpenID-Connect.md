Autocaliweb supports arbitrary SSO providers through OpenID Connect.  
Below are set up guides for common services. Feel free to contribute!

Note that you can log into an existing user's account through OIDC if the usernames match. Just make sure their emails also match, otherwise Autocaliweb will crash.

## Authelia

[Authelia](https://authelia.com) is a simple yaml-based OIDC provider.  
This guide assumes it is already set up and configured for OIDC use.

In your `configuration.yaml`, add a new client like:
```yaml
# authelia configuration.yaml
identity_providers:
  oidc:
    # ...
    clients:
      - id: autocaliweb
        description: Autocaliweb
        secret: <the-secret-digest>
        public: false
        authorization_policy: one_factor # if you want to require 2FA, set this to `two_factor`
        redirect_uris:
          - "https://<your-autocaliweb-domain>/login/generic/authorized"
        scopes:
          - openid
          - profile
          - email
        userinfo_signed_response_alg: none
```

For simplicity, we use `autocaliweb` as the Client ID but if you prefer, you can use a randomized string.  
Replace `<your-autocaliweb-domain>` with the domain you use to access autocaliweb. HTTPS is required.  
Now, generate a secret using

```shell
authelia crypto hash generate pbkdf2 --variant sha512 --random --random.length 72 --random.charset rfc3986
```
(prefix the command with `docker run --rm authelia/authelia:latest` if deploying with Docker)

This will return a random password and a digest. Use the digest as the secret set in the configuration file.  
In Autocaliweb, set 

![image](https://github.com/user-attachments/assets/da179897-b05a-4c46-9821-8de6f82e216d)

Replace `<the-unencrypted-secret>` with the random password generated earlier and `<your-authelia-domain>` with the domain used to access Authelia. Again, HTTPS is required.
