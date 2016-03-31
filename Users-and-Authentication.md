## Authentication
WebGME uses [JSON WebTokens](https://jwt.io/) for authentication and an asymmetric RSA256 schema for generating (private key) and validating (public key) tokens. When enabling authentication it is important that the default keys are not used (they are checked into the webgme repository and thus public). See [gme-config](https://github.com/webgme/webgme/tree/master/config#authentication) for all options.

## Users
Currently there is no UI interface for generating or authorizing new users. The two options are using the bin script on the server `npm run users -- --help` or the REST API under `<host>/api/users` (documented at `<host>/developer/api`).