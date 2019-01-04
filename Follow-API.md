# Follow API

[Follow API reference](https://developer.spotify.com/documentation/web-api/reference/follow/)

## Check if current user follows artists or users

```php
$response = $spotify->follow()->following([
    QueryParametersInterface::PARAMETER_TYPE => TypeInterface::TYPE_ARTIST,
    QueryParametersInterface::PARAMETER_IDS => [
        '2CIMQHirSU0MQqyYHq0eOx',
        '57dN52uHvrHOxijzpIgu3E',
        '1vCWHaC5f2uS3yhpwWbIA6',
    ]
]);
```

Return an instance of `FollowingResponse`

## Follow artists or users

```php
$response = $spotify->follow()->add([
    QueryParametersInterface::PARAMETER_TYPE => TypeInterface::TYPE_ARTIST,
    QueryParametersInterface::PARAMETER_IDS => [
        '2CIMQHirSU0MQqyYHq0eOx',
        '57dN52uHvrHOxijzpIgu3E',
        '1vCWHaC5f2uS3yhpwWbIA6',
    ]
]);
```

Return an instance of `ResponseInterface`

## Unfollow artists or users

```php
$response = $spotify->unfollow()->delete([
    QueryParametersInterface::PARAMETER_TYPE => TypeInterface::TYPE_ARTIST,
    QueryParametersInterface::PARAMETER_IDS => [
        '2CIMQHirSU0MQqyYHq0eOx',
        '57dN52uHvrHOxijzpIgu3E',
        '1vCWHaC5f2uS3yhpwWbIA6',
    ]
]);
```

Return an instance of `ResponseInterface`