# Me API

## Get current user

```php
$response = $spotify->me()->get();
```

Return an instance of `UserResponse`

## Get curent user playlists

```php
$response = $spotify->me()->playlists([
    QueryParametersInterface::PARAMETER_LIMIT => 10,
    QueryParametersInterface::PARAMETER_OFFSET => 5,
]);
```

Return an instance of `PagingResponse`

## Get top for current user

```php
$response = $spotify->me()->top(TypeInterface::TYPE_ARTISTS, [
    QueryParametersInterface::PARAMETER_TIME_RANGE => 'medium_term',
    QueryParametersInterface::PARAMETER_LIMIT => 10,
    QueryParametersInterface::PARAMETER_OFFSET => 5,
]);
```

Return an instance of `PagingResponse`