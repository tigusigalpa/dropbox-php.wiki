# Sharing Endpoint

The `Sharing` endpoint provides methods for managing shared links, folder and file sharing, and collaboration with team members.

## Shared Links

**Method:** `createSharedLinkWithSettings(string $path, ?array $settings = null): array`

Creates a shared link for a file or folder.

```php
// Create a public shared link
$link = $client->sharing->createSharedLinkWithSettings("/Documents/report.pdf");

// Create a link with a password and expiration date
$link = $client->sharing->createSharedLinkWithSettings("/Documents/secret.pdf", [
    "link_password" => "mypassword123",
    "expires" => "2024-12-31T23:59:59Z",
]);
```

## Folder Sharing

*   `shareFolder(string $path, ?string $acl_update_policy = null, bool $force_async = false): array`: Shares a folder with other Dropbox users.
*   `addFolderMember(string $shared_folder_id, array $members, bool $quiet = false, ?string $custom_message = null): array`: Adds members to a shared folder.
*   `removeFolderMember(string $shared_folder_id, array $member, bool $leave_a_copy): array`: Removes a member from a shared folder.
*   `listFolderMembers(string $shared_folder_id, int $limit = 1000): array`: Lists the members of a shared folder.

## File Sharing

*   `addFileMember(string $file, array $members, ?string $custom_message = null, bool $quiet = false, ?string $access_level = "viewer"): array`: Adds members to a shared file.
*   `listFileMembers(string $file, bool $include_inherited = true, int $limit = 100): array`: Lists the members of a shared file.
*   `removeFileMember(string $file, array $member): array`: Removes a member from a shared file.
