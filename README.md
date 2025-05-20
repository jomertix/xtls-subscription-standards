# XRAY Subscription Proposal

# Xray-JSON Subscription

Dear members of our large community!  
I invite you to an open discussion regarding the Xray-JSON Subscription.

## 0\. Abstract

Significant time has passed since the introduction of the V2ray-link standard for distributing configurations. With the global adoption of xray-core, there is a need for a more flexible and convenient way to distribute configurations for connecting to proxy services.

The growing popularity of XTLS has led to an increase in the number of sellers and, consequently, their clients. Unfortunately, the technical expertise of these clients varies greatly, requiring more attention to certain configuration parameters to ensure the security of the proxy server.

In particular, we are talking about providing routing, DNS, and other settings. Currently, each client-side proxy application defines its own way of providing additional instructions and parameters, which negatively impacts the overall user experience.

This document proposes to structure and generalize existing solutions to this problem into an agreement for representing subscriptions in JSON format.

We will cover the key principles, requirements, and usage examples of this configuration distribution format, and define the behavior of client-side proxy applications when encountering this method of configuration distribution.

## 1\. Agreement

First, we need to define the basic rules, without which further agreement is invalid.

### 1.1 Use of HTTPS

The client application can only process this type of subscription if it was received over an encrypted channel. If the proxy client receives such content in plain text, it must return an error.

### 1.2 Case Sensitivity

All parameter names and string literals within the subscription content must be case-sensitive.

## 2\. Overview

### 2.1 General Representation

In this agreement, we define a subscription (or group) as an array of connections in text form, where each element of the array is a fully valid JSON configuration based on the xray-core documentation, with the inclusion of several additional fields in each array element.

The general appearance of the subscription (group) provided to the proxy client should be as follows:

```json
[
    {/* Configuration 1 */},
    {/* Configuration 2 */},
    {/* Configuration 3 */}
]
```

Note:  
Core settings passed in the JSON configuration have higher priority than settings defined in the proxy application.

EXAMPLE

```json
[
    {
        "remarks": "CONNECT_1" ,
        "dns": {},
        "routing": {},
        "inbounds": [],
        "outbounds": [],
        // ... (Other configuration parameters) 
    },
    {
        "remarks": "CONNECT_2" ,
        "dns": {},
        "routing": {},
        "inbounds": [],
        "outbounds": [],
        // ... (Other configuration parameters) 
    }	
]
```

### 2.2 Connection

As we defined earlier, this array includes at least one or more elements. In our agreement, each individual element is a separate, isolated connection. Each element (connection) must comply with the requirements set forth in the xray-core documentation.

EXAMPLE

```json
{
    "remarks":"Connect1",
    "routing": {
        "rules": [
            {
                "ip": [
                    "geoip:cn"
                ],
                "outboundTag": "direct"
            }
        ]
    },
    "inbounds": [
        {
            "listen": "127.0.0.1",
            "port": 10808,
            "protocol": "socks"
        },
        {
            "listen": "127.0.0.1",
            "port": 10809,
            "protocol": "http"
        }
    ],
    "outbounds": [
        {
            "protocol": "vless",
            "settings": {
                "vnext": [
                    {
                        "address": "",
                        "port": 443,
                        "users": [
                            {
                                "id": "name", 
                                "encryption": "none",
                                "flow": "xtls-rprx-vision"
                            }
                        ]
                    }
                ]
            },
            "streamSettings": {
                "network": "tcp",
                "security": "reality",
                "realitySettings": {
                    "fingerprint": "chrome",
                    "serverName": "www.lovelive-anime.jp", 
                    "publicKey": "Z84J2IelR9ch3k8VtlVhhs5ycBUlXA7wHBWcBrjqnAw", 
                    "shortId": "6ba85179e30d4fc2" 
                }
            },
            "tag": "proxy"
        },
        {
            "protocol": "freedom",
            "tag": "direct"
        }
    ]
}
```

#### 2.2.1 REMARK Field

To improve user experience, each element of the configuration array can contain a `remark` field:

> `remarks`: string  
> Connection name

Note:  
If this parameter is present, the proxy client must set the corresponding connection name in the GUI.

Note:  
If this parameter is absent or its value is declared as `NULL`, the client is free to set the connection name at its own discretion.

### 3. Meta-information

Along with the configuration file itself, the client can receive the following headers to represent additional meta-information:

#### 3.1 profile-title

> `profile-title`: string  
> Profile name in base64 UTF8 encoding

Example:

```
profile-title: base64:0YXRg9C5
```

Note:  
If this header is present, the client should set this value as the name of the subscription/group in the GUI.

Note:  
If the value of this header is `NULL`, the client can set the name of the subscription/group at its own discretion.

#### 3.2 profile-update-interval

> `profile-update-interval`: int  
> Automatic configuration file update interval in hours

Example:

```
profile-update-interval: 1
```

Note:  
If this header is present, the client should set this automatic update interval for the subscription.

Note:  
If the header is absent, the client is free to set the value at its own discretion.

#### 3.3 subscription-userinfo

Information about the group's traffic and expiration date. Each field is optional. For example, if the upload field is missing, the client application should not display it. The same rule applies to any other field.

Supported fields:  
`upload` – number of bytes uploaded  
`download` – number of bytes downloaded  
`total` – total number of bytes  
`expire` – date in Unix timestamp format (note: `0` does not mean “unlimited” or anything similar. `0` is a technically valid timestamp that refers to 00:00:00 UTC on January 1, 1970. In this case, the absence of the `expire` field means that the subscription has no expiration date.)

Example:

```
subscription-userinfo: upload=0; download=4460105213; total=2147483648; expire=1710442799
```

#### 3.4 profile-web-page-url

Header containing the subscription link

Example:

```
profile-web-page-url: https://example.com/sub
```

#### 3.5 announce

> announce: string  
> Announce in base64 UTF8 encoding

The `announce` header is used to announce, broadcast an event, action, or deliver any other text message.

Example:

```
announce: base64:0JLQn9CdINCd0JAg0KLQldCb0JXQktCY0JfQntCgINCh0KDQntCn0J3Qng==
```