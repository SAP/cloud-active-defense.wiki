# General decoy structure

Decoys are made of four different parts: `decoy`, `inject`, `detect` and `alert`.
When the proxy receives a request, it tries to `detect` the `decoy`. If the decoy is detected, it triggers the related `alert`. When the proxy receives a response, it checks if it needs to `inject` the `decoy`. Prior to that it also tries to `detect` the `decoy`.

Injection and detection are both optional. A decoy without detection is just an element which is added to the page. Such a decoy can be used to mislead an attacker, for example by returning a fake server version. A decoy without injection is what we call a 'detection rule'. It can be used to detect malicious behavior performed directly on the application itself, such as trying to login as 'admin/admin'.

The typical usage flow is as follows:
  1- a user sends a request
  2- upon response, a decoy is injected
  3- on a follow-up request, tampering with the decoy is detected, and an alert is raised

The main decoy structure is the following one. Notice how 'alert' is embedded into 'detect'.

```
    {
      "decoy": {
      },
      "inject": {
      },
      "detect": {
        },
        "alert": {
        }
      }
    }
```

You can have as many decoys as you'd like in a single config file. Just put them after one another inside the `filters` array:

```
{
  "filters": [
    {
      "decoy": {
      },
      ...
    },
    {
      "decoy": {
      },
      ...
    },
    {
      "decoy": {
      },
      ...
    }
  ]
}
```
