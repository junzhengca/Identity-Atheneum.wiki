> This guide is only intended for UofT, if you wish to install this software for another institution, do not follow this guide.

## Register Your Server

First follow this URL to register a new Shibboleth SP: http://www.utorauth.utoronto.ca/.

Chances are, you already have one registered, if that is the case, make sure you have access to both X.509 public certificate and private key.

## Configure IA

Goto `config.yml`, and add a new entry under `identity_providers`.

```yaml
  - type: saml
    name: utoronto
    display_name: UofT Web Login
    config:
      callback_url: https://tracademic.utsc.utoronto.ca/Shibboleth.sso/SAML2/POST
      callback_binding: /Shibboleth.sso/SAML2/POST
      entry_point: https://idpz.utorauth.utoronto.ca/idp/profile/SAML2/Redirect/SSO
      identifier_format: urn:oasis:names:tc:SAML:1.1:nameid-format:unspecified
      issuer: https://tracademic.utsc.utoronto.ca/shibboleth
      id_key: urn:oid:1.3.6.1.4.1.15465.3.1.8
      public_cert: keys/ut-certificate.crt
      private_key: keys/ut-mykey.key
      signature_algo: sha256
```

Now do the following:
* Replace `callback_url` with `<your host root>/Shibboleth.sso/SAML2/POST`
* Replace `issuer` with your entity ID, usually it is just `<your host root>/shibboleth`
* Replace `public_cert` and `private_key` with the actual path you stored them in

You should now be good to go.

## Notes

`urn:oid:1.3.6.1.4.1.15465.3.1.8` is the key used for UTORids.