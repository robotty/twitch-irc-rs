# twitch-irc-rs

[![Rust CI status](https://github.com/robotty/twitch-irc-rs/workflows/Rust/badge.svg)](https://github.com/robotty/twitch-irc-rs/actions)
[![Crates.io](https://img.shields.io/crates/v/twitch-irc)](https://crates.io/crates/twitch-irc)
[![Docs.rs](https://docs.rs/twitch-irc/badge.svg)](https://docs.rs/twitch-irc)

This is a client library to interface with [Twitch](https://www.twitch.tv/) chat.

This library is async and runs using the `tokio` runtime.

Example usage (This is the `simple_listener` example, see `examples/simple_listener.rs` and run it with `cargo run --example simple_listener`):

```rust
use twitch_irc::login::StaticLoginCredentials;
use twitch_irc::TwitchIRCClient;
use twitch_irc::{ClientConfig, SecureTCPTransport};

#[tokio::main]
pub async fn main() {
    // default configuration is to join chat as anonymous.
    let config = ClientConfig::default();
    let (mut incoming_messages, client) =
        TwitchIRCClient::<SecureTCPTransport, StaticLoginCredentials>::new(config);

    // first thing you should do: start consuming incoming messages,
    // otherwise they will back up.
    let join_handle = tokio::spawn(async move {
        while let Some(message) = incoming_messages.recv().await {
            println!("Received message: {:?}", message);
        }
    });

    // join a channel
    // This function only returns an error if the passed channel login name is malformed,
    // so in this simple case where the channel name is hardcoded we can ignore the potential
    // error with `unwrap`.
    client.join("sodapoppin".to_owned()).unwrap();

    // keep the tokio executor alive.
    // If you return instead of waiting the background task will exit.
    join_handle.await.unwrap();
}
```

Check out the [documentation on docs.rs](https://docs.rs/twitch-irc) for more details.

## Post-Quantum TLS

By default, `twitch-irc` enables `transport-tcp` and `transport-tcp-native-tls`, which delegates TLS to the operating system's native TLS stack. Post-quantum support with `native-tls` depends on the host OS (for example, it requires OpenSSL 3.5+ on Linux and is unavailable on macOS due to the deprecated Secure Transport API).

**Recommendation:** For consistent post-quantum hybrid key exchange (`X25519MLKEM768` via `rustls >= 0.23.48` and `aws-lc-rs`), disable default features and enable the `rustls` feature flags instead:

```toml
[dependencies]
twitch-irc = { version = "6", default-features = false, features = ["transport-tcp-rustls-native-roots"] }
```

Use `transport-tcp-rustls-webpki-roots` to embed Mozilla's root certificates instead of using the OS certificate store, and pick the matching `transport-ws-rustls-*` and/or `refreshing-token-rustls-*` features if you use WebSockets or `RefreshingLoginCredentials`.

If your application needs a different `rustls` cryptographic provider (such as `rustls-graviola` or a FIPS-validated provider), you can still install it at startup via `rustls::crypto::CryptoProvider::install_default()`. Note that `rustls` 0.23.48 deprecated the `ring` provider and `ring` does not support post-quantum key exchange.

> **Note:** In the next breaking release (`v7.0.0`), the default TLS backend will change from `native-tls` to `rustls`, and the TLS feature flags will be reorganized into an orthogonal, additive architecture (decoupling transports, TLS backend/root store, and `rustls` crypto provider selection without mutually exclusive feature conflicts).
