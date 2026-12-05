# Silverstripe flush module
[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-flush.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-flush)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-flush/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-flush/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-flush/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-flush?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/flush/version)](https://packagist.org/packages/sunnysideup/flush)
[![License](https://poser.pugx.org/sunnysideup/flush/license)](https://packagist.org/packages/sunnysideup/flush)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/flush/d/monthly)](https://packagist.org/packages/sunnysideup/flush)


## TL;DR

### what does it do?

Sends a message directly to the command line / screen akin to `DB::alteration_message`.

### how to use it?
```php
use Sunnysideup\Flush\FlushNow;
class MyClass
{
    use FlushNow;
    
    protected function doSomething()
    {
        self::flushNowLine();
        self::flushNow('I did it', 'created');
        self::flushNowLine();
    }

}

```

and then you can also do: 

```php

use MyClass;

class AnotherClass
{    
    protected function doSomething()
    {
        MyClass::flushNow('I did it', 'created');
    }

}
```

_note that we make use of FlushNow Trait added to MyClass_

Type options are:
 -  created  
 -  good  
 -  changed  
 -  info  
 -  obsolete  
 -  repaired  
 -  deleted  
 -  error  
 -  bad  
 -  heading  


## Requirements



See [composer.json](composer.json) for details


### Suggested Modules



See [composer.json](composer.json) for details


## Installation


```
composer require sunnysideup/flush
```

### Configuration



In the `_config` folder you will find the `flush.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

  1. copy these `flush.yml.example` files into your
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
