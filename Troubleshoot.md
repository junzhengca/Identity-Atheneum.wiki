### I keep getting redirected back to login page after successful login.

You most likely don't have Redis setup properly, make sure Redis is running, and I.A. have the proper configuration for it.

### I am getting `ERR_CONNECTION_REFUSED` after successful login.

If you have your application installed under the same domain as I.A., make sure when you are registering, do NOT include the domain name in your assertion endpoint.

For example, you have I.A. installed at `https://example.com` and IFCAT installed at `https://example.com/ifcat`. Then the assertion endpoint for IFCAT should be `/ifcat/login` instead of `https://example.com/ifcat/login`.

The exact cause of this is still unknown, I am investigating.