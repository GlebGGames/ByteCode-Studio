ByteCode Studio is a lightweight utility for generating BCTUIDs and BC‑Tokens and inspecting UTF‑8 byte representations of text. It’s designed for developers working on custom languages, embedded systems, and data encoding experiments.

> ⚠️ **Security Notice:** ByteCode Studio is intended for demonstration, testing, and development purposes only. It is not secure for storing passwords, access tokens, or any sensitive data. Do not rely on BCTUID/BC‑Token formats for protecting confidential information.
## ⚠️ Important: Download the ZIP, not the MSI

To avoid Windows Defender warnings, please download the **portable ZIP version** instead of the `.msi` installer.

- `.msi` files are more likely to be flagged by antivirus software because they’re installers.
- The ZIP contains a ready‑to‑run `.exe` — no installation needed.
- Even the `.exe` might trigger a Windows Defender warning because the app isn’t digitally signed. This is normal for self‑built tools and doesn’t mean it’s unsafe.

**Recommended action:**  
1. Download the `ByteCodeStudio_v1.0.zip` file from the Releases page.  
2. Extract it to any folder.  
3. Right‑click `ByteCodeStudio.exe` → **Run anyway** if Windows shows a warning.  

The program runs locally and does not send any data over the network. The source code is available in this repository for full transparency.

## Key Features

- **BCTUID Generation**: Convert text messages into a single large integer where each byte corresponds to a character code.
- **BC‑Token Support**: Prepare data using the BC‑Token format as an offline data transmission alternative.
- **UTF‑8 Byte Visualization**: See exactly how strings (including Cyrillic characters) are encoded in UTF‑8 as byte sequences (e.g., Cyrillic letters appear as two‑byte pairs starting with 0xD0 or 0xD1).
- **Adaptive UI**: The interface scales smoothly with window resizing using Anchor/Dock layouts; the output area expands to use available space.
- **Copy Functionality**: Quickly copy generated BCTUIDs, BC‑Tokens, or byte sequences to the clipboard with basic validation and user feedback.

## How to Use

1. Enter your text in the input field.
2. Click the appropriate button to generate a BCTUID, BC‑Token, or view UTF‑8 bytes.
3. Review the output in the resizable text area.
4. Use the “Copy” button to copy the result to your clipboard.

## Notes

- Cyrillic and other non‑ASCII characters are handled via standard UTF‑8 encoding; each such character is represented by 2–4 bytes.
- The tool does not store or transmit data over a network; all operations are performed locally.

## Transparency & Trust

ByteCode Studio is an unsigned, self-built utility:
- **No network activity**: it never connects to the internet or sends data.
- **Local-only**: all BCTUID/BC‑Token generation and UTF‑8 conversion happen on your machine.
- **Open source**: the full source code is available in this repository. If you’re concerned, you can build the executable yourself from the source.
