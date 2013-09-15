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

### Constructing Responses

There are three valid method signatures for constructing a response:

#### Shorthand (status only)

```ruby
Reel::Response.new(:ok)
```

or with an integer status code:

```ruby
Reel::Response.new(200)
```

