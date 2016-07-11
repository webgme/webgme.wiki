## Blob Client
File-like objects/artifacts (which are neither a meta archetype model, nor an instance model) are stored separately from the WebGME meta-models and models. An example of such an artifact would be a resource file that is associated with a model (e.g., data for an instance model, or a generated artifact from analyzing a model). 

One reason for treating these objects differently is that they do not conform to the data model, and they might not be well-suited for storage in a database (the Blob is suited to handle binary objects of any size and structure).

### Implementation

The WebGME implementation of the [BlobClient](https://editor.webgme.org/docs/source/BlobClient.html) module is a wrapper around the REST API. It allows WebGME UI users to manually upload artifacts as a property of a model, or to download an artifact from a model. It also provides users with the ability to programmatically save artifacts to a model (using a Plugin, for example), or conversely to read artifacts that are already associated with a model (e.g., using a Plugin or a Decorator).

The source code and documentation for the WebGME BlobClient implementation is [here](https://github.com/webgme/webgme/tree/master/src/common/blob).

### Usage
An example for storing a file-like object (a JSON string) to the Blob can be found in the [Plugin tutorial around the 34 min mark](https://www.youtube.com/watch?v=Ri4IC_u-TO4&list=PLhvSjgKmeyjhp4_hnf-xPdCgES56dnMJb&index=4). Curious developers can also look at the [example code](https://github.com/webgme/tutorials/blob/master/_session2_plugin/FSM/src/plugins/FSMCodeGenerator/FSMCodeGenerator.js), which is covered in the tutorial video on Youtube beginning at the [34-minute mark](https://youtu.be/Ri4IC_u-TO4?list=PLhvSjgKmeyjhp4_hnf-xPdCgES56dnMJb&t=2041).

When writing a Plugin for analyzing and interacting with a WebGME model, the BlobClient is available within the Plugin by default, by inheritance from the [PluginBase](https://github.com/webgme/webgme/tree/master/src/plugin). Below is a snippet from the FSM Plugin tutorial, which saves a JSON string to the Blob and returns a hash to the Plugin, which is subsequently added to a `complex` Blob artifact:

```
.then(function (dataModel) {
    var dataModelStr = JSON.stringify(dataModel, null, 4);
    self.dataModel = dataModel;

    self.logger.info('Extracted dataModel', dataModelStr);

    return self.blobClient.putFile('dataModel.json', dataModelStr);
})
.then(function (jsonFileHash) {
    var programJS;
    self.logger.info('dataModel.json available with blobHash', jsonFileHash);
    // Add link from result to this file.
    self.result.addArtifact(jsonFileHash);

    // Create a complex artifact, with links to multiple files.
    artifact = self.blobClient.createArtifact('simulator');

    programJS = ejs.render(programJsTemplate, self.dataModel).replace(new RegExp('&quot;', 'g'), '"');
    self.logger.info('program.js', programJS);

    return artifact.addFilesAsSoftLinks({
        'program.js': programJS,
        'index.html': indexHtmlContent
    });
})
```
