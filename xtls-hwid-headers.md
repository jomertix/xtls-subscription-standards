# Device Info Headers Specification

When a subscription is requested, the client sends a set of HTTP headers that provide information about the device. These headers help the server identify and adapt to the client environment.

#### 1.1 x-hwid

> `x-hwid`: string  
> Unique device identifier (maximum length: 36 characters).


**Example**:

```
x-hwid: 4139def9-6877-4771-b313-49e3119ba158
```

This header is required.

* * *

#### 1.2 x-device-os

> `x-device-os`: string  
> Specifies the operating system of the device on which the client is running.


**Example**:

```
x-device-os: iOS
```
This header is optional.

***

#### 1.3 x-ver-os

> `x-ver-os`: string  
> The version of the device's operating system.


**Example**:

```
x-ver-os: 17.3.1
```

This header is optional.

* * *

#### 1.4 x-device-model

> `x-device-model`: string  
> The model name or identifier of the client device.


**Example**:

```
x-device-model: iPhone 15
```

This header is optional.
