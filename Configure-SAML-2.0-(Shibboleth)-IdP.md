This article will guide you to configure SAML 2.0 IdP with I.A.
> Shibboleth uses SAML 2.0, it follows the same instruction.

## Prerequisite
* You must have a working I.A. installation.
* You must have a SAML 2.0 IdP setup (or Shibboleth IdP).
* You must be able to register a new SP with IdP.

## Generate X.509 Certificates

You must have an X.509 certificate before you can register your SP with IdP.

If you have `openssl` installed, you can easily generate one using the following command:

```shell
$ openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365
```

This will generate a keypair `key.pem, cert.pem` in current directory.

> samltool.com also provides a key generation service if you don't have `openssl`: https://www.samltool.com/self_signed_certs.php

## Modify I.A. Configuration

Now open I.A. configuration file (config.yml), and add a new entry within `identity_providers`:

```yaml
identity_providers:
  # ...
  - type: saml # Type must be saml
    name: utoronto_weblogin # Give IdP a unique name, can only contain lowercase letters and underscores
    display_name: UofT WebLogin # Display name on login page
    config:
      callback_url: http://localhost:3000/idps/utoronto_weblogin/login # This MUST follow the format of <host_root>/idps/<idp_name>/login
      entry_point: https://idpz.utorauth.utoronto.ca/idp/profile/SAML2/Redirect/SSO # Login entry point for redirect type
      identifier_format: urn:oasis:names:tc:SAML:1.1:nameid-format:unspecified # Usually unspecified will work fine
      id_key: urn:oid:0.9.2342.19200300.100.1.1 # Once SAML IdP POST back with user profile, which field should I.A. use as username? Make sure this field actually exist
      issuer: http://localhost:3000 # Your entity name, usually just your host root
      public_cert: keys/cert.pem # Path to cert.pem
      private_key: keys/key.pem # Path to key.pem
      signature_algo: sha256 # Which algorithm will be used to sign requests, can be sha1, sha256 or sha512
```

Save the file and restart I.A., it should start without any errors.

## Register With Your IdP

**IMPORTANT: Before registering with your IdP, you should make sure you have everything setup for production, which means you shouldn't have http://localhost:3000 as your host root, you should have a proper domain name and SSL setup.**

Now the SP is configured, you have to register it with your IdP. I.A. can generate a metadata file for you so you can register easily.

Simply goto `<host_root>/idps/<idp_name>/metadata` (http://localhost:3000/idps/utoronto_weblogin/metadata) to retrieve the XML file.

It should give you something like the following, make sure it has X.509 certificate, if it doesn't, you configured something wrong.

![](https://www.evernote.com/l/Aq044stt5fhAHLNIw7nhF7xJ4XHCyP_HnrsB/image.png)

Simply submit this file to your IdP. Once it is registered, you should be able to login with the new IdP.