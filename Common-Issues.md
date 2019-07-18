## Schemes without trailing slashes in URIs
This affects common URL-like strings such as `mailto:`, `javascript:`, `urn:`, and others. For example:

```php
new \Rowbot\URL\URL("myscheme:foo@bar.com/pathinfo/?query#frag");
```
The above code snippet will produce something like the following:

```php
object(\Rowbot\URL\URL) {
    hash: "#frag"
    host: ""
    hostname: ""
    href: "myscheme:foo@bar.com"
    origin: "null"
    password: ""
    pathname: "foo@bar.com/pathinfo/"
    port: ""
    protocol: "myscheme:"
    search: "?query"
    searchParams: object(URLSearchParams)
    username: ""
}
```
Although the scheme, query, and fragment components were properly extracted, everything between the scheme and query components got dumped into the `pathname` attribute. This can be unexpected as, ideally, people would prefer `username` to be "foo", `host` and `hostname` to be "bar.com", and for `pathname` to only contain "/pathinfo/". This is a result of the way the url state machine handles schemes without the trailing slashes (e.g. https://).

The official position of the specification is that you will need to do additional post processing when working with these types of URL-like strings. Previous discussions on the issue can be found in [whatwg/url#89](https://github.com/whatwg/url/issues/89), [whatwg/url#125](https://github.com/whatwg/url/issues/125), [whatwg/url#280](https://github.com/whatwg/url/issues/280), [whatwg/url#331](https://github.com/whatwg/url/issues/331), [whatwg/url#307](https://github.com/whatwg/url/issues/307), [whatwg/url#385](https://github.com/whatwg/url/issues/385).

## Excessively long domain names
Valid domain names are limited to between 1 and 253 bytes, not including the root domain and its '.' delimiter. The URL specification, however, chooses to ignore this restriction when parsing URLs and will successfully parse a URL containing a domain name of arbitrary length. This implementation, however, is limited to the 253 byte restriction due to [PHP Bug 72506](https://bugs.php.net/bug.php?id=72506).

## IPv6 link-local addresses/IPv6 addresses with zone ids
The URL specification does not support link-local addresses. Please see this [discussion](https://www.w3.org/Bugs/Public/show_bug.cgi?id=27234#c2) for more context.
