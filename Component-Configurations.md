TODO: This is currently just a plan

Customizing individual components differs from the regular WebGME configuration in two ways:

- It does not alter the behavior of the server.
- Different users on the same deployment can have different settings.

### Configuring a components using the WebGME configuration
Each configurable component is associated with a [non-hyphenate GUID](https://www.guidgenerator.com/online-guid-generator.aspx), e.g. `06f46081a5b94517a30b5b3a3360f8cc`. To configure the default behavior* of component, add its GUID to the webgme config by augmenting the components field, `config.components[GUID] = { ... }`, and specify the settings that should be overwritten.









