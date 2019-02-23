## Schemes without trailing slashes
This affects common URL-like strings such as `mailto:`, `javascript:`, `urn:`, and others. Due to the way the state machine handles schemes without the traditional trailing slashes (e.g. https://), the URL gets broken up into essentially 2 parts, the scheme and everything else. For example:

```php
new \Rowbot\URL\URL("mailto:foo@bar.com");
```
The above code snippet will produce something like the following:

```php
object(URL) {
    host: ""
    hostname: ""
    href: "mailto:foo@bar.com"
    origin: "null"
    password: ""
    pathname: "foo@bar.com"
    port: ""
    protocol: "mailto"
    search: ""
    searchParams: object(URLSearchParams)
    username: ""
}
```
Although the scheme was properly extracted, everything that followed got dumped into the `pathname` attribute. This can be unexpected as, ideally, people would prefer `username` to be "foo" and for `host` and `hostname` to be "bar.com".

The official position of the specification is that you will need to do additional post processing when working with these types of URL-like strings. Previous discussions on the issue can be found in [whatwg/url#89](https://github.com/whatwg/url/issues/89), [whatwg/url#125](https://github.com/whatwg/url/issues/125), [whatwg/url#280](https://github.com/whatwg/url/issues/280), [whatwg/url#331](https://github.com/whatwg/url/issues/331), [whatwg/url#307](https://github.com/whatwg/url/issues/307), [whatwg/url#385](https://github.com/whatwg/url/issues/385).

## Excessively long domain names
Valid domain names are limited to between 1 and 253 bytes, not including the root domain and its '.' delimiter. The URL specification, however, chooses to ignore this restriction when parsing URLs and will successfully parse a URL containing a domain name of arbitrary length. This implementation, however, is limited to the 253 byte restriction due to [PHP Bug 72506](https://bugs.php.net/bug.php?id=72506).
