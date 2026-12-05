# Runtime configuration

A single TOML file, managed by the CLI. Changes are validated before they are applied, so a typo cannot leave a server unmonitored.

## Location

/etc/brasier/config.toml

## Manage it

sudo brasier config get
sudo brasier config set sample.interval 30s
sudo brasier config validate
sudo brasier config edit

## Common settings

KeyDefaultMeaning

cloud.enabledtrueConnect to Brasier Cloud
sample.interval15sResource sampling period
buffer.max64MBLocal buffer while offline
access.levelobserveLocal ceiling on actions
redact.extra[]Additional patterns to strip

> Validate before restartconfig set validates and writes atomically. A file edited by hand is not applied until config validate passes and the service restarts.
