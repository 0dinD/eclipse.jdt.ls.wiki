The current implementation of JDT.LS supports most of [Language Server Protocol v3](https://github.com/Microsoft/language-server-protocol/blob/master/protocol.md), as described below : 

| Message| Supported |
| --------- | --- |
| [↩️ initialize](https://github.com/Microsoft/language-server-protocol/blob/master/versions/protocol-2-x.md#initialize)| &#10004; |
| [↩️ shutdown](https://github.com/Microsoft/language-server-protocol/blob/master/versions/protocol-2-x.md#shutdown) | &#10004; |
| [➡️ exit](https://github.com/Microsoft/language-server-protocol/blob/master/versions/protocol-2-x.md#exit) | &#10004; |
| [➡️ $/cancelRequest](https://github.com/Microsoft/language-server-protocol/blob/master/versions/protocol-2-x.md#cancelRequest) | &#10004; |
| [⬅️ window/showMessage](https://github.com/Microsoft/language-server-protocol/blob/master/versions/protocol-2-x.md#window_showMessage) | &#10004; |
| [↪️ window/showMessageRequest](https://github.com/Microsoft/language-server-protocol/blob/master/versions/protocol-2-x.md#window_showMessageRequest) | &#10004; |
| [⬅️ window/logMessage](https://github.com/Microsoft/language-server-protocol/blob/master/versions/protocol-2-x.md#window_logMessage) | &#10004; |
| [⬅️ telemetry/event](https://github.com/Microsoft/language-server-protocol/blob/master/versions/protocol-2-x.md#telemetry_event) | &#10008; |
| [➡️ window/didChangeConfiguration](https://github.com/Microsoft/language-server-protocol/blob/master/versions/protocol-2-x.md#window_didChangeConfiguration) | &#10004; |
| [➡️ window/didChangeWatchedFiles](https://github.com/Microsoft/language-server-protocol/blob/master/versions/protocol-2-x.md#window_didChangeWatchedFiles) | &#10004; |
| [⬅️ textDocument/publishDiagnostics ](https://github.com/Microsoft/language-server-protocol/blob/master/versions/protocol-2-x.md#textDocument_publishDiagnostics) | &#10004; |
| [➡️ textDocument/didChange ](https://github.com/Microsoft/language-server-protocol/blob/master/versions/protocol-2-x.md#textDocument_didChange) | &#10004; |
| [➡️ textDocument/didClose ](https://github.com/Microsoft/language-server-protocol/blob/master/versions/protocol-2-x.md#textDocument_didClose) | &#10004; |
| [➡️ textDocument/didOpen ](https://github.com/Microsoft/language-server-protocol/blob/master/versions/protocol-2-x.md#textDocument_didOpen) | &#10004; |
| [➡️ textDocument/didSave ](https://github.com/Microsoft/language-server-protocol/blob/master/versions/protocol-2-x.md#textDocument_didSave) | &#10004; |
| [↩️ textDocument/completion ](https://github.com/Microsoft/language-server-protocol/blob/master/versions/protocol-2-x.md#textDocument_completion) | &#10004; |
| [↩️ completionItem/resolve ](https://github.com/Microsoft/language-server-protocol/blob/master/versions/protocol-2-x.md#completionItem_resolve) | &#10004; |
| [↩️ textDocument/hover ](https://github.com/Microsoft/language-server-protocol/blob/master/versions/protocol-2-x.md#textDocument_hover) | &#10004; |
| [↩️ textDocument/signatureHelp ](https://github.com/Microsoft/language-server-protocol/blob/master/versions/protocol-2-x.md#textDocument_signatureHelp) | &#10004; |
| [↩️ textDocument/references ](https://github.com/Microsoft/language-server-protocol/blob/master/versions/protocol-2-x.md#textDocument_references) | &#10004; |
| [↩️ textDocument/documentHighlight ](https://github.com/Microsoft/language-server-protocol/blob/master/versions/protocol-2-x.md#textDocument_documentHighlight) | &#10004; |
| [↩️ textDocument/documentSymbol ](https://github.com/Microsoft/language-server-protocol/blob/master/versions/protocol-2-x.md#textDocument_documentSymbol) | &#10004; |
| [↩️ textDocument/formatting ](https://github.com/Microsoft/language-server-protocol/blob/master/versions/protocol-2-x.md#textDocument_formatting) | &#10004; |
| [↩️ textDocument/rangeFormatting ](https://github.com/Microsoft/language-server-protocol/blob/master/versions/protocol-2-x.md#textDocument_rangeFormatting) | &#10004; |
| [↩️ textDocument/onTypeFormatting ](https://github.com/Microsoft/language-server-protocol/blob/master/versions/protocol-2-x.md#textDocument_onTypeFormatting) | &#10008; |
| [↩️ textDocument/definition ](https://github.com/Microsoft/language-server-protocol/blob/master/versions/protocol-2-x.md#textDocument_definition) | &#10004; |
| [↩️ textDocument/codeAction ](https://github.com/Microsoft/language-server-protocol/blob/master/versions/protocol-2-x.md#textDocument_codeAction) | &#10004; |
| [↩️ textDocument/codeLens ](https://github.com/Microsoft/language-server-protocol/blob/master/versions/protocol-2-x.md#textDocument_codeLens) | &#10004; |
| [↩️ codeLens/resolve ](https://github.com/Microsoft/language-server-protocol/blob/master/versions/protocol-2-x.md#codeLens_resolve) | &#10004; |
| [↩️ textDocument/documentLink ](https://github.com/Microsoft/language-server-protocol/blob/master/versions/protocol-2-x.md#textDocument_documentLink) | &#10004; |
| [↩️ documentLink/resolve ](https://github.com/Microsoft/language-server-protocol/blob/master/versions/protocol-2-x.md#documentLink_resolve) | &#10004; |
| [↩️ textDocument/rename ](https://github.com/Microsoft/language-server-protocol/blob/master/versions/protocol-2-x.md#textDocument_rename) | &#10004; |


The [initialize](https://github.com/Microsoft/language-server-protocol/blob/master/versions/protocol-2-x.md#initialize) request recognizes the following options ([initializationOptions](https://github.com/redhat-developer/vscode-java/blob/master/src/extension.ts#L54)):

- bundles - a list of Java LS extensions
- workspaceFolders - a list of workspace folders
- settings - Java LS configuration settings - [Java LS configuration](https://github.com/redhat-developer/vscode-java/blob/master/package.json#L54)


But JDT.LS also enhances the default Language Server Protocol by [adding specific messages](JDT-LS-Extensions)