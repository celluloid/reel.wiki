*See also: [Reel::SSlServer Yardoc](http://rubydoc.info/github/celluloid/reel/master/Reel/SSLServer)*

Reel supports Transport Layer Encryption (TLS) via [Ruby's OpenSSL][openssl] binding on MRI/Rubinius and the [jruby-openssl][jruby-openssl] gem on JRuby (which is based on [BouncyCastle][bouncycastle])

[openssl]: http://ruby-doc.org/stdlib-2.0/libdoc/openssl/rdoc/OpenSSL.html
[jruby-openssl]: https://github.com/jruby/jruby/tree/master/maven/gems/jruby-openssl
[bouncycastle]: http://www.bouncycastle.org/

The `Reel::SSLServer` class provides an HTTPS-enabled version of the `Reel::Server` class, with largely the same API but a few different options:

```ruby
require 'reel'

ssl_options = {
  :cert => File.read("server.crt")
  :key  => File.read("server.key")
}

Reel::SSLServer.run("127.0.0.1", 3000, ssl_options) do |connection|
  connection.each_request do |request|
    request.respond :ok, "hello, world!"
  end
end
```