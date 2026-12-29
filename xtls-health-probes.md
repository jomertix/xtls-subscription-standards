# Health Probes Specification

This optional extension lets a subscription server ask client applications to periodically check the connection
configurations delivered in a JSON subscription and to report aggregated reachability results back to the server.

The extension does not change the VLESS protocol or any other proxy protocol. Probes are ordinary HTTPS requests made
by the client through each proxy configuration; reports are delivered out-of-band over HTTPS.

## 1. Scope

- This specification applies to subscriptions in the
  [JSON Subscription Specification](xtls-json-subscription.md) format.
- The server advertises probe targets, schedule, and report settings in the `profile-probe-config` response header.
- Logs, traffic contents, speed measurements, and UDP/QUIC probes are outside the scope of version 1.
- Servers that do not send the header and clients that do not implement this extension remain fully compatible with
  the existing standards.

## 2. Conventions

- All HTTP requests defined here MUST use HTTPS with normal certificate verification.
- Redirects MUST NOT be followed for probe requests or report submissions.
- Durations are expressed in seconds unless a field name ends with `_ms`.
- Timestamps are Unix timestamps in seconds.
- JSON field names are lowercase `snake_case`. Header names and enumerated string values are matched
  case-insensitively per [Conventions & Scope](README.md#2-conventions--scope).
- Unless stated otherwise, unknown JSON fields MUST be ignored.

## 3. Subscription Header

### 3.1 `profile-probe-config`

> `profile-probe-config`: `base64:<Base64-encoded UTF-8 JSON>`

The header is optional. It advertises the complete probe configuration as a Base64-encoded UTF-8 JSON object described
in [Section 4](#4-probe-configuration).

Rules:

- The Base64 value MUST use the standard alphabet and padding from RFC 4648. Clients SHOULD accept both padded and
  unpadded values.
- The decoded JSON MUST NOT exceed 4096 bytes.
- If the header is absent, probing and reporting are disabled.
- If the header is invalid, oversized, or has an unsupported `version`, clients MUST ignore the extension, MUST NOT
  send probes or reports for it, and MUST continue processing the subscription normally.
- The server MUST send this header only in an HTTPS subscription response.

Minimal example:

```json
{
  "version": 1,
  "interval_s": 3600,
  "report_url": "https://panel.example/api/v1/health-reports",
  "report_token": "dGhpcy1pcy1hbi1leGFtcGxlLXRva2Vu",
  "include_defaults": true
}
```

Header value for the example above:

```
profile-probe-config: base64:ewogICJ2ZXJzaW9uIjogMSwKICAiaW50ZXJ2YWxfcyI6IDM2MDAsCiAgInJlcG9ydF91cmwiOiAiaHR0cHM6Ly9wYW5lbC5leGFtcGxlL2FwaS92MS9oZWFsdGgtcmVwb3J0cyIsCiAgInJlcG9ydF90b2tlbiI6ICJkR2hwY3kxcGN5MWhiaTFsZUdGdGNHeGxMWFJ2YTJWdSIsCiAgImluY2x1ZGVfZGVmYXVsdHMiOiB0cnVlCn0K
```

### 3.2 Defaults and replacement

If `probes` is present, it replaces the built-in defaults. If `include_defaults` is `true`, the client prepends the
default probes from [Section 4.3](#43-default-probes) to the server-provided probes.

The combined effective list MUST contain at most 32 probes. If the effective list is empty, the extension is disabled.

The probe configuration is updated only via normal subscription refreshes. A failed subscription refresh keeps the
previously valid configuration. A successful refresh without a valid `profile-probe-config` header disables the
extension.

## 4. Probe Configuration

### 4.1 Example

```json
{
  "version": 1,
  "interval_s": 3600,
  "jitter_pct": 20,
  "report_url": "https://panel.example/api/v1/health-reports",
  "report_token": "dGhpcy1pcy1hbi1leGFtcGxlLXRva2Vu",
  "include_defaults": false,
  "max_concurrency": 4,
  "probes": [
    {
      "id": "gstatic",
      "type": "http",
      "url": "https://www.gstatic.com/generate_204",
      "expect_status": [204],
      "timeout_ms": 5000
    },
    {
      "id": "cloudflare",
      "type": "http",
      "url": "https://cp.cloudflare.com/generate_204",
      "expect_status": [204],
      "timeout_ms": 5000
    }
  ]
}
```

### 4.2 Top-level fields

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `version` | integer | yes | Schema version. MUST be `1`. |
| `interval_s` | integer | yes | Time between probe cycles in seconds. Valid range: 300–86400. Clients MUST clamp values outside this range. |
| `jitter_pct` | integer | no | Randomization applied to the interval, in percent. Range: 0–50. Default: `20`. Clients MUST clamp values outside this range. |
| `report_url` | string | yes | Absolute `https://` URL for report submissions. Maximum 2048 characters. MUST NOT contain userinfo or a fragment. |
| `report_token` | string | yes | Opaque bearer token matching the RFC 6750 `b64token` syntax: 1–512 characters from `ALPHA / DIGIT / "-" / "." / "_" / "~" / "+" / "/"`, optionally followed by `=`. Sent as `Authorization: Bearer <report_token>`. |
| `include_defaults` | boolean | no | Prepend the default probes from [Section 4.3](#43-default-probes). Default: `false`. |
| `max_concurrency` | integer | no | Maximum concurrent probe requests. Range: 1–8. Default: `4`. Clients MUST clamp values outside this range. |
| `probes` | array | no* | Probe objects. Maximum 32 entries, and the combined effective list with defaults MUST NOT exceed 32. *Required when `include_defaults` is not `true`. |

### 4.3 Default probes

Default probes use the reserved ID prefix `default.`. Server-provided probe IDs MUST NOT start with `default.`.

| ID | URL | `expect_status` |
| :--- | :--- | :--- |
| `default.gstatic` | `https://www.gstatic.com/generate_204` | `[204]` |
| `default.cloudflare` | `https://cp.cloudflare.com/generate_204` | `[204]` |
| `default.apple` | `https://captive.apple.com/hotspot-detect.html` | `[200]` |

Default probes use `timeout_ms = 5000`.

### 4.4 Probe object

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `id` | string | yes | Unique identifier matching `^[a-z0-9][a-z0-9._-]{0,31}$` and not starting with `default.`. |
| `type` | string | yes | Probe type. Version 1 defines only `http`. Entries with unknown types MUST be ignored. |
| `url` | string | yes for `http` | Absolute `https://` URL, maximum 1024 characters, without userinfo or fragment. The host MUST NOT be `localhost` or a literal loopback, private, link-local, multicast, or unspecified IP address. |
| `expect_status` | array of integers | yes for `http` | Non-empty array of 1–8 unique HTTP status codes in the range 100–599. |
| `expect_body_sha256` | string | no | 64 lowercase hexadecimal characters. When present, the body is read up to 65536 bytes and its SHA-256 digest MUST match. |
| `timeout_ms` | integer | no | Probe timeout in milliseconds. Range: 1000–15000. Default: `5000`. Clients MUST clamp values outside this range. |

Probes are plain HTTPS `GET` requests without custom headers, cookies, authorization, or a request body. Clients MUST
NOT follow redirects; a `3xx` response is a valid match only when its status code is listed in `expect_status`.

Probe requests MUST NOT contain the subscription token, `report_token`, device identifiers, or any other user-specific
data.

### 4.5 Validation

Clients MUST validate the decoded configuration before using it:

- Invalid probe entries (bad ID, URL, `expect_status`, or `timeout_ms`) MUST be skipped individually.
- If an ID occurs more than once in the effective list, the first valid entry wins.
- Unknown fields and unknown probe types MUST be ignored.
- If no valid probes remain, the extension is disabled.

Invalid or missing probe configuration MUST NOT break subscription parsing or prevent configurations from being used.

## 5. Client Behavior

### 5.1 User consent and control

Advertising the header is not user consent. Clients:

- MUST obtain explicit user consent before the first probe cycle and report submission for a subscription.
- MUST provide a global setting to disable health probes and reporting at any time.
- SHOULD show the report endpoint hostname and what data is sent before consent is requested.
- SHOULD respect user network preferences; for example, skipping cycles on metered networks or when battery saver is
  enabled unless the user permits otherwise.

### 5.2 Schedule

- Each cycle starts after `interval_s` multiplied by a random factor in `[1 - jitter_pct/100, 1 + jitter_pct/100]`.
- The first cycle starts after a randomized delay of at most `interval_s`.
- If the previous cycle is still running, the client MUST NOT start another cycle.
- The client SHOULD persist the last valid probe configuration and schedule across restarts.
- A configuration returned by a successful subscription refresh replaces the stored configuration. An absent or invalid
  header disables the extension. A failed refresh keeps the stored configuration.

### 5.3 Probing

- The client checks configurations from the most recent successful JSON subscription response. `config_index` is the
  zero-based index of the configuration in that response. Clients SHOULD cap the number of checked configurations per
  cycle to 64 and MUST report only configurations that were actually checked.
- Probe traffic MUST be sent through the proxy outbound of the configuration being tested. It MUST NOT fall back to a
  direct connection or be redirected by the user's routing rules.
- For each configuration, the client first establishes a proxy connection and records the transport result. If the
  transport phase fails, the client MUST skip HTTP probes for that configuration and report only the transport failure.
- For each valid probe in the effective list, the client sends an HTTPS `GET` request through the tested configuration,
  verifies TLS, enforces `timeout_ms`, applies the optional body hash check, and records the result.
- The client SHOULD NOT retry a failed probe within the same cycle. One result per probe is reported.
- `latency_ms` for the transport phase is the time until a usable proxy connection is established. `latency_ms` for a
  probe is the time from starting the request until the response status and headers are received.

### 5.4 Reporting

After a cycle completes, the client sends one `POST` request to `report_url` containing the results for that cycle:

- `Content-Type: application/json`
- `Authorization: Bearer <report_token>`
- Optional `Content-Encoding: gzip`
- Request body MUST NOT exceed 262144 bytes uncompressed.
- The client MUST NOT include configuration bodies, UUIDs, keys, credentials, traffic contents, or logs.
- The client MUST NOT follow redirects, so the bearer token is never forwarded to another origin.

Servers respond as follows:

| Response | Client behavior |
| :--- | :--- |
| `200`, `202`, `204` | Report accepted; remove it from the queue. |
| `400`, `401`, `403`, `404`, `413` | Permanent failure; drop the report. |
| `408`, `425`, `429`, `5xx` | Retry with exponential backoff, respecting `Retry-After`. |

The client SHOULD keep a bounded offline queue (for example, at most 16 reports or 24 hours) and MUST discard reports
that exceed the queue limits.

## 6. Report Schema

### 6.1 Example

```json
{
  "schema": 1,
  "reported_at": 1780000000,
  "probe_config_hash": "sha256:<64 lowercase hex characters>",
  "client": {
    "name": "ExampleClient",
    "version": "1.2.3",
    "os": "iOS 18.0"
  },
  "checks": [
    {
      "config_index": 0,
      "remarks": "CONNECT_1",
      "transport": {
        "ok": true,
        "latency_ms": 132
      },
      "probes": [
        {
          "probe_id": "gstatic",
          "ok": true,
          "status": 204,
          "latency_ms": 143
        },
        {
          "probe_id": "cloudflare",
          "ok": false,
          "status": null,
          "latency_ms": 5000,
          "error_code": "timeout"
        }
      ]
    },
    {
      "config_index": 1,
      "remarks": "CONNECT_2",
      "transport": {
        "ok": false,
        "stage": "tls",
        "latency_ms": 812,
        "error_code": "tls_error"
      }
    }
  ]
}
```

### 6.2 Report fields

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `schema` | integer | yes | Report schema version. MUST be `1`. |
| `reported_at` | integer | yes | Unix timestamp in seconds when the report was generated. Advisory; servers SHOULD tolerate clock skew. |
| `probe_config_hash` | string | yes | `sha256:` followed by 64 lowercase hex characters: SHA-256 of the exact decoded JSON bytes received in `profile-probe-config`. |
| `client` | object | yes | `name` and `version` are required strings; `os` is an optional string. |
| `checks` | array | yes | One object per checked configuration. |

Each `checks` element:

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `config_index` | integer | yes | Zero-based index of the configuration in the subscription JSON array. |
| `remarks` | string | no | The configuration's `remarks` value, if present. |
| `transport` | object | yes | Result of establishing the proxy connection. |
| `probes` | array | conditional | Per-probe results. Required when `transport.ok` is `true`; omitted or empty when `transport.ok` is `false`. |

Each `transport` object:

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `ok` | boolean | yes | Whether a usable proxy connection was established. |
| `latency_ms` | integer or null | no | Milliseconds until the proxy connection was established. |
| `stage` | string | when `ok` is `false` | Failure stage: `dns`, `tcp`, `tls`, `proxy`, `timeout`, or `other`. |
| `error_code` | string or null | no | Failure code: `dns_error`, `connect_refused`, `connect_timeout`, `tls_error`, `auth_error`, `proxy_error`, `timeout`, or `other`. |

Each `probes` element:

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `probe_id` | string | yes | The probe's `id` from the effective probe list. |
| `ok` | boolean | yes | Whether the probe succeeded. |
| `status` | integer or null | no | HTTP response status code, if received. |
| `latency_ms` | integer or null | no | Milliseconds until the response status and headers were received. |
| `error_code` | string or null | no | Failure code: `dns_error`, `connect_refused`, `connect_timeout`, `tls_error`, `timeout`, `http_status_mismatch`, `body_mismatch`, `response_too_large`, `redirect`, or `other`. |

The client reports raw results. Interpreting which configurations are considered healthy (for example, quorum rules or
required probes) is the server's responsibility.

## 7. Privacy and Security

### 7.1 Server requirements

- Probe URLs MUST be public, static, generic connectivity-check endpoints. Servers MUST NOT embed user, device, or
  subscription identifiers, tokens, or unique paths or query parameters in probe URLs.
- Servers MUST NOT require cookies, authentication, or custom headers for probes.
- Servers MUST use HTTPS for subscriptions and report endpoints, MUST authenticate reports with `report_token`, and
  MUST rate-limit report submission.
- `report_token` SHOULD be scoped to a single subscription and SHOULD be revocable or rotatable.
- Servers SHOULD document what report data is stored and how long it is retained.
- Reports are advisory and easy to spoof. Servers MUST NOT use them for access control, billing, or quota enforcement.

### 7.2 Client requirements

- Clients MUST obtain explicit user consent and MUST provide an opt-out as described in
  [Section 5.1](#51-user-consent-and-control).
- Clients MUST NOT send anything beyond the report schema in [Section 6](#6-report-schema). In particular, clients MUST
  NOT send configuration bodies, UUIDs, keys, credentials, URLs containing credentials, or traffic contents.
- Clients MUST NOT send `report_token` or the subscription token to probe URLs.
- Clients MUST verify TLS certificates for probe and report connections and MUST NOT follow redirects.
- Clients MUST reject non-HTTPS URLs, URLs containing userinfo, and URLs whose host is `localhost` or a literal
  loopback, private, link-local, multicast, or unspecified IP address.
- Clients MUST enforce the list, timeout, response-size, and request-body limits defined in this specification.

### 7.3 Threat model

The subscription server already controls the proxy configurations delivered to the client. The constraints in this
specification limit what a compromised or malicious server can do with the probe feature: generate a bounded number of
plain HTTPS `GET` requests to public endpoints, receive results tied to configurations it already delivered, and
nothing else. A malicious server can still observe the client's IP address when reports are submitted, as it can when
the subscription is downloaded.

## 8. Versioning and Compatibility

- Configuration schema version is `version`; report schema version is `schema`. Version 1 is defined here.
- A client MUST ignore the extension if `version` is unsupported.
- Unknown fields MUST be ignored. Unknown probe `type` values MUST be skipped.
- Future probe types (for example, `tcp` or `tls`) may be added as new `type` values without changing the header
  format.
- Logs and speed measurements are not part of version 1 and, if standardized, will be separate opt-in extensions.

## 9. References

Normative references:

- [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119) — Key words for use in RFCs to Indicate Requirement Levels
- [RFC 4648](https://www.rfc-editor.org/rfc/rfc4648) — The Base16, Base32, and Base64 Data Encodings
- [RFC 6585](https://www.rfc-editor.org/rfc/rfc6585) — Additional HTTP Status Codes (`429 Too Many Requests`)
- [RFC 6750](https://www.rfc-editor.org/rfc/rfc6750) — The OAuth 2.0 Authorization Framework: Bearer Token Usage
- [RFC 8259](https://www.rfc-editor.org/rfc/rfc8259) — The JavaScript Object Notation (JSON) Data Interchange Format
- [RFC 8470](https://www.rfc-editor.org/rfc/rfc8470) — Using Early Data in HTTP (`425 Too Early`)
- [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) — HTTP Semantics (methods, status codes, `Retry-After`, `Content-Encoding`)
