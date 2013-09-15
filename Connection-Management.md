By default Reel handles the entire lifecycle of a connection for you:

```ruby
Reel::Server.run('127.0.0.1', 3000) do |connection|
  # BUT WHAT HAPPENS IF IT EXPLODES???
  connection.each_request do |request|
    request.respond :ok, "hello, world!"
  end
end
```

Reel will automatically detect when connections snap shut or otherwise have I/O errors and terminate them for you. It also will ordinarily close the connection sockets automatically, meaning there's no need to manually call `#close` on a `Reel::Connection` since `Reel::Server` will take care of that for you.