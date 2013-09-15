*See also: [Reel::Request](http://rubydoc.info/github/celluloid/reel/master/Reel/Response) and [Reel::RequestMixin](http://rubydoc.info/github/celluloid/reel/master/Reel/RequestMixin) Yardocs*

`Reel::Request` objects represent an incoming HTTP request from a client. The following methods can be used to obtain the request properties:

#### HTTP method

```
>> request.method
=> "GET"
```

#### Requested URL

```
>> request.url
=> "/foobar?baz=quux"
```

#### Requested URI (as a Ruby URI object)

```
>> request.uri
=> #<URI::Generic:0x007ff70b8ba588 URL:/foobar?baz=quux>
```

#### Requested path (without query string)

```
>> request.path
=> "/foobar"
```

#### Requested query string

```
>> request.query_string
=> "baz=quux"
```

#### Request headers

```
>> request.headers
=> {"User-Agent"=>
  "curl/7.24.0 (x86_64-apple-darwin12.0) libcurl/7.24.0 OpenSSL/0.9.8x zlib/1.2.5",
 "Host"=>"localhost:3000",
 "Accept"=>"*/*"}

# shorthand
>> request["Host"] 
=> "localhost:3000"
```

#### HTTP version requested

```
>> request.version
=> "1.1"
```

#### Request body

```
>> request.body
=> #<Reel::RequestBody:3fd5a89e1cc8 @streaming=false>
```

### Using Reel::RequestBodies

*See also: [Reel::RequestBody](http://rubydoc.info/github/celluloid/reel/master/Reel/RequestBody)*