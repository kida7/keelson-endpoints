# keelson-endpoints

Where the Keelson Store client finds its server.

- `endpoints.json`: the current addresses. `serial` only ever goes up.
- `endpoints.json.sig`: a detached Ed25519 signature (base64, one line) of the text `keelson-endpoints-v1` + a newline + the exact bytes of `endpoints.json`, made with the
  Store's release key. **Not published yet.** A client must ignore `endpoints.json` unless this signature
  verifies against a release public key it already carries, and unless `serial` is not lower than the last
  one it accepted.

No client reads this repository yet (Keelson Store up to 1.0.19 uses the address compiled into it). The first
client that does will use, in this order: its last accepted copy, this file, the compiled-in address.

Raw URL: `https://raw.githubusercontent.com/kida7/keelson-endpoints/main/endpoints.json`
