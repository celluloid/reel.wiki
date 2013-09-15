*See also: [Reel::Request](http://rubydoc.info/github/celluloid/reel/master/Reel/Response) and [Reel::RequestMixin](http://rubydoc.info/github/celluloid/reel/master/Reel/RequestMixin) Yardocs*

`Reel::Request` objects represent an incoming HTTP request from a client:

```
#<Reel::Request GET / HTTP/1.1 @headers={"User-Agent"=>"curl/7.24.0 (x86_64-apple-darwin12.0) libcurl/7.24.0 OpenSSL/0.9.8x zlib/1.2.5", "Host"=>"localhost:3000", "Accept"=>"*/*"}>
```