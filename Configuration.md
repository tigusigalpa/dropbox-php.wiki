# Configuration

Properly configuring the `dropbox-php` library is essential for connecting to the Dropbox API. This guide covers the configuration for both standalone PHP projects and Laravel applications.

## Standalone PHP Configuration

For projects that do not use Laravel, you can instantiate the `DropboxClient` class directly. The constructor requires your Dropbox access token.

```php
use Tigusigalpa\Dropbox\DropboxClient;

$accessToken = 'your-dropbox-access-token';

$client = new DropboxClient($accessToken);
```

## Laravel Configuration

For Laravel applications, the recommended way to configure the library is by using environment variables.

### 1. Publish the Configuration File

If you haven't already, publish the configuration file:

```shell
php artisan vendor:publish --tag=dropbox-config
```

This creates the `config/dropbox.php` file, which reads the settings from your `.env` file.

### 2. Set Environment Variables

Add your Dropbox app credentials to your `.env` file:

```dotenv
DROPBOX_ACCESS_TOKEN=your_access_token_here
DROPBOX_APP_KEY=your_app_key
DROPBOX_APP_SECRET=your_app_secret
DROPBOX_REDIRECT_URI=https://your-app.com/callback
```

The library will automatically use these settings when you use the `Dropbox` facade or inject the client through the service container.

## Obtaining an Access Token

To get an access token, you need to create a Dropbox app in the [Dropbox App Console](https://www.dropbox.com/developers/apps). For development, you can generate a temporary access token from your app's settings page. For production applications, you should implement the OAuth 2.0 flow to obtain access tokens from your users. See the **[OAuth 2.0 Authorization](https://github.com/tigusigalpa/dropbox-php/wiki/OAuth-2.0-Authorization)** guide for more information.

## Next Steps

With the library configured, you are now ready to start making API calls. Proceed to the **[Quick Start](https://github.com/tigusigalpa/dropbox-php/wiki/Quick-Start)** guide for a hands-on example.
