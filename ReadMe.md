# Franklin T9 Unlock

A responsive Franklin T9 carrier unlock code generator available as a web page and an Android app.

Use this project only with devices you own or are authorized to unlock.

## Features

- Generates the unlock code from a 15-digit IMEI
- Validates IMEI input
- Copies the generated code to the clipboard
- Responsive desktop and mobile interface
- Standalone HTML, CSS, and JavaScript website
- Android app wrapper for local use
- GitHub Codespaces configuration for building the Android APK

## Project Structure

```text
.
|-- franklin-unlock/
|   |-- index.html
|   |-- styles.css
|   |-- script.js
|   |-- manifest.json
|   `-- favicon.ico
|-- franklin-unlock-android/
|   `-- app/src/main/
|       |-- assets/
|       |-- kotlin/
|       |-- res/
|       `-- AndroidManifest.xml
|-- .devcontainer/
`-- README.md
