# Me API

## Get Current User's Profile

[Get Current User's Profile reference](https://developer.spotify.com/documentation/web-api/reference-beta/#endpoint-get-current-users-profile)

```php
$response = $spotify->me()->get();
```

Return an instance of `UserResponse`

## Get a List of Current User's Playlists

[Get a List of Current User's Playlists reference](https://developer.spotify.com/documentation/web-api/reference-beta/#endpoint-get-a-list-of-current-users-playlists)

```php
$response = $spotify->me()->playlists([
    QueryParametersInterface::PARAMETER_LIMIT => 10,
    QueryParametersInterface::PARAMETER_OFFSET => 5,
]);
```

Return an instance of `PagingResponse`

## Get a User's Top Artists

[Get a User's Top Artists reference](https://developer.spotify.com/documentation/web-api/reference-beta/#endpoint-get-users-top-artists-and-tracks)

```php
$response = $spotify->me()->top(TypeInterface::TYPE_ARTISTS, [
    QueryParametersInterface::PARAMETER_TIME_RANGE => 'medium_term',
    QueryParametersInterface::PARAMETER_LIMIT => 10,
    QueryParametersInterface::PARAMETER_OFFSET => 5,
]);
```

Return an instance of `PagingResponse`

## Get a User's Top Tracks

[Get a User's Top Tracks reference](https://developer.spotify.com/documentation/web-api/reference-beta/#endpoint-get-users-top-artists-and-tracks)

```php
$response = $spotify->me()->top(TypeInterface::TYPE_TRACKS, [
    QueryParametersInterface::PARAMETER_TIME_RANGE => 'medium_term',
    QueryParametersInterface::PARAMETER_LIMIT => 10,
    QueryParametersInterface::PARAMETER_OFFSET => 5,
]);
```

Return an instance of `PagingResponse`