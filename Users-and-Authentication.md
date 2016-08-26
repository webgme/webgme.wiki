## Authentication
WebGME uses [JSON WebTokens](https://jwt.io/) for authentication and an asymmetric RSA256 schema for generating (private key) and validating (public key) tokens. When enabling authentication it is important that the default keys are not used (they are checked into the webgme repository and thus public). See [gme-config](https://github.com/webgme/webgme/tree/master/config#authentication) for all options.

## Users
With authentication enabled the [user management/profile-page](https://github.com/webgme/user-management-page) is accessible at `<host>/profile/`.

Any initial site-admin must be added using the usermanagement bin script available at `npm run users`.

For a thorough walk-through of how to set up authentication see [session6 in the tutorial repository](https://github.com/webgme/tutorials/tree/master/_session6_auth).