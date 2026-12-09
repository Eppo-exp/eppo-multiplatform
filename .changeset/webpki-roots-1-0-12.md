---
"eppo_core": patch
"python-sdk": patch
"ruby-sdk": patch
"elixir-sdk": patch
---

`eppo_core` now requires reqwest 0.12.16 or later in the 0.12 series and `webpki-roots` 1.0.12 or later in the 1.x series for its rustls TLS client. The root updates remove CAs that Mozilla no longer trusts for TLS.
