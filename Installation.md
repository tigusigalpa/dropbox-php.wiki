# Installation

This guide will walk you through the process of installing the `dropbox-php` library. The recommended method of installation is through Composer.

## Requirements

Before you begin, make sure your development environment meets the following requirements:

*   PHP 8.1 or higher
*   [Composer](https://getcomposer.org/)
*   [Guzzle HTTP client](https://github.com/guzzle/guzzle) 7.0+
*   (Optional) Laravel 8.0+ for integration

## Composer Installation

To add the `dropbox-php` library as a dependency to your project, run the following command in your project's root directory:

```shell
composer require tigusigalpa/dropbox-php
```

This command will download the library and its dependencies, and it will also configure the autoloader for you.

## Laravel Integration

If you are using the Laravel framework, the library provides a service provider for seamless integration.

### Publish Configuration

To customize the library's configuration, you can publish the configuration file using the following Artisan command:

```shell
php artisan vendor:publish --tag=dropbox-config
```

This will create a `config/dropbox.php` file in your project, which allows you to configure your Dropbox app credentials.

## Next Steps

Once the library is installed, you are ready to configure it. Please proceed to the **[Configuration](https://github.com/tigusigalpa/dropbox-php/wiki/Configuration)** page for detailed instructions on how to set up your access token and other options.
