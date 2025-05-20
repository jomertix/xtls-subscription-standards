# JSON Subscription Specification

### 1.1 General Structure

A **subscription** is defined as a JSON array of connection objects. Each object represents a complete, valid configuration based on the xray-core specification, and may include additional fields described in this document.

> **The HTTP response that delivers the subscription must include the header:**  
> `Content-Type: application/json`  
> This ensures that the client correctly interprets the response body as a JSON structure.

The client application must expect the subscription to be structured as follows:

```json
[
    {/* Configuration 1 */},
    {/* Configuration 2 */},
    {/* Configuration 3 */}
]
```

> ⚠️ **Note:** Configuration parameters defined within each connection object override any default values or global client settings.

**Example:**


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

* * *

### 1.2 Connection Object

As we defined earlier, this array includes at least one or more elements. In our agreement, each individual element is a separate, isolated connection. Each element (connection) must comply with the requirements set forth in the xray-core documentation.

**Example:**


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

* * *

### 1.2.1 `remarks` Field

To improve user experience, each element of the configuration array can contain a `remark` field:

> `remarks`: string  
> Connection name

Each connection object may include a `remarks` field to provide a human-readable label for the client UI.

> ⚠️ **Note:** If this parameter is present, the proxy client must set the corresponding connection name in the GUI.

> ⚠️ **Note:** If this parameter is absent or its value is declared as `NULL`, the client is free to set the connection name at its own discretion.