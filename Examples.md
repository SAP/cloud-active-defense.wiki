Decoys should let an attacker believe that there is some potential vulnerability to leverage. You can find inspiration by following a systematic approach or by using an opportunistic approach - or both.

# Opportunistic approach
A new hack is making the news. You look at the details of the hack, and re-create it with a decoy or a set of decoys.

Let's take the Equifax hack as an example. Attackers exploited a vulnerability of their dispute portal server. The vulnerability was due to the portal server running an outdated version of Apache Struts, which had vulnerability CVE-2017-5638.

This vulnerability says that, if the Content-Type request header is invalid, then an error message is sent back to the user - the content of the error depending on the submitted value. Digging further, we see that to trigger the vulnerability, the Content-Type should start with `%{`

## Detect
One thing which can be done is to detect if someone is trying to exploit this vulnerability. We create a detection decoy which does the following:
- read the request's Content-Type header
- alert if the Content-Type is malicious

```
{
  "decoy": {
    "key": "content-type",
    "dynamicValue": ".*%{.*"
  },
  "detect": {
    "seek": {
      "inRequest": ".*",
      "in": "header"
    },
    "alert": {
      "severity": "MEDIUM",
      "whenComplete": true
    }
  }
}
```

## Inject
You may want to also pretend that your server is vulnerable to CVE-2017-5638 by showing an error message when someone injects a malicious Content-Type. That's the job for a second decoy, which does the following:
- inject an error message to any request containing a malicious Content-Type

This is a separate decoy as we don't follow the usual flow of: 1-inject 2-detect. Here what we are doing is a conditional injection which does not lead to any detection: the error message in itself will probably lead to further attempts at tuning the Content-Type but the exact content of the injection won't play any role here.

```
{
  "decoy": {
    "key": "com.opensymphony.xwork2.inject.ContainerImpl@d0d2b00"
  },
  "inject": {
    "store": {
      "inResponse": ".*",
      "as": "body",
      "at": {
        "method":"replace",
        "property":"((.|\n)*)"
      },
      "whenTrue": [
        {
          "key": "content-type",
          "value": ".*%{.*",
          "in": "header"
        }
      ]
    }
  }
}
```

## Combined...
Keeping the two decoys split is better for readability. Now, since we did not use the 'string' decoy option of the first decoy, we may combine both into this single, harder to understand, decoy:

```
{
  "decoy": {
    "key": "content-type",
    "separator": "=",
    "dynamicValue": ".*%{.*"
    "string":"com.opensymphony.xwork2.inject.ContainerImpl@d0d2b00"
  },
  "detect": {
    "seek": {
      "inRequest": ".*",
      "in": "header"
    },
    "alert": {
      "severity": "MEDIUM",
      "whenComplete": true
    }
  }
  "inject": {
    "store": {
      "inResponse": ".*",
      "as": "body"
      "at": {
        "method":"replace",
        "property":"((.|\n)*)"
      },
      "whenTrue": [
        {
          "key": "content-type",
          "value": ".*%{.*",
          "in": "header"
        }
      ]
    }
  }
}
```

The detection will work with the key and dynamicValue, while the injection will work with the string. Please remember that here we combine two different flows:

First flow:
1. inject nothing
2. detect if Content-Type is malicious

Second flow:
1. inject error message
2. detect nothing


# Systematic approach
TBD