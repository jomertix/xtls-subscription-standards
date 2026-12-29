# Unified XTLS Subscription Standards

This specification defines a unified JSON‑based subscription format and accompanying HTTP headers for distributing XTLS
proxy configurations. It standardizes request/response semantics, device identification (HWID), and redirect handling to
improve interoperability across client implementations.

## Table of Contents

1. [Overview](#1-overview)
2. [Conventions & Scope](#2-conventions--scope)
3. [JSON Subscription Specification](#3-json-subscription-specification)
4. [Headers Specification](#4-headers-specification)
5. [Device Identification (HWID) Specification](#5-device-identification-hwid-specification)
6. [Health Probes Specification](#6-health-probes-specification)

## 1. Overview

This specification consolidates existing XTLS subscription formats into a single, consistent JSON schema and a
standardized set of HTTP headers, with explicit rules for HTTPS,
content‑type, and redirects. It describes the key principles and requirements, provides usage examples of this
configuration distribution format, and defines
the behavior of client-side proxy applications when encountering this method of configuration delivery.

## 2. Conventions & Scope

#### 2.1 Use of HTTPS

The client application **MUST** only process subscriptions if they are delivered over an encrypted channel (HTTPS).  
If the proxy client receives such content in plain text (HTTP), it must reject it and return an error.

#### 2.2 Case Sensitivity

All parameter names, header names, and string literals within the specification are case‑insensitive. Clients must
treat `Key`, `key`, and `KEY` as the same values.

#### 2.3 Content‑Type Handling

When processing a subscription response, the client application must give priority to the format indicated by the HTTP
`content-type` header.  
If the header is present and correctly specifies the response format (e.g., `application/json`, `text/plain`), the
client should parse accordingly.

> **Note:** If `content-type` is missing, unrecognized, or inconsistent, the client should fall back to legacy parsing
> logic for backward compatibility.

#### 2.4 HTTP Redirect Semantics

Upon receiving a 301 or 308 response, clients **MUST** update the stored URL to the one in `Location` and use it for all
subsequent requests.  
Clients should also correctly handle other 3xx codes per the HTTP spec. For further details,
see [MDN’s Redirection Messages reference](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status#redirection_messages)

## 3. JSON Subscription Specification

**Summary:**
Defines the structure and semantics of the subscription JSON payload.

Read the full [JSON Subscription Specification](xtls-json-subscription.md)

## 4. Headers Specification

**Summary:**  
Outlines standard headers used for passing metadata and configuration context.

Read the full [Headers Specification](xtls-subscription-headers.md)

## 5. Device Identification (HWID) Specification

**Summary:**
Describes headers related to client and device identification.

Read the full [Device Info Specification](xtls-hwid-headers.md)

Please note that the HWID proposal is optional and its implementation is left to the discretion of application
developers; however, if implemented, clients must fully adhere to all specified principles.

## 6. Health Probes Specification

**Summary:**
Defines optional subscription metadata, client-side health probes, and result reporting.

Read the full [Health Probes Specification](xtls-health-probes.md)

Please note that the Health Probe extension is optional and its implementation is left to the discretion of application
developers; however, if implemented, clients and servers must fully adhere to all specified principles.