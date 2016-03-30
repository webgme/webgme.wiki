This is the main wiki page for [webgme](https://webgme.org).

## Deployment
For dependencies and how to get started see [main read-me](https://github.com/webgme/webgme#getting-started). For an example of a more advanced usage [webgme.org](https://github.com/webgme/webgme.org) is the repository used to host https://webgme.org.

## Introductions
See the right hand side menu.

## Example Domains
- [SysML](https://github.com/webgme/sysml)
- [Formula](https://github.com/webgme/formula)
- [Power](https://github.com/webgme/power)
- [Petri Net](https://github.com/webgme/petri-net)
- [Premonition/Genomics-pipelines](https://github.com/webgme/premonition)
- [Logic Gates](https://github.com/webgme/logic-gates)
- [Business Process Modeling](https://github.com/webgme/business-process-modeling)

These repositories can be checked out/cloned and be run independently. They all have webgme as a dependency and use [webgme-cli](https://github.com/webgme/webgme-cli) tool to install and share resources.

If you already have a repository setup (by using webgme-cli) and would like to grab, say the [Export2FORMULA](https://github.com/webgme/formula/tree/master/src/plugins/Export2FORMULA) plugin from [Formula](https://github.com/webgme/formula), simply run `webgme add plugin Export2FORMULA webgme/formula` inside your repository. (This will point to the master branch of formula - however you can manually set the branch in `package.json` to point to e.g. `published` as long as the same plugin exists there.)