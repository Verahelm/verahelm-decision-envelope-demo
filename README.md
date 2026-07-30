# Verahelm pull-request gate demonstration

This repository shows the public verification-only Action on two fictional pull
requests:

- [blocked demonstration](https://github.com/Verahelm/verahelm-decision-envelope-demo/pull/1);
- [passing demonstration](https://github.com/Verahelm/verahelm-decision-envelope-demo/pull/2).

The base-controlled workflow selects one prebuilt fictional envelope from the
branch name. It checks out and executes no pull-request code. The blocked case
fails because its signed public status is `blocked`; the passing case succeeds
because its signed public status is `pass`. Neither result came from Verahelm's
private engine. The workflow pins the verifier to the complete source commit
for the immutable `v0.10.2` release.

On maintenance branches, the required check verifies the base-controlled
passing fixture. It does not execute or validate pull-request code.

All identifiers, digests, and key material are disposable conformance fixtures.
No customer data, real engine output, private signing key, or confidential
material is present. A passing signature check authenticates the fictional
envelope and its declared bindings; it does not validate underlying evidence or
authorize production use.
