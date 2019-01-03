## Preamble

Before starting using this library, I strongly suggest you to take a look at the [Web API References](https://developer.spotify.com/documentation/web-api/reference/). Moreover, you will need:
* An OAuth access token for the Spotify API. You can get one using this [provider](https://github.com/ker0x/oauth2-spotify)
* An HTTP Client implementing the PSR-18, like [httplug](https://github.com/php-http/httplug)

## Start

```php
$spotify = new \Kerox\Spotify\Spotify($oauthToken, $client);
$response = $spotify->me()->get();
```

