## Preamble

Before starting using this library, I strongly suggest you to take a look at the [Web API References](https://developer.spotify.com/documentation/web-api/reference/). Moreover, you will need:
* An OAuth access token for the Spotify API. You can get one using this [provider](https://github.com/ker0x/oauth2-spotify)
* An HTTP Client implementing the PSR-18, like [httplug](https://github.com/php-http/httplug). If you want to use Guzzle, please see the [HTTP Client](https://github.com/ker0x/spotify/wiki/HTTP-Client) section to create a wrapper for the PSR-18 Interface.

## Start

Basically, you just have to provide the OAuth token and the client as parameters to the `Spotify` class and that's it.

```php
$spotify = new \Kerox\Spotify\Spotify($oauthToken, $client);
$response = $spotify->me()->get();
```

