### Q: Is there a "reel" command line application I can use to launch a web server, like "unicorn" or "puma"?

A: Yes, but it doesn't come in the Reel gem. [You're looking for the `reel-rack` application, which comes in the Reel::Rack gem][reel-rack].

[reel-rack]: https://github.com/celluloid/reel-rack

### Q: How does Reel compare to Puma?

A: [Puma][puma] is an awesome Ruby web server and we definitely recommend you give it a try! In many regards Puma and Reel share a similar design. We would break down the main differences as follows:

* **Puma**: Rack-native, great for deploying Rails/Rack applications
* **Reel**: Celluloid::IO native, "evented", favors streaming/WebSockets use, works great in Celluloid-based apps

[puma]: http://puma.io/