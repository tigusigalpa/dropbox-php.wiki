# OAuth 2.0 Authorization

For production applications, it is recommended to use the OAuth 2.0 flow to obtain access tokens from your users. This allows your application to access their Dropbox files on their behalf.

## 1. Get the Authorization URL

First, you need to redirect the user to the Dropbox authorization URL. The `DropboxClient` provides a static method to generate this URL.

```php
use Tigusigalpa\Dropbox\DropboxClient;

$clientId = "your-dropbox-app-key";
$redirectUri = "https://your-app.com/callback";

$authUrl = DropboxClient::getAuthorizationUrl($clientId, $redirectUri);

header("Location: " . $authUrl);
exit();
```

## 2. Handle the Callback

After the user authorizes your application, they will be redirected back to your specified redirect URI with a `code` parameter in the query string. You can then exchange this code for an access token.

```php
use Tigusigalpa\Dropbox\DropboxClient;

$clientId = "your-dropbox-app-key";
$clientSecret = "your-dropbox-app-secret";
$redirectUri = "https://your-app.com/callback";
$code = $_GET["code"];

$tokenData = DropboxClient::getAccessToken($clientId, $clientSecret, $redirectUri, $code);

$accessToken = $tokenData["access_token"];

// Store the access token securely and use it to make API calls
$client = new DropboxClient($accessToken);
```

## Refreshing Access Tokens

Dropbox access tokens can expire. If you receive an `invalid_access_token` error, you will need to refresh the access token using the refresh token that you received when you first obtained the access token. The `getAccessToken` method will also return a `refresh_token` that you should store securely.

```php
$tokenData = DropboxClient::getAccessToken($clientId, $clientSecret, $redirectUri, $code);

$refreshToken = $tokenData["refresh_token"];

// Later, to refresh the token:
$newTokenData = DropboxClient::refreshAccessToken($clientId, $clientSecret, $refreshToken);

$newAccessToken = $newTokenData["access_token"];
```
