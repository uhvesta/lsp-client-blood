# lsp-client-blood

Fast, lightweight [Language Server Protocol (LSP)](https://microsoft.github.io/language-server-protocol/) client library for Blood.

## Features

- **Incremental `textDocument/didChange` sync (`Client.sync_range` / `incremental_change`)**: sends only the changed line range to range-capable servers (`textDocumentSync.change == 2`), falling back cleanly to full-document sync for `didOpen` or full-sync servers.
- **Fast UTF-16 conversion (`to_utf16` / `from_utf16`)**: ASCII fast path with exact UTF-8 surrogate-pair handling for 4-byte Unicode characters.
- **Transport-agnostic `Client.start`**: pass any `std.sys.Command` (local binary, SSH wrapper, container), with optional URI prefix rewriting (`near`) for remote workspaces.
- **Complete editor feature set**: `initialize`/`initialized`/`shutdown`/`exit`, `didOpen`/`didChange`/`didSave`, `publishDiagnostics`, `completion`, `definition`, `hover`, `references`, `prepareCallHierarchy` + `incomingCalls`/`outgoingCalls`, `rename` (`documentChanges` & `changes`), and server-initiated `workspace/configuration` replies.

## Usage

```blood
Package {
    name: "my_editor"
    version: "0.1.0"
    deps: [
        Dep { name: "lsp", source: .Git { url: "https://github.com/uhvesta/lsp-client-blood.git", rev: "<rev>" }, caps: [.Process] }
    ]
}
```
