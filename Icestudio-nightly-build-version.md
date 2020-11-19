# TODO

# Version notes

Every Nightly build version comes with a version notes, where the more important features are hightlighted

## Version notes files

* **Location**: icestudio/app/views/version.html
* **Images**: icestudio/app/resources/images/version-notes/0.5.1n201120
  * The folder at the end has the name of the release version. Inside that folder all the images references from the version.html file are placed

## Releasing a nightly build version

* The file **version.html** should be renamed to **version-tag.html**, where tag is the version descriptor of the **previous nightly** (e.x 5.1n201120)
* Start a new version.html for the current nightly version
* Add the new tag version in the files:
  * icestudio/package.json, package-lock.json
  * icestudio/app/package.json, package-lock.json

