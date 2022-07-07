## Requirements
* Rate limiter should accurately limit excessive requests
* Rate limiter should not slow down HTTP response times
* Rate limiter should be memory efficient
* Rate limiter can be shared across multiple servers
* Rate limiter must show exceptions to end users when requests are throttled
* Rate limiter must be fault tolerant

## High-level Design
> The high-level design uses a basic **client** and **server** model for communication. It does not describe rate limiting rules, how rejected requests are handled or how to distribute the rate limiter across a network.

![High level design for Rate Limiter](https://github.com/mpolizzotti/system-design/blob/main/rate-limiter/rate.limiter.high.level.png)

## Detailed Design
_Coming Soon_


