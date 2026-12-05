# Silverstripe error log made easy module
[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-error-log-made-easy.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-error-log-made-easy)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-error-log-made-easy/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-error-log-made-easy/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-error-log-made-easy/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-error-log-made-easy?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/error-log-made-easy/version)](https://packagist.org/packages/sunnysideup/error-log-made-easy)
[![License](https://poser.pugx.org/sunnysideup/error-log-made-easy/license)](https://packagist.org/packages/sunnysideup/error-log-made-easy)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/error-log-made-easy/d/monthly)](https://packagist.org/packages/sunnysideup/error-log-made-easy)


## TL;DR

### install as per usual - and then ....

Please set the following variables in you .env file and you are done!

```env
# from email for error logging
SS_ERROR_LOG_MADE_EASY_FROM_EMAIL="x@y.z"

# to email for error logging
SS_ERROR_LOG_MADE_EASY_TO_EMAIL="a@b.c"
```


### alternatively, you can also set the following in your .env file:
```env
SS_ERROR_LOG="error.log"
```


## Requirements



See [composer.json](composer.json) for details


### Suggested Modules



See [composer.json](composer.json) for details


## Installation


```
composer require sunnysideup/error-log-made-easy
```

### Configuration



In the `_config` folder you will find the `error-log-made-easy.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

  1. copy these `error-log-made-easy.yml.example` files into your
`app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
  2. remove the .example extension,
  3. delete the lines you do not care about, and
  4. adjust the configurations that you would like to use.


## Contributing



We welcome any contributions. See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance



You can pay us to create an improved / adapted version of this module for your own projects.  Please contact us if you like to find out more: [www.sunnysideup.co.nz](http://www.sunnysideup.co.nz).  For exmaple, we can write tests for this module.  

## Author



Sunny Side Up Ltd.


## Care to see more modules?

To find other modules, please visit [ssmods.com](http://ssmods.com/).
