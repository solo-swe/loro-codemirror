# Codemirror Binding for Loro

> This is solo-swe's fork of [`loro-dev/loro-codemirror`](https://github.com/loro-dev/loro-codemirror), published as
> [`@solo-swe/loro-codemirror`](https://www.npmjs.com/package/@solo-swe/loro-codemirror). It is upstream's code with
> regression tests for upstream's fixes #19 and #23, released before upstream releases them. Fixes go upstream as pull
> requests. MIT licensed, as upstream ([LICENSE](LICENSE)).

- Sync document state with Loro
- Sync cursors with Loro's Awareness and
  [Cursor](https://loro.dev/docs/tutorial/cursor)
- Undo/Redo in collaborative editing

## Usage

```ts
import { EditorState } from "@codemirror/state";
import { EditorView } from "@codemirror/view";
import { LoroExtensions } from "@solo-swe/loro-codemirror";
import { EphemeralStore, LoroDoc, UndoManager } from "loro-crdt";

const doc = new LoroDoc();
const ephemeral = new EphemeralStore();
const undoManager = new UndoManager(doc, {});

new EditorView({
    state: EditorState.create({
        extensions: [
            // ... other extensions
            LoroExtensions(
                doc,
                // optional LoroEphemeralPlugin
                {
                    ephemeral,
                    user: { name: "Bob", colorClassName: "user1" },
                },
                // optional LoroUndoPlugin
                undoManager,
            ),
        ],
    }),
    parent: document.querySelector("#editor")!,
});
```

You can find the example
[here](https://github.com/loro-dev/loro-codemirror/tree/main/example).
