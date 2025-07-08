# Unified XTLS Subscription Standards

Dear members of our large community!
I invite you to an open discussion regarding the Xray-JSON Subscription format.

## 0. Abstract

Significant time has passed since the introduction of the V2ray-link standard for distributing configurations. With the global adoption of xray-core, there is a need for a more flexible and convenient way to distribute configurations for connecting to proxy services.

The growing popularity of XTLS has led to an increase in the number of sellers and, consequently, their clients. Unfortunately, the technical expertise of these clients varies greatly, requiring more attention to certain configuration parameters to ensure the security of the proxy server.

In particular, we are talking about providing routing, DNS, and other settings. Currently, each client-side proxy application defines its own way of providing additional instructions and parameters, which negatively impacts the overall user experience.

This document proposes to structure and generalize existing solutions to this problem into a set of specifications for representing subscriptions in JSON format, request headers, and device identification (HWID).

The documentation consists of the following parts:

* **[JSON Subscription Specification](https://github.com/jomertix/xtls-subscription-standards/blob/master/xtls-json-subscription.md)** — defines the structure and behavior of the subscription data format.
* **[Headers Specification](https://github.com/jomertix/xtls-subscription-standards/blob/master/xtls-subscription-headers.md)** — outlines standard headers used for passing metadata and configuration context.
* **[Device Info Headers Specification](https://github.com/jomertix/xtls-subscription-standards/blob/master/xtls-hwid-headers.md)** — describes headers related to device and user identification.

We will cover the key principles, requirements, and usage examples of this configuration distribution format, and define the behavior of client-side proxy applications when encountering this method of configuration delivery.

## 1. Agreement

Before diving into specific formats, we must define general principles and constraints.

### 1.1 Use of HTTPS

The client application must only process subscriptions if they are delivered over an encrypted channel (HTTPS). If the proxy client receives such content in plain text (HTTP), it must reject it and return an error.

### 1.2 Case Sensitivity

All parameter names, header names, and string literals within the specification are case-insensitive. Clients must treat `Key`, `key`, and `KEY` as the same values.

### 1.3 Content-Type Handling

When processing a subscription response, the client application **must give priority** to the format indicated by the HTTP `content-type` header.

If the header is present and correctly specifies the response format (e.g., `application/json`, `text/plain`, or any other supported type), the client must attempt to parse the body accordingly.

> **Note:** If `content-type` is missing, unrecognized, or inconsistent with the actual content, the client may fall back to alternative detection methods, such as guessing the format or using legacy parsing logic.

This mechanism allows for backward compatibility while encouraging explicit and correct use of `content-type` headers by servers.

### 1.4 HTTP Redirect Semantics

Upon receiving a response with status code **301** or **308**, clients **must** update the stored URL to the one specified in the `Location` header and use that address for all subsequent requests.

> **Note:** Other redirect status codes also should be correctly supported according to their definitions.  
> For further details, see [MDN’s Redirection Messages reference](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status#redirection_messages)

---

For further details, please refer to the respective specification documents linked above.
