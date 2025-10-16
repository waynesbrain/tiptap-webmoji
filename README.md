# tiptap-webmoji

An emoji extension for tiptap compatible with emoji data from
[webmoji](https://npmjs.com/package/webmoji).

This package uses and re-exports the `EmojiItem` type from `webmoji`, but it
does NOT load any data from `webmoji` by default or depend on it at runtime.

## Bundle size

| Export | size     | gzip    | Description                  |
| ------ | -------- | ------- | ---------------------------- |
| `.`    | 19.50 kB | 4.88 kB | `Emoji` node type extension. |

## Usage

```ts
import { Emoji } from "tiptap-webmoji";
import { emojis } from "webmoji/data";

// In your e.g. SimpleEditor component:

useEditor({
  extensions: [
    StarterKit.configure({ ... }),
    Emoji.configure({ emojis }),
  ],
  ...
});
```

## History

### v3.7.0

- Forked from
  [@tiptap/extension-emoji v3.7.0](https://github.com/ueberdosis/tiptap/tree/v3.7.0/packages/extension-emoji)
- Removed emojibase related code (`src/generate.ts`).
- Integrated [webmoji v3.0.0](https://npmjs.com/package/webmoji)
- Setup vite library build.
