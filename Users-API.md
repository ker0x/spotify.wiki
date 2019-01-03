# User API

## Get an user

```php
$response = $spotify->users()->get('0123456789');
```

Return an instance of `UserResponse`

## Get playlists for an user

```php
$response = $spotify->users()->playlists('0123456789', [
    QueryParametersInterface::PARAMETER_LIMIT => 10,
    QueryParametersInterface::PARAMETER_OFFSET => 5,
]);
```

Return an instance of `PagingResponse`