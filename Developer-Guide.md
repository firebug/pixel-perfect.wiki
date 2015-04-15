Pixel Perfect is an open source project and we are open for patches. If you find an issue, or want a new feature, create a new report in our [issue tracker](https://github.com/firebug/pixel-perfect/issues).

## Hack on Pixel Perfect
Read following instructions describing how to contribute to the project.

1. Install JPM: `npm install jpm -g` (read more about [installing jpm](https://developer.mozilla.org/en-US/Add-ons/SDK/Tools/jpm#Installation))
2. Get Pixel Perfect source: `git clone https://github.com/firebug/pixel-perfect.git`
3. Install required NPM modules: `npm install`
4. Make changes in the source code
5. Run `jpm run -b nightly` in the source directory (learn more about [jpm commands](https://developer.mozilla.org/en-US/Add-ons/SDK/Tools/jpm#Command_reference))
6. Send a pull request (read about [using pull requests](https://help.github.com/articles/using-pull-requests/))


## Build XPI
Building the final XPI package is done through JPM.

`jpm xpi`

Note that `jpm` is using new _bootstrap.js_ file that is only compatible with Firefox 38+. If you want to support Firefox 37 you need to download previous version of the _bootstrap.js_ from [jpm core](https://github.com/erikvold/jpm-core). You need to check out tag [0.0.5](https://github.com/erikvold/jpm-core/releases/tag/0.0.5) to get the right version.

## Repository Structure
Structure of the extension follows Jetpack standards.

* **data** HTML pages
* **chrome** Stylesheets, localization files
* **lib** Javascript files.
* **test** Test files

## Testing [![Build Status](https://api.travis-ci.org/firebug/pixel-perfect.png)](https://travis-ci.org/firebug/pixel-perfect)
Pixel Perfect is integrated with [Travis](https://travis-ci.org/firebug/pixel-perfect) (hosted continuous integration service).

In order to run all Pixel Perfect test locally on your machine, type the following command in the source directory:

`jpm test`

Learn [more](https://developer.mozilla.org/en-US/Add-ons/SDK/Tools/jpm#jpm_test) about this command.

All tests are located within [test](https://github.com/firebug/pixel-perfect/tree/master/test) directory.

## Translations
Pixel Perfect translations are maintained on BabelZilla.org. If you want to became a translator create an account on the site and join the Pixel Perfect team! You can also read [forum](http://www.babelzilla.org/forum/index.php?showtopic=7646&b=1&st=0&p=0&#entry0) dedicated to Pixel Perfect. If you see an issue with existing translations create a [report](https://github.com/firebug/pixel-perfect/issues).

## Contact Us
There are several ways how you can reach folks behind this extension

* [Newsgroups](https://groups.google.com/forum/#!forum/firebug) We are using the same group as for Firebug.
* [Issue List](https://github.com/firebug/pixel-perfect/issues) Just file a bug (or request for feature) report directly.
* [Online Chat](https://gitter.im/firebug/pixel-perfect?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge) Join the Pixel Perfect room [![Join the chat at https://gitter.im/firebug/pixel-perfect](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/firebug/pixel-perfect?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)

## License
Pixel Perfect is based on [BSD License](https://github.com/firebug/pixel-perfect/blob/master/license.txt).
