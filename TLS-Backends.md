To make HTTPS requests an HTTP client needs to use an SSL/TLS client to establish secure socket connections with the server and validate server certificates. In Isahc, TLS support is provided by curl, which itself has a pluggable TLS system which supports multiple TLS client implementations, or "backends".

By default, Isahc compiles with a bundled version of curl with [rustls](https://github.com/rustls/rustls) as the TLS backend. Nowadays, this is a good default for most applications, as rustls is easy to compile, portable, and Rust-native. Using crate features, you also have the option of selecting alternative TLS backends.

**Note:** If the `static-curl` crate feature is disabled, then Isahc will link to the system-provided installation of curl if available. When using the system-provided installation of curl, the TLS engine will be decided for you based on how the system install was configured and cannot be changed.

## rustls

[rustls](https://github.com/rustls/rustls) is a modern alternative TLS library which is written in Rust. Using rustls has several benefits:

- rustls can easily be compiled for many platforms without any extra configuration. A project using Isahc with rustls might be more portable, and using the same TLS engine across all platforms might make supporting the project easier.
- Since it is written in Rust, rustls can be easier to compile without dealing with system dependencies.
- You can avoid OpenSSL which sometimes has weird bugs, compilation issues, or security vulnerabilities.

Using rustls is not without its drawbacks and may not be desirable for all cases:

- rustls intentionally does not support older, less secure versions of SSL/TLS and certain other TLS features. If for some reason you must support these features in your application then rustls will not work for you.
- rustls is always statically linked, so if a security patch needs to be pushed for a TLS vulnerability then you can't rely on your operating system to automatically apply such updates; you'll have to recompile your applications with a newer version of rustls and push application updates individually.

By default, rustls will use the platform-native trust store for determining which certificate authorities to trust. Alternatively, you can configure Isahc to bundle a set of certificates from [webpki-root-certs](https://crates.io/crates/webpki-root-certs) into the final application. This has its own pros and cons, which are noted in Isahc's documentation.

## Native TLS

You can also use Isahc with the native TLS backend for the target platform. For example, when targeting Windows the native "schannel" APIs are used, on macOS Apple's Secure Transport library is used, and on other Unix-like systems OpenSSL is used.