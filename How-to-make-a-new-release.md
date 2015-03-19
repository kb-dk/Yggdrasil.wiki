Determining the new version variable number use the `<major>.<minor>.<patch>`format:

1. `Major` version when you make large changes like implementing Restore,

2. `Minor` version when you make minor changes like adding more state messages, new metadata transformations etc., and

3. `Pathc` version when you make backwards-compatible bug fixes.

(Proposals for a more formal definition of our versioning are welcome, so far Semantic Versioning, semver.org, has been considered.)

Update the version variable in pom.xml by with the new version number and by removing the “-SNAPSHOT” postfix. 

Tag the code using the new version number (e.g. Yggdrasil-v1.1.3 or Yggdrasil-v1.1.3-rc.2) and commit and push the change to the Yggdrasil GitHub repository.

Produce the new package using Maven by running “mvn clean package”

Go to the Yggdrasil GitHub page and click on the releases link.

Click on the “Draft a new release” button.
* Specify the newly created tag
* Add a release title
* Describe the release
* Drag and drop the zip and gzip packages produced when running Maven
* Check the “This is a pre-release” checkbox if the release is not ready for production
* Click the “Publish release” button

Reset Yggdrasil to being a development version by again adding the “-SNAPSHOT” predicate to the version variable in pom.xml. 

Commit and push the change to the Yggdrasil GitHub repository.

