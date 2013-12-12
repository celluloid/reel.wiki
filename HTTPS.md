*See also: [Reel::Server::SSL Yardoc](http://rubydoc.info/github/celluloid/reel/master/Reel/Server::SSL)*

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

Reel::Server::SSL.run("127.0.0.1", 3000, ssl_options) do |connection|
  connection.each_request do |request|
    request.respond :ok, "hello, world!"
  end
end
```

#### SSL Options

The following options are currently supported:

* `:cert`: (String) the SSL certificate for this particular server. This file also needs to contain any intermediate certs needed to reach a trust root concatenated together with it.
* `:key`: (String) the SSL private key associated with the above SSL certificate.

#### Validating HTTPS client certs (Mutual Authentication)

Reel does not presently support validation of HTTPS client certificates. If you'd like support for this [swing by issue #94: HTTPS client certificate validation](https://github.com/celluloid/reel/issues/94).