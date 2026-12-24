# ff3-beta-android

Remote switches for the FF3 Android Beta (read by `BetaGate.java`).

- `enabled`: false locks every Beta and shows `message`.
- `min_beta`: Betas with a lower number lock and show `min_beta_message`.
- `beta-channel-<name>.json`: the switch of a private test. That test runs only while its file is there and `enabled`.
