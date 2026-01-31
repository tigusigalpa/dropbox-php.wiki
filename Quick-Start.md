# Quick Start

This guide provides a quick overview of how to start using the `dropbox-php` library. We will cover making your first API call in both a standalone PHP project and a Laravel application.

## Standalone PHP Usage

In a non-Laravel project, you can use the library by instantiating the `DropboxClient` directly.

```php
<?php

require_once __DIR__ . 

use Tigusigalpa\Dropbox\DropboxClient;

$accessToken = 

$client = new DropboxClient($accessToken);

// Get the current user's account information
$account = $client->users->getCurrentAccount();

// Upload a file
$result = $client->files->upload(
    
    
    
);
```

## Laravel Usage

In a Laravel application, you can use the `Dropbox` facade or dependency injection for a more convenient and testable approach.

### Using the Facade

The facade provides a simple, static-like interface to the `DropboxClient`.

```php
use Tigusigalpa\Dropbox\Facades\Dropbox;

// Get the current user's account information
$account = Dropbox::users()->getCurrentAccount();

// Upload a file
$result = Dropbox::files()->upload(
    
    
    
);
```

### Using Dependency Injection

For better code organization and testability, you can inject the `DropboxClient` into your controllers or services.

```php
namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Tigusigalpa\Dropbox\DropboxClient;

class FileController extends Controller
{
    private DropboxClient $dropbox;

    public function __construct(DropboxClient $dropbox)
    {
        $this->dropbox = $dropbox;
    }

    public function upload(Request $request)
    {
        $content = file_get_contents($request->file(
)->path());
        
        $result = $this->dropbox->files->upload(
            
 . $request->file(
)->getClientOriginalName(),
            $content
        );
        
        return response()->json($result);
    }
}
```

## Next Steps

Now that you have made your first API call, you are ready to explore the full capabilities of the library. Dive into the **[API Endpoints](https://github.com/tigusigalpa/dropbox-php/wiki/API-Endpoints)** for a complete overview of all available endpoints and methods.
