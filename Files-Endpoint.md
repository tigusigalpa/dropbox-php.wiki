# Files Endpoint

The `Files` endpoint provides a wide range of methods for managing files and folders in Dropbox.

## Uploading Files

**Method:** `upload(string $path, string $contents, string $mode = 'add', bool $autorename = false, bool $mute = false, bool $strict_conflict = false): array`

Uploads a file to Dropbox.

```php
// Simple upload
$client->files->upload('/path/to/file.txt', 'File content');

// Upload with options
$client->files->upload(
    '/path/to/file.txt',
    $content,
    'overwrite',  // mode: 'add', 'overwrite', or 'update'
    true,         // autorename if conflict
    false,        // mute notifications
    false         // strict conflict checking
);
```

## Downloading Files

**Method:** `download(string $path, ?string $rev = null): array`

Downloads a file from Dropbox.

```php
$file = $client->files->download('/Documents/report.pdf');
file_put_contents('local-report.pdf', $file['content']);
```

## File and Folder Management

*   `createFolder(string $path, bool $autorename = false): array`: Creates a new folder.
*   `delete(string $path, ?string $parent_rev = null): array`: Deletes a file or folder.
*   `move(string $from_path, string $to_path, bool $allow_shared_folder = false, bool $autorename = false, bool $allow_ownership_transfer = false): array`: Moves a file or folder.
*   `copy(string $from_path, string $to_path, bool $allow_shared_folder = false, bool $autorename = false, bool $allow_ownership_transfer = false): array`: Copies a file or folder.
*   `listFolder(string $path, bool $recursive = false, bool $include_media_info = false, bool $include_deleted = false, bool $include_has_explicit_shared_members = false, bool $include_mounted_folders = true, ?int $limit = null, ?string $shared_link_url = null, ?string $path_format = null): array`: Lists the contents of a folder.
*   `search(string $query, string $path = '', int $max_results = 100, string $order_by = 'relevance', string $file_status = 'active', ?string $filename_only = null, ?array $file_extensions = null, ?array $file_categories = null): array`: Searches for files and folders.
