Validates the server response headers against two sets of keys:

```
Valid:
- X-XSS-Scripting
- X-Frame-Options

Invalid:
- Server
- X-Pingback
- X-Powered-By
```

If the response headers do not include the `Valid` keys or do include the `Invalid` keys listed above, the test will fail.

#### Resources:

* [Clickjacking Defense Cheatsheet](https://www.owasp.org/index.php/Clickjacking_Defense_Cheat_Sheet#Defending_with_X-Frame-Options_Response_Headers)
* [Security Headers](https://kb.sucuri.net/warnings/hardening/headers-x-xss-protection)