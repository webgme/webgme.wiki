TODO: This is currently just a plan

Customizing individual components differs from the regular WebGME settings in two ways:

- It does not alter the behavior of the server.
- Different users on the same deployment can have different settings.
- Needs to be more flexible since a deployment can bring in components from different sources.

To fit this model each configurable component is associated with a [non-hyphenated GUID](https://www.guidgenerator.com/online-guid-generator.aspx), e.g. `06f46081a5b94517a30b5b3a3360f8cc`.
- To configure the default behavior of component within a deployment, add its GUID to the webgme config by augmenting the components field, `config.components[GUID] = { ... }`, and specify the settings that should be overwritten.
- Whether or not the component supports user specific settings or not, is up to the component. If it does it can either automatically, or through e.g. a configuration dialog, update the `components` field of the user. (If the component supports user specific settings, this has precedence over component setting in the WebGME configuration.)

### How to comply when writing a component?


### Examples











