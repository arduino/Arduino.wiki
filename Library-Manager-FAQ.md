### How is the library list generated?

From a list of public git repos, a job (a small program that runs regularly) fetches every tag, verifies library files and push the updated [list](http://downloads.arduino.cc/libraries/library_index.json) onto the Arduino download server.
Only valid libraries and their tags are published. A library is **not valid** when:
* it's not in [1.5 format](https://github.com/arduino/Arduino/wiki/Arduino-IDE-1.5:-Library-specification) and in particular it misses a [library.properties](https://github.com/arduino/Arduino/wiki/Arduino-IDE-1.5:-Library-specification#library-metadata) file(1.5 format folder layout is not required)
* its version number is not [semver compliant](http://semver.org/)
* it contains `.exe` files
* it contains a `.development` file
* our antivirus finds infected files

**The job runs every hour. If a new library has been released, you can expect it to be listed within the hour**.

### How can I add my library to Library Manager?

* Your library repository must be hosted on GitHub
* Ensure your library is complaint with [1.5 format](https://github.com/arduino/Arduino/wiki/Arduino-IDE-1.5:-Library-specification)(1.5 format folder layout is not required)
* Tag it and push the tag, or create a release with github "releases"
* Open an issue on [Arduino's github](https://github.com/arduino/Arduino/issues), specifying the git repo (or github url) from where to download your library

### How can I publish a new release once my library is in the list?

Ensure you've changed version in your `library.properties`. Then tag your library once more and push the new tag, or create a new release with github "releases".
Our job will eventually fetch and publish your new release.

### Sorry, I did something wrong! How can I change or unpublish an already published library?

In order to change contents of an already published library version, you can recreate its related tag (or github "release").

In order to **un**publish a library version, delete its related tag/release and wait until Sunday night: at Sundays, deleted library versions are removed by the list.

### How can I delete a library?

Open your sketchbook "libraries" folder with your OS file explorer (win: explorer, mac: finder, linux: nautilus, kfiles...) and delete the folder containing your library.

##### Rationale

No, we don't have a delete button. Libraries managed by the Library Manager are mixed with those you've manually installed, maybe libraries you've written: making a mistake and deleting the wrong library is too easy. That's why trash bins exist. Since the IDE has no knowledge of your trash bin, we didn't implement a "delete" button.

## Limitations

### Is my git repo ok?

Your repo is ok if its root folder contains file `library.properties` and the rest of the library source code. If your library is stored into a subfolder, your repo it's not ok and we can't include your library in the list.

### Can I add my own url with my own library list?

At the moment, the IDE handles one URL only, and that's written into the code (dev jargon: it's hardcoded). This is a known limitation.
However, if you know your way through the code, you can change that URL with another one.

### When I install a library that I know depends on another library, will this other library be installed as well?

No, at the moment library dependencies are ignored. Current Library Manager aims at simplifying your life when dealing with installing a single library. If a library depends on another one, you'll have to install both.

### Can I install multiple versions of one library and use the proper one in my sketches?

Library Manager installs libraries into your sketchbook "libraries" folder. Since you cannot create two folders with the same name, we can't install two versions of the same library. However, you can switch between library versions, by selecting the appropriate one from the version dropdown that pops up on Library Manager when more than one version is available.