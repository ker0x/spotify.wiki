# Guzzle

To use Guzzle with this library, you will need to create your own `Client` class that extend `GuzzleClient` and implement `ClientInterface` inside. Here is the code for that class.

```php
<?php

namespace App\Http;

use GuzzleHttp\Client as GuzzleClient;
use GuzzleHttp\Exception\ClientException as GuzzleClientException;
use GuzzleHttp\Exception\GuzzleException;
use Psr\Http\Client\ClientExceptionInterface;
use Psr\Http\Client\ClientInterface;
use Psr\Http\Message\RequestInterface;
use Psr\Http\Message\ResponseInterface;

class Client extends GuzzleClient implements ClientInterface
{

    /**
     * @param RequestInterface $request
     *
     * @return ResponseInterface
     *
     * @throws \Psr\Http\Client\ClientExceptionInterface If an error happens while processing the request.
     */
    public function sendRequest(RequestInterface $request): ResponseInterface
    {
        try {
            return $this->send($request);
        } catch (GuzzleException $e) {
            throw new ClientException($e->getMessage(), $request, null, $e);
        }
    }
}

class ClientException extends GuzzleClientException implements ClientExceptionInterface
{
}
```