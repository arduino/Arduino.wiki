This repository contains a number of automated tests, that can be used after making to changes to verify that nothing has broken or been changed in unforseen ways.

These tests live in the `app/tests` directory and use the Junit test framework (version 4). Some tests are silent and just test some java code, while other tests actually start the Arduino IDE, opening up a window and manipulating it (using the "fest" library). When running these tests (i.e. when running *all* tests), you should probably leave your computer alone while te tests run, to prevent accidentally influencing the tests.

*Note*: Tests that manipulate the GUI do not seem to work on all systems reliably. In particular, it seems that Java 11, GUI scaling and multiple monitors might be causing problems in some cases (see these bug reports for assertj, a more recent fork of fest: [1](https://github.com/joel-costigliola/assertj-swing/issues/160), [2](https://github.com/joel-costigliola/assertj-swing/issues/158), [3](https://github.com/joel-costigliola/assertj-swing/issues/229)).

### Commandline using ant

From the commandline, `ant` can be used for running tests, just like building. For this, go into the `build` directory and run the `test` target:

    build$ ant test

It is not currently possible to run a subset of tests from the commandline.

### From a Java IDE

Some java IDEs (e.g. Eclipse, Netbeans) integrate support for junit, the test framework. They should allow running (single) tests from within the IDE evironment.