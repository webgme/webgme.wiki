**Q**: Is there a way to run the plugins from the commandline in webgme? How would I pass the plugin config?

**A**: `node node_modules/webgme/src/bin/run_plugin.js --help` alternatively `npm run plugin -- --help`. The plugin config is passed via `-j, --pluginConfigPath [string]  Path to json file with plugin options that should be overwritten.`