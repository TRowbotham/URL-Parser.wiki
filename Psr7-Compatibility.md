Adding [Psr7](https://www.php-fig.org/psr/psr-7/#35-psrhttpmessageuriinterface) support seems like a no-brainer, however, there are a number of compatibility issues that concern me. If you have input about compatibility with [Psr7](https://www.php-fig.org/psr/psr-7/#35-psrhttpmessageuriinterface), please feel free to open an issue and share your thoughts.

Keep in mind that the URL object from the [WHATWG URL](https://url.spec.whatwg.org) standard MUST resolve to an absolute URL.

## Potential problems
1) [Psr7](https://www.php-fig.org/psr/psr-7/#35-psrhttpmessageuriinterface) requires strict compliance with [RFC 3986](http://tools.ietf.org/html/rfc3986). This technically makes the [WHATWG URL](https://url.spec.whatwg.org) standard incompatible, as it is an amalgam of [RFC 3986](http://tools.ietf.org/html/rfc3986), [RFC 3987](http://tools.ietf.org/html/rfc3987) and other rules, with the [goal](https://url.spec.whatwg.org/#goals) of superseeding both [RFC 3986](http://tools.ietf.org/html/rfc3986) and [RFC 3987](http://tools.ietf.org/html/rfc3987).

2) [Psr7](https://www.php-fig.org/psr/psr-7/#35-psrhttpmessageuriinterface)'s `UriInterface` states that it MUST be treated as an immutable object, whereas the WHATWG URL object is treated as a mutable object.

2) `UriInterface::withScheme()` states that passing the empty string is equivilent to removing the scheme. The WHATWG spec only allows schemes to be changed to another valid scheme, not removed.

3) Like the above, `UriInterface::withHost()` states that passing the empty string is equivilent to removing the host. The URL object only allows the removal of the host if the associated scheme is not http, https, ftp, gopher, ws, or wss.


## Possible solutions

1)
    * We accept the [WHATWG URL](https://url.spec.whatwg.org) standard as the defacto standard for parsing URLs and forget about strict compliance with [RFC 3986](http://tools.ietf.org/html/rfc3986).
    * We jump through a bunch of hoops to transform the parsed data to be [RFC 3986](http://tools.ietf.org/html/rfc3986) compliant.

2)
    * We slap the `UriInterface` on the `URL` object and accept that the object can be treated as both mutable and immutable.
    * We create a separate concrete class that is always treated as immutable.

3)
    * We throw an `\InvalidArgumentException` whenever the empty string is passed.

4)
    * We throw an `\InvalidArgumentException` whenever the empty string causes the parser to fail.
