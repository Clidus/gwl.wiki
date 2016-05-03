[Giant Bomb](http://www.giantbomb.com/api/) rate limit their API, so GWL is designed to cache data and periodicly update it, rather than make live requests. The exception to this is search, which is currently always a live request.

Giant Bomb say...

```
We restrict the number of requests made per user/hour. We officially support 200 requests per resource, per hour. In addition, we implement velocity detection to prevent malicious use. If too many requests are made per second, you may receive temporary blocks to resources. These features are included to help keep the API healthy for all of our users. If you have a question regarding rate limiting, please comment in our API Developer forum. It is suggested that you cache responses in your app to prevent duplicated requests from making unique requests.
```