Autocaliweb supports arbitrary SSO providers through OpenID Connect.  
Below are set up guides for common services. Feel free to contribute!

Note that you can log into an existing user's account through OIDC if the usernames match. Just make sure their emails also match, otherwise Autocaliweb will crash.

To enable OIDC login in Autocaliweb:
1. Navigate to **Settings** → **Configuration** → **Edit Basic Configuration** → **Feature Configuration**
2. In the **Login Type** dropdown, select `Use OAuth`.
3. Scroll down to **Generic** Fill out the config.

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

---

## Libre Workspace

[Libre Workspace](https://libre-workspace.org) is a self-hosted and modular alternative to MS 365 and Google Workspace it also includes an own OIDC Provider.

This Guide assumes that you already have an Libre Workspace server setup.

At first we create an new OIDC client in the Libre Workspace portal using:

![image](https://github.com/user-attachments/assets/a39727aa-359e-4d6c-b896-82332efbdb76)

Copy the client ID and Secret values.

Now we configure the OIDC Provider in Autocaliweb with these values:

```
generic OAuth Client Id: <Client ID>
generic OAuth Client Secret: <Client Secret>
generic OAuth scope: openid profile email admin
generic OAuth Metadata URL: https://<your-portal-domain>/openid/.well-known/openid-configuration
Use Manual URLs: []
generic OAuth Username mapper: preferred_username
generic OAuth Email mapper: email
generic OAuth Login Button: (Libre Workspace or your own custom name)
```

You can also find the metadata url on the overview page for OIDC clients in your Libre Workspace Portal if you want to copy/paste that value. replace the `<Client ID>` and `<Client Secret>` with the values for the specific OIDC Client that are shown in the Libre Workspace Portal.

---

## Pocket ID

[Pocket ID](https://pocket-id.org) is a simple OIDC provider that allows you to sign into your services using passkeys - no passwords required!

This guide assumes that you already have a Pocket ID instance (with valid TLS) running.

In your Pocket ID admin account, create a new OIDC client:

![image](https://github.com/user-attachments/assets/d12e9bf4-ce8e-4d0c-afcb-4cd6846a6500)

Use the following format for the callback URL:

![image](https://github.com/user-attachments/assets/ed47821b-726f-4013-a975-05959da01df9)

After creation, copy the `Client ID`, `Client secret` and `OIDC Discovery URL`.

In Autocaliweb, configure the OIDC Provider as follows:

```
generic OAuth Client Id: <Client ID>
generic OAuth Client Secret: <Client Secret>
generic OAuth scope: openid profile email
generic OAuth Metadata URL: <Pocketid OIDC Discovery URL>
Use Manual URLs: []
generic OAuth Username mapper: preferred_username
generic OAuth Email mapper: email
generic OAuth Login Button: Pocket ID
```
Then save the config and sign out. At the login page you'll have the option to sign in with Pocket ID:

![image](https://github.com/user-attachments/assets/4b3c21cd-900d-4e8a-9961-31675c4aaad7)


![image](https://github.com/user-attachments/assets/3ec190de-e9ef-4b73-be56-6d0273f2b735)

## VoidAuth

[VoidAuth](https://voidauth.example.com) is an open-source SSO authentication and user management provider that stands guard in front of your self-hosted applications.

This guide assumes that you already have a VoidAuth instance running.

In VoidAuth OIDC Client Page:

```
Client ID: your-client-id
Auth Method: Client Secret Basic
Client Secret: your-client-secret
Redirect URLs: https://autocaliweb.example.com/login/generic/authorized
```

In Autocaliweb, configure the OIDC Provider as follows:

```
generic OAuth Client Id: your-client-id
generic OAuth Client Secret: your-client-secret
generic OAuth scope: openid profile email
generic OAuth Metadata URL: Copy from OIDC Info in VoidAuth (Well-Known Endpoint)
generic OAuth Username mapper: preferred_username
generic OAuth Email mapper: email
generic OAuth Login Button: VoidAuth
```

Then save the config and sign out. At the login page you'll have the option to sign in with VoidAuth.
