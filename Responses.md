*See also: [Reel::Response Yardoc](http://rubydoc.info/github/celluloid/reel/master/Reel/Response)*

The `Reel::Response` class handles sending a response back to a client. You should always send a response by calling the `#response` method of a `Reel::Request`:

```ruby
connection.each_request do |request|
  request.respond :ok, "hello, world!"
end
```

This is shorthand for:

```ruby
connection.each_request do |request|
  request.respond Reel::Response.new(:ok, "hello, world!")
end
```

## Constructing Responses

There are four valid method signatures for constructing a response:

### Shorthand (status only)

```ruby
Reel::Response.new(:ok)
```

or with an integer status code:

```ruby
Reel::Response.new(200)
```

### Status and Headers

If the second parameter is a `Hash`, it will be treated as the response headers:

```ruby
Reel::Response.new(:found, {Location: "/elsewhere/"})
```

**NOTE**: This method allows a streaming body to be supplied after-the-fact. See "Chunked Streaming" section below.

### Status and Body

If the second parameter is a `String` or an `Enumerable` (which *isn't* a `Hash`) it will be treated as the body.

`String` example:

```ruby
Reel::Response.new(:ok, "Hello, World")
```

`Enumerable` example:

```ruby
Reel::Response.new(:ok, ["Hello", "World"])
```

### Status, Headers, and Body

You can specify all three as a `Symbol/Integer` status, `Hash` of headers, and a `String` or `Enumerable` body:

```ruby
Reel::Response.new(:ok, {"content-type" => "application/json"}, "['mmmkay']")
```