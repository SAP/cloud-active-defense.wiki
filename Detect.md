The `detect` section defines where decoy interaction should be sought and how to alert when interaction has been detected. The `detect` section is optional. You may want to skip it to inject decoys which are simply meant to confuse adversaries. You might for example overwrite the value of a status banner with something else, for example pretending that your server is running Apache where it is running IIS and let attackers waste time trying incompatible attacks. In the default configuration, we inject a header `x-cloud-active-defense=ACTIVE`. We do this so that you can see that the proxy is doing something. Of course you can remove this decoy, but leaving it there has an advantage: since attackers will see it, they might (rightly so, hopefully) suppose that your application is protected with deceptive elements. This will have a psychological effect as from then on, every parameter will look like a potential trap to avoid...

But back to the topic. Here an example of a typical `detect` section:

```
"detect": {
  "seek": {
    "inRequest": ".*",
    "withVerb": "GET",
    "in": "url"
  }
}
```

This detection must be understood as: "search for the decoy key in the url (path) of every GET request received from the user".

`detect` has two parts: `seek` and `alert`. The options for `seek` are the following:

# seek

## inRequest

Searches for the presence of the decoy key in the received request. The value is the url path of the request which should be matched. This value is treated as a regular expression.

## inResponse

Instead of searching for the decoy key in the request, it is possible to search for the presence of the decoy in the returned response. This is useful if for example you store a certain (invalid) entry in `/etc/shadow` (this has to be done manually, cloud active defense cannot (and should not) modify existing files). Let's say that someone manages to display the content of `/etc/shadow` by exploiting a path traversal vulnerability. If you see the invalid entry in the response, you know that someone managed to exfiltrate your /etc/shadow file.

Please note that the usefulness of detecting a decoy in a response is limited. If the attacker manages to encode the result before displaying it, of if the attacker manages to extract the content character by character, or if you monitor the wrong URL, then you may not notice the attack. Still, this feature exists, and you might be more creative than us in how to make the best use of it :)

## withVerb

Filters requests to scan to only the selected operations. If not specified, all verbs will be considered. Can be set to any verb, but will mostly be useful if set to one of GET, POST, PUT and DELETE.

## in

Specifies where to search. Supported values are: `cookie`, `header`, `url`, `getParam`, `postParam` and `payload`. Please note that since headers can be sent differently depending on browsers and servers (e.g. Content-Type vs content-type), we convert all names to lowercase. As such, use only lowercase for your detection keys for headers.

Envoy supports pseudo-headers, these can be used for detection as any other headers. These include:
  * `:status` : the returned status code (200, 404...)
  * `:path` : the URL path (equivalent to using the `url` type)
  * `:method` : the requested verb

### payload vs postParam

If you expect POST parameters, it is more efficient to search in `postParam` specifically rather than in `payload`. Searching in `payload` will work, but will be less efficient. Also, if you use `payload`, the injected value won't show up in the alert (this is due to a technical limitation that we then don't have a clear terminator for the value).

# alert

Let's complete our example with a typical alert section:

```
{
"detect": {
  "seek": {
    "inRequest": ".*",
    "withVerb": "GET",
    "in": "url"
  },
  "alert": {
    "severity": "LOW",
    "whenModified": true
  }
}
```
Whenever the key of the decoy is found, the different alert rules will be reviewed. Upon a match, a "LOW" security alert will be sent to the console.

## severity

Can be one of: LOW, MEDIUM, HIGH. This is just displayed as-is on the console, without further side effect. We recommend using the severity values according to the following use-cases:

  * if the decoy can be triggered by accident (e.g. via a botched copy-paste) or if the decoy is Internet-facing and does not require any authentication to be triggered, then it should be assigned LOW severity (you'll want to avoid creating such decoys as you may be swamped with alerts - it might be useful to detect and ban automatic scanners, though)
  * on the contrary, if the user needs to be authenticated before being able to trigger the decoy (we call these post-authentication decoys), then the detection should be assigned to a HIGH severity (ideally you'll never see HIGH severity alerts, but when you do, you know you have an urgent problem)
  * last, the MEDIUM priority can be assigned to pre-authentication decoys which require non-trivial operations to be triggered (for example: you hide a hardcoded URL into the comment section of an obscure javascript file used by your application and detect someone visiting that URL, or in a FORM field requiring a valid email address you detect something which violates the client-side validation). It can also be assigned to post-authentication decoys which could possibly be a false positive (for example, a request to a forbidden path automatically triggered by a Firefox extension)

## whenModified

Can be set to false (default) or to true. An alert will be raised in the following case:
  * the decoy `key` was found
  * the decoy `value` was found
  * the received value is different from the value initially set

This is probably your most typical use-case: you inject a cookie, or a form field, and you get another value back. This option can be used to detect probing, which is a typical active reconnaissance activity.

## whenComplete

Can be set to false (default) or to true. This is the pendant to whenModified. An alert will be raised in the following case:
  * the decoy `key` was found
  * the decoy `value` was found
  * the received value is the same as the one set initially

The typical use of this feature is for pure detection decoys (e.g. decoys without an `inject` section) and can be used for example to detect if someone tries to login as admin/admin. It can also be used in a more standard way: for example, you may inject in a HTML comment some instructions pretending to be coming from the developer, and "accidentally leaking", such as a username/password combination or a hidden backdoor feature in the form of a specific user-agent or header to use.

## whenSeen

Can be set to false (default) or to true. An alert will be raised in the following case:
  * the decoy `key` was found

This use-case is similar to the one of the whenComplete, except that it only considers the key. It is useful if what you inject is not in a key=value format. Can be used to detect leakage of a preset value set in the database or in /etc/shadow. Can be used to detect the visit of an endpoint path injected in a comment or in unused javascript code. Can be used to detect JSON injection attacks (for example to detect that a request expecting a JSON payload containing a user id and an email also contains a 'role' parameter)

## whenAbsent

Can be set to false (default) or to true. An alert will be raised in the following case:
  * the decoy `key` was not found

This use-case can be used to detect the absence of a parameter which is required by the UI but was obviously removed by the attacker (such as the 'password' field in an attempt to trigger an access control bypass).