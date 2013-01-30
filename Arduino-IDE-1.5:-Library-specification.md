WARNING

# this document is a **DRAFT**. to be completed...

This specification is a proposal for a new 3rd party library format to be used within Arduino IDE.
This new library format is intended to be used together with an automatic **Library Manager**, that will be implemented in future versions of the Arduino IDE 1.5 series.

# New (multi-platform) libraries

## Layout of folders and files

Let's look directly to an example:

    Servo/
    Servo/library.properties
    Servo/keywords.txt
    Servo/src/
    Servo/src/Servo.h
    Servo/src/Servo.cpp
    Servo/src/arch-avr/
    Servo/src/arch-avr/Servo.cpp
    Servo/src/arch-sam/
    Servo/src/arch-sam/Servo.cpp
    Servo/examples/
    Servo/examples/Sweep/Sweep.ino
    Servo/examples/Pot/Pot.ino
    Servo/extra/
    Servo/extra/Servo_Connectors.pdf

There are a couple of new elements:

1) the most important is a properties file called **library.properties** inside the library root folder. The Arduino IDE looks for this file and if found handles the library as a "New" library. This file also contains a bunch of useful meta-data about the library itself (more on that below).

    Servo/library.properties

2) the library's source code resides inside a **src** folder. 

3) code for specific architectures resides in an optional sub-folder for every architecture the library is going to support. For example:

    Servo/src/... - source code (common to all architectures)
    Servo/src/avr/... - source code (for AVR architecture only)
    Servo/src/sam/... - source code (for ARM architecture only)
    Servo/src/xxxx/... - source code (for an hypothetical xxxx architecture)

4) examples resides in the **examples** folder (the same as for old-style libraries)

    Servo/examples/... - Examples, valid for all architecture

5) an **extra** folder that can be used by the developer to put everything considered useful to be bundled with the library

6) An important rule: **no other** sub-folders or files must be put inside the library root. Any root's sub-folder or file is reserved for future expansion of this specification.

## library.properties file format

This file contains a property list with various meta-data about the library. These data is used by a library management system that will allow to download and install a library (and its dependencies) automatically. There will be a centralized repository where (most of) all the libraries published will reside.

### library properties list

Every field in this file is UTF8 encoded.

**name** - the actual name of the library    
**author** - the author's username     
**email** - the author’s name and email       
**sentence** - a sentence explaining the propose of the library     
**paragraph** - a longer description of the library. The value of **sentence** always will be prepended, so you should start by writing the second sentence here.     
**url** - the URL of the library project, for a person to visit. Can be a github or similar page as well.     
**architectures** - a list of supported architectures (wildcards allowed)       
**version** - version string, numeric only       
**dependencies** - a list of other libraries that are needed by this one, optionally including version numbers      
**core-dependecies** - the core on which this library works on (multiple cores can be specified)      

Example:

    name=WebServer
    author=cmaglie
    email=Cristian Maglie <c.maglie@asdasd.com>
    sentence=A library that makes coding Webserver a breeze.
    paragraph=Supports HTTP1.1 and you can do GET and POST.
    url=http://asdasd.com/
    architectures=avr,sam
    version=1.0
    dependencies=Ethernet (>=1.0)
    core-dependencies=arduino (>=1.5.0)

## IDE behaviour

When the user chooses a board the IDE automatically selects the correct library implementation for the board's architecture. If there isn't such implementation the library will be ignored.

The examples are shown only if the library has an implementation for the currently selected board's architecture.

Library packagers should agree on a common name for every available architecture.

## How libraries are searched in the IDE

Assuming _PACKAGE_ and _PLATFORM_ are the package and platform for the selected board, the IDE will search for libraries inside the following folders (in order of priority):

1. arduino/hardware/_PACKAGE_/_PLATFORM_/libraries
2. arduino/libraries
3. _SKETCHBOOKFOLDER_/libraries 

Note that the libraries in folder 1. are available only when the specific platform and package are selected, while the other libraries are always available even if the currently selected CPU architecture is incompatible.

Since the NEW libraries can explicitly declare on which architecture they run on, the folder 1. is going to be dismissed at some point.

