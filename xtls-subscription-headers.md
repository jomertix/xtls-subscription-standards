# Headers Specification

The article is organized into two sections: the first details the HTTP headers the client sends when performing a subscription-retrieval request, and the second lists the headers the server returns in its response, which may include additional meta-information headers allowing the user interface and client behavior to be extended without modifying the configuration file itself.

## 1 Client Request Headers

#### 1.1 User-Agent

The `User-Agent` header identifies the client application making the request to help servers tailor responses or analytics. It’s recommended to follow the product/version syntax and include your app’s name, version, and OS details in the parentheses for clarity and compatibility. For more details, see the [User-Agent header on MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/User-Agent)

## 2 Server Response Headers

#### 2.1 content-disposition

This header is primarily intended for web browsers and similar clients that render or download content directly. It instructs the browser to prompt the user to download the file with a suggested filename. However, application-level clients (such as mobile or desktop apps) typically do not need to use or rely on this header — they should handle filenames and downloads programmatically. Therefore, `content-disposition` is mostly relevant in HTTP contexts involving human interaction, such as when a user clicks a download link in a browser.

This header is required.

***

#### 2.2 content-type

The `content-type` header indicates the media type of the resource being sent. It helps the client understand how to process the content (e.g., application/json, text/plain, and etc.).

This header is required.

***

#### 2.3 profile-title

> `profile-title`: string  
> Profile name in base64 UTF8 encoding

**Example**:

```
profile-title: base64:0YXRg9C5
```

Note:  
If this header is present, the client should set this value as the name of the subscription/group in the GUI.

Note:  
If the value of this header is `NULL`, the client can set the name of the subscription/group at its own discretion.

This header is preferably required.

***

#### 2.4 profile-update-interval

> `profile-update-interval`: int  
> Automatic configuration file update interval in hours

**Example**:

```
profile-update-interval: 1
```

Note:  
If this header is present, the client should set this automatic update interval for the subscription.

Note:  
If the header is absent, the client is free to set the value at its own discretion.

This header is preferably required.

***

#### 2.5 subscription-userinfo

Information about the group's traffic and expiration date. Each field is optional. For **Example**, if the upload field is missing, the client application should not display it. The same rule applies to any other field.

Supported fields:  
`upload` – number of bytes uploaded  
`download` – number of bytes downloaded  
`total` – total number of bytes  
`expire` – date in Unix timestamp format (note: `0` does not mean “unlimited” or anything similar. `0` is a technically valid timestamp that refers to 00:00:00 UTC on January 1, 1970. In this case, the absence of the `expire` field means that the subscription has no expiration date.)

**Example**:

```
subscription-userinfo: upload=0; download=4460105213; total=2147483648; expire=1710442799
```

This header is preferably required.

***

#### 2.6 profile-web-page-url

Header containing the subscription link

**Example**:

```
profile-web-page-url: https://example.com/sub
```

This header is optional.

***

#### 2.7 announce

> announce: string  
> Announce in base64 UTF8 encoding

The `announce` header is used to announce, broadcast an event, action, or deliver any other text message.

This header is optional.


**Example**:

```
announce: base64:0JLQn9CdINCd0JAg0KLQldCb0JXQktCY0JfQntCgINCh0KDQntCn0J3Qng==
```

This header is optional.

***

#### 2.8 support-url

A link to the support or help page.

**Example**:

> `support-url`: https://example.com/faq

This header is optional.

***

#### 2.9 profile-probe-config

Optional header carrying a Base64-encoded JSON health probe configuration and report settings. It is defined in the
[Health Probes Specification](xtls-health-probes.md).

This header is optional.

