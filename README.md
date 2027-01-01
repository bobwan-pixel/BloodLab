# BloodLab

A cybersecurity-themed dashboard prototype and Blood language experiment.

## Project structure
- src/: Blood source for core log classification and unit tests.
- web/: Browser interface built with HTML, CSS and JavaScript.

Transparency: the current browser UI is not written in Blood. Blood is used for the analysis core; the web folder provides the preview interface. The browser analyzer is demo-mode and not a production detection engine.

## Features
- Responsive dark security dashboard
- Demo log analyzer
- File integrity workflow preview
- Blood source and tests

## Run Blood
Install the toolchain from https://blood-lang.org/ then run blood check and blood test in this directory. Blood is pre-alpha and its APIs may change.

## Safety
Demo results are illustrative. Do not upload secrets or real incident logs to a public demo. No network scanning, exploitation, persistence or destructive actions are included. Do not use unaudited cryptography or TLS implementations in production.

## License
MIT
