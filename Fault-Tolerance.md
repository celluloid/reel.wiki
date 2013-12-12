**NOTE**: due to a bug, [Reel does not reboot properly on OS X on a crash](https://github.com/celluloid/reel/issues/92)

Celluloid includes a [supervision framework][celluloid-supervisors] for automatically restarting actors that crash. 

[celluloid-supervisors]: https://github.com/celluloid/celluloid/wiki/Supervisors

To use this feature, we call the `#supervise` method on `Reel::Server`. This method comes from Celluloid and is available on all Celluloid actors (including subclasses of Reel::Server):

```ruby
require 'reel'

supervisor = Reel::Server::HTTP.supervise('127.0.0.1', 3000) do |connection|
  connection.each_request do |request|
    request.respond :ok, "hello, world!"
  end
end

begin
  sleep
rescue Interrupt
  supervisor.terminate
end
```

For more information on Celluloid's `#supervise` method, please see the [Celluloid source code's implementation of #supervise](https://github.com/celluloid/celluloid/blob/master/lib/celluloid.rb#L199)