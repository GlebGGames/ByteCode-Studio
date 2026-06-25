# ByteCode Studio v1.0

ByteCode Studio is a lightweight utility for generating BCTUIDs and BC‑Tokens and inspecting UTF‑8 byte representations of text. It’s designed for developers working on custom languages, embedded systems, and data encoding experiments.

> ⚠️ **Security Notice:** ByteCode Studio is intended for demonstration, testing, and development purposes only. It is not secure for storing passwords, access tokens, or any sensitive data. Do not rely on BCTUID/BC‑Token formats for protecting confidential information.

## Key Features

- **BCTUID Generation**: Convert text messages into a single large integer where each byte corresponds to a character code.
- **BC‑Token Support**: Prepare data using the BC‑Token format as an offline data transmission alternative.
- **UTF‑8 Byte Visualization**: See exactly how strings (including Cyrillic characters) are encoded in UTF‑8 as byte sequences (e.g., Cyrillic letters appear as two‑byte pairs starting with 0xD0 or 0xD1).
- **Adaptive UI**: The interface scales smoothly with window resizing using Anchor/Dock layouts; the output area expands to use available space.
- **Clean Output Formatting**: Uses text markers (`[OK]`, `[ERROR]`, etc.) instead of relying on colored emoji, ensuring consistent readability across all Windows versions.
- **Copy Functionality**: Quickly copy generated BCTUIDs, BC‑Tokens, or byte sequences to the clipboard with basic validation and user feedback.

## How to Use

1. Enter your text in the input field.
2. Click the appropriate button to generate a BCTUID, BC‑Token, or view UTF‑8 bytes.
3. Review the output in the resizable text area.
4. Use the “Copy” button to copy the result to your clipboard.

## Building and Running

- Requires **.NET 6.0 or later**.
- To build from source: open `ByteCodeStudio.sln` in Visual Studio and build in **Release** configuration.
- For a ready‑to‑run version, download the precompiled executable from the Releases page.

## Notes

- Cyrillic and other non‑ASCII characters are handled via standard UTF‑8 encoding; each such character is represented by 2–4 bytes.
- The tool does not store or transmit data over a network; all operations are performed locally.
