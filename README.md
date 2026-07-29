# Verahelm pull-request gate demonstration

This repository shows the public verification-only Action on two fictional pull
requests:

- blocked demonstration: link added after the public check is recorded;
- passing demonstration: link added after the public check is recorded.

The base-controlled workflow selects one prebuilt fictional envelope from the
branch name. It checks out and executes no pull-request code. The blocked case
fails because its signed public status is `blocked`; the passing case succeeds
because its signed public status is `pass`. Neither result came from Verahelm's
private engine.

All identifiers, digests, and key material are disposable conformance fixtures.
No customer data, real engine output, private signing key, or confidential
material is present. A passing signature check authenticates the fictional
envelope and its declared bindings; it does not validate underlying evidence or
authorize production use.
