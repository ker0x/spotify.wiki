# Audio API

[Audio API reference](https://developer.spotify.com/documentation/web-api/reference/tracks/)

## Get audio analysis for a track

```php
$response = $spotify->audio()->analysis('11dFghVXANMlKmJXsNCbNl');
```

Return an instance of `AudioAnalysisResponse`

## Get audio features for a track

```php
$response = $spotify->audio()->features('0TnOYISbd1XYRBk9myaseg');
```

Return an instance of `AudioFeaturesResponse`

## Get audio features for several tracks

```php
$response = $spotify->audio()->features([
    '7ouMYWpwJ422jRcDASZB7P',
    '4VqPOruhp5EdPBeR92t6lQ',
    '2takcwOaAZWiXQijPHIx7B',
]);
```

Return an instance of `AudioFeaturesResponse`