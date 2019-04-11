If you are already using [Guzzle](http://docs.guzzlephp.org/en/stable/) or [Zend-Http](https://docs.zendframework.com/zend-http/) as an http client in your application, you should create adapters for [PSR-18](https://www.php-fig.org/psr/psr-18/). Here is the code for these libraries:

# Guzzle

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
     * Sends a PSR-7 request and returns a PSR-7 response.
     *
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

# Zend-Http

```php
<?php

namespace App\Http;

use Exception;
use Psr\Http\Client\ClientExceptionInterface;
use Psr\Http\Client\ClientInterface;
use Psr\Http\Message\RequestInterface;
use Psr\Http\Message\ResponseInterface;
use Zend\Diactoros\Response;
use Zend\Http\Client as HttpClient;

class Client extends HttpClient implements ClientInterface
{

    /**
     * Sends a PSR-7 request and returns a PSR-7 response.
     *
     * @param RequestInterface $request
     *
     * @return ResponseInterface
     *
     * @throws \Psr\Http\Client\ClientExceptionInterface If an error happens while processing the request.
     */
    public function sendRequest(RequestInterface $request): ResponseInterface
    {
        try {
            $response = (new Client())
                ->setMethod($request->getMethod())
                ->setHeaders($request->getHeaders())
                ->setUri($request->getUri()->__toString())
                ->setRawBody($request->getBody()->getContents())
                ->send();

            return new Response($response->getBody(), $response->getStatusCode(), $response->getHeaders()->toArray());
        } catch (Exception $e) {
            throw new ClientException($e->getMessage(), $e->getCode(), $e->getPrevious());
        }
    }
}

class ClientException extends Exception implements ClientExceptionInterface
{
}
```