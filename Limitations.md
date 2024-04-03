Cloud active defense is compiled from Go into WASM. WASM is considered embedded code, meaning that not all Go features can be used. Namely, Go has a JSON parser but does not have JSON encoding. Check [this page](https://tinygo.org/docs/reference/lang-support/stdlib/) for a list of supported and unsupported Go packages.

Envoy cannot read from the file system. To fetch data at runtime, you have to rely on a solution such as performing an asynchronous HTTP call.

There might be some side effect depending on the order in which you apply decoys. For example, if you replace some HTML content with something else, and that a second decoy uses the original HTML content in its 'inject' regular expression, that second one might not trigger.

Decoy injection and detection is quick for a few tokens, but it might occur some performance overhead if you use a large number of decoys at the same time. We did not test this extensively so your feedback is welcome!

Since alerts wait for the application server to send its reply, then preventing the application to reply to Envoy can also prevent a potential alert from being sent. We think that it's a risk worth taking in exchange of more useful alerts.