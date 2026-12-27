# ODSP SDK

The proposed developer-facing libraries for integrating applications with ODSP. SDKs should make the documented protocol easier to use while keeping applications free to choose their own playback and service providers.

## Intended scope

- Provide typed APIs for discovery, provider selection, and media retrieval.
- Reuse protocol definitions and validation from `odsp-core` where appropriate.
- Offer examples and integration guidance for client developers.
- Surface errors and policy decisions instead of hiding them behind implicit behavior.

The protocol specifications in `odsp` are the source of truth. SDKs should not require a particular relay, payment provider, or frontend. This directory currently has no package manifests, source code, or language-specific API commitments.
