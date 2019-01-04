# Search API

[Search API reference](https://developer.spotify.com/documentation/web-api/reference-beta/#category-search)

## Search for an Item

```php
$response = $spotify->search([
    QueryParametersInterface::PARAMETER_QUERY => 'Muse',
    QueryParametersInterface::PARAMETER_TYPE => [
        'track',
        'artist',
        'playlist',
        'album'
    ],
    QueryParametersInterface::PARAMETER_MARKET => 'FR',
    QueryParametersInterface::PARAMETER_LIMIT => 1,
    QueryParametersInterface::PARAMETER_OFFSET => 1,
]);
```

Return an instance of `SearchResponse`