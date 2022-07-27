## Requirements
* Rate limiter should accurately limit excessive requests
* Rate limiter should not slow down HTTP response times
* Rate limiter should be memory efficient
* Rate limiter can be shared across multiple servers
* Rate limiter should scale to millions of users
* Rate limiter must show exceptions to end users when requests are throttled
* Rate limiter must be fault tolerant

## High-level Design
> The high-level design uses a basic **client** and **server** model for communication. It does not describe rate limiting rules, how rejected requests are handled or how to distribute the rate limiter across a network.

![High level design for Rate Limiter](https://github.com/mpolizzotti/system-design/blob/main/rate-limiter/rate.limiter.high.level.png)

## Detailed Design
![Detailed design for Rate Limiter](https://github.com/mpolizzotti/system-design/blob/main/rate-limiter/rate.limiter.detailed.png)

### Rate Limiter Middleware
- Use **multiple Rate Limiter Servers** to support millions of users.
- Use **token bucket** algorithm since it is memory efficient and allows a burst of traffic for short periods.
- Use a **Stateless Architecture**. API request can be sent to any Rate Limiter Server, which fetches state from a shared data store (Redis)

### NoSql Rules Database
- The NoSql Rules database stores **Rate Limiting Rules**.
- Rate Limiting Rules take the form of `yaml` or `json` documents and can be stored in a document store such as MongoDB.
- A NoSql document store is chosen as it is easy to scale and rating limiting rules can be represented as documents.
- Use **Replication** to insure better performance, reliability and high availability.

### Cached Rules
- A cache tier is put into place to support better system performance, reduce database workloads and provide the ability to scale the cache tier independently.
- A cache tier is added as rate limiting rules are more frequently read then modified.
- Data is generated and copied to other servers with **Cache Replication** so it can grow in size and in transactional capacity.
- ❓ What strategies are used to keep caches in sync?

### Redis Cache
- A Redis cache (shared data store) tier is put into place to store shared state (i.e., counter, timestamp).
- Use **Replication** to insure better performance, reliability and high availability.
- ❓ What are the best approaches to solving race conditions that can happen when updating your redis cache in a distributed system? Check out the following:
    - [Scaling your API with rate limiters](https://stripe.com/blog/rate-limiters)
    - [Scaling your API with rate limiters (Code Samples)](https://gist.github.com/ptarjan/e38f45f2dfe601419ca3af937fff574d)
    - [Better Rate Limiting with Redis Sorted Sets](https://engineering.classdojo.com/blog/2015/02/06/rolling-rate-limiter/)

## General Questions
1. ❓ System design books and online courses wrap some software components such as the **Rate Limiter Middleware** servers and the **Api Servers** in a dashed or dotted box. Does this represent auto-scaling? If not, what does it represent?
1. ❓ What are the best approaches for keeping data stores and caches in sync in a distributed system? How is this done across regions?
1. ❓ When to use sharding vs replication?
