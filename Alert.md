# Alert format

By default, alerts are sent to the docker console. A typical alert looks as follows:

```
!!!!! ALERT !!!!! DECOY TRIGGERED !!!!!
{
  "Time": 1711702165,
  "RequestID": "f8cca6f7-e382-41a0-bfc5-3ca9bd4a11d2",
  "DestinationIP": "172.21.0.4:8000",
  "Url": "localhost:8000",
  "Server": "",
  "SourceIP": "172.21.0.1:36370",
  "Authenticated": true,
  "Session": "c32272b9-99d8-4687-b57e-a606952ae870",
  "Username": "Bob",
  "Useragent": "Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:123.0) Gecko/20100101 Firefox/123.0",
  "Path": "/",
  "Method": "GET",
  "DecoyType": "KeyValueModified ",
  "DecoyKey": "role",
  "DecoyExpectedValue": "user",
  "DecoyInjectedValue": "admin",
  "Severity": "HIGH"
}
```

Some of the fields' content depends on where the application is deployed and on the configuration of the **session-default.json** file. Details below:

## Time
The UTC time at which the alert is triggered, in timestamp format.
> a log should always have a timestamp, for correlation.

## RequestID
The value of the `x-request-id` header added by Envoy to each received request
> may be useful for correlation with other Envoy logs or with application logs.

## DestinationIP
The requested destination(s), as resolved by Envoy. In the IP:PORT format. Can be an array if more than one IP is resolved.
> useful for internal attribution, in complement or as a replacement of the server name or of the URL.

## Url
The base URL, as requested by the user. Does not contain the path.
> useful for internal attribution, in complement or as a replacement of the destination IP or of the server name.

## Server
The server name, if exists. This server name is the Pod's name in a kubernetes environment. Can be an array if more than one name is found. Can be empty (will be empty in the demo docker-compose setup).
> useful for internal attribution, in complement or as a replacement of the destination IP or of the URL.

## SourceIP
The source IP, as resolved by Envoy. In the IP:PORT format. Can be an array if more than one IP is resolved. The real source IP may be hidden behind a VPN or proxy.
> useful for correlation, and for alert response. May be used for geo-localisation. May be checked against known VPN lists - most non-malicious users won't try to hide their real IP address.

## Authenticated
Boolean value, resolved as per the configured `session` section of **session-default.json**. See details [in the related section](Alert#alert-configuration). May be wrongly set to 'true' if an attacker forges an invalid session token.
> useful for alert prioritization, and for external attribution. An alert coming from an authenticated request is a sign of user account impersonation or of an insider attack.

## Session
If cloud active defense thinks that the request is authenticated, this field will contain the session token as configured in **session-default.json**. Otherwise the value will be empty. May be forged if the session value is taken from the user's request. See details [in the related section](Alert#alert-configuration).
> useful for correlation with other activities performed in this session. Can be used to identify the concerned user account as a complement or as a replacement of the Username value.

## Username
If cloud active defense thinks that the request is authenticated, this field will contain the value resolved through the configured `username` section of **session-default.json**. Otherwise the value will be empty. May be forged if the session value is taken from the user's request. See details [in the related section](Alert#alert-configuration).
> useful for correlation with other activities performed by this user. Can be used to identify the concerned user account as a complement or as a replacement of the Session value.

## Useragent
The user-agent, as sent by the user. May be forged.
> useful for correlation, and for alert response. May be checked against known default tool's user agents, such as wget or dirbuster. Non-malicious users won't try to spoof their real user agent.

## Path
The requested path.
> useful to know which part of the application is targeted

## Method
The used method (GET, POST, ...)
> useful to know which part of the application is targeted

## DecoyType
The observed behavior which triggered the alert: KeySeen (for whenSeen), KeyAbsent (for whenAbsent), KeyValueModified (for whenModified), KeyValueComplete (for whenComplete). If multiple behaviors are triggered, DecoyType will contain them all, comma-separated (for example: `KeySeen, KeyValueModified`)
> useful to understand what triggered the alert

## DecoyKey
The configured decoy `key` plain value, or the configured decoy `dynamicKey` regular expression.
> useful to understand which decoy was triggered

## DecoyExpectedValue
The configured decoy `value` plain value, or the configured decoy `dynamicValue` regular expression. Will be set for KeyValueModified and for KeyValueComplete decoy types, will be empty otherwise.
> useful to understand how to received value violates the assumption

## DecoyInjectedValue
The received decoy value, as sent by the user. Will be set for KeyValueModified decoy type only, will be empty otherwise.
> useful as intel on what the attacker tried to do.

## Severity
The alert severity, can be LOW, MEDIUM or HIGH.
> useful for prioritization.

# Alert configuration

The `authenticated`, `session` and `username` values depend on the content of your **session-default.json** config (by default) or of your **session-${namespace}-${application}.json** file.

This configuration file has the following format:

```
{
  "session": {
    "in": "cookie",
    "key": "SESSION"
    
  },
  "username": {
    "in": "payload",
    "key": "",
    "value": "<h2>Welcome (.*?)<\/h2>"
  }
}
```

## Session
The `session` section tells cloud active defense where to find information about the user's session. If there is a match, then cloud active defense will consider that the request is authenticated. **Warning:** cloud active defense will not (can not) *verify* that the provided session is valid, just that it is *present*. This means that if an attacker sets an invalid session token, cloud active defense will still consider the alert to be authenticated.

### in
Where to search for the session token. Can be `header` or `cookie`.

**header**: cloud active defense will first search for the presence of the header in the HTTP Response. If the header is not found, then it will search for its presence in the HTTP Request. The full header content will be returned.

**cookie**: the token will be searched from within the submitted cookies.

### key
The name of the header or of the cookie to consider.

## Username
The `username` section is optional. Since the logged in user name is not necessarily present in the session token, and since this token can be forged, the actual username may be searched for specifically.

### in
Where to search for the username. Can be `header` or `cookie` or `payload`.

**header**: cloud active defense will search in the HTTP Response headers and, if absent, in the HTTP Request headers. The content of the header will then be matched against the `value`. Requires the `key` parameter to be set.

**cookie**: the username will be searched inside the content of the specified cookie. Requires the `key` parameter to be set.

**payload**: the username will be searched inside the payload of the HTTP response. This means that depending on the requested page, the username may or may not be found. This will work for applications where the user name is always displayed at the same location, such as in a header saying 'you are logged in as: XXX'. Does not require the `key` parameter to be set.

### key
The name of the header or of the cookie to consider. Can be absent for `payload` type. If present for a `payload` type, will be ignored.

### value
The regular expression to apply to the concerned header, cookie, or payload. The username will be set to the first match found.