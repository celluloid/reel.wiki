Reel exposes a low-level Ruby API which is great for high-performance applications. If you're looking to use Reel directly as a web server in the same way you would use Unicorn or Puma, you probably want to take a look at [Reel::Rack](https://github.com/celluloid/reel-rack).

### Reel Hello World

Here is a minimal example of how to create a simple "Hello World" web server with Reel:

```ruby
require 'reel'

Reel::Server.run('127.0.0.1', 3000) do |connection|
  connection.each_request do |request|
    request.respond :ok, "hello, world!"
  end
end
```

Let's look at each of the parts of this and what they do:

```ruby
require 'reel'`
```

This pulls in the following dependencies:

* [Celluloid][celluloid]: a concurrent object framework for Ruby based on the Actor Model. Reel servers are implemented as Celluloid actors. Each one is a concurrent object running in its own thread.
* [Celluloid::IO][celluloid-io]: event-driven I/O for Celluloid. Like EventMachine or Node.js, but uses Fibers in place of callbacks, and can communicate seamlessly with other Celluloid actors. Internally Celluloid::IO uses a [nio4r](https://github.com/celluloid/nio4r)-based reactor that can thunk to high performance system calls like epoll and kqueue which can handle waiting on large numbers of file descriptors from a single thread. This means Reel is a great fit for servers that handle large numbers of idle connections, such as streaming or Websockets servers.

Reel is implemented as a Celluloid actor, and uses Celluloid::IO.