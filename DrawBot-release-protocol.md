## Release a new version.

* run extractors to update auto generated parts of DrawBot:
  * `scripting/generateDrawBotInit.py` to update the init.py
  * `scripting/imageObjectCodeExtractor.py` to update the context/tools/imageObject.py
* Update CHANGELOG.md
* Touch version number
* Create a tag, this will start a github action which builds the app and create a release draft.


## Documentation

* The docs on read the docs are updated on `stable` releases: any tagged releases, [read on RTFD](https://docs.readthedocs.io/en/stable/versions.html). 

## DrawBot RoboFont extension

* update the [DrawBot RoboFont extension](https://github.com/typemytype/drawbotrobofontextension)