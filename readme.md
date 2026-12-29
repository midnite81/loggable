# Loggable

[![Latest Stable Version](https://poser.pugx.org/midnite81/loggable/version)](https://packagist.org/packages/midnite81/loggable) [![Total Downloads](https://poser.pugx.org/midnite81/loggable/downloads)](https://packagist.org/packages/midnite81/loggable) [![Licence](https://poser.pugx.org/midnite81/loggable/license.svg)](https://packagist.org/packages/midnite81/loggable)

Write messages to dated log files with Monolog and clear old files using a retention period you control.

## Installation

Version 2 requires Carbon `^3.17` and Monolog `^1.24`. Carbon 3 requires PHP 8.1 or later.

```bash
composer require "midnite81/loggable:^2.0"
```

## Write a daily log

Extend [BaseLogger](src/BaseLogger.php) to choose a directory, filename prefix, extension and Monolog channel. Create a writable `logs` directory beside this example before running it.

```php
use Midnite81\Loggable\BaseLogger;

class ImportLogger extends BaseLogger
{
    public function getDirectoryPath(): string
    {
        return __DIR__.'/logs';
    }

    public function getFilePrefix(): string
    {
        return 'imports';
    }

    public function getExtension(): string
    {
        return 'log';
    }

    public function getLoggerName(): string
    {
        return 'imports';
    }
}

$logger = new ImportLogger();
$logger->info('Import complete', ['rows' => 120]);
```

The filename uses the current date. For example, a message written on 15 January 2027 goes to `logs/imports-2027-01-15.log`.

## Clear old logs

Writing a message does not trigger cleanup. Call the following method explicitly, for example from a scheduled maintenance task.

```php
$logger->clearOldLogs();
```

By default, cleanup deletes matching files dated before the start of the day five days ago. Override `getMaxLogDays()` in your logger to change that interval. Reserve the prefix and extension for dated files because cleanup reads the date from each matching filename.

## Upgrading from 1.x

Version 2 drops Carbon 1 and 2 support. Check that your application accepts Carbon 3 and Monolog 1 before upgrading. Existing logger subclasses can keep their method names.
