# Languages and translating

All texts of EasyNasVideosViewer live in plain text files, one per language:

- `app/src/main/assets/lang/en.lang`: English (the base; every text must be here)
- `app/src/main/assets/lang/nl.lang`: Nederlands

## The format

```
# A comment
@code = nl
@name = Nederlands

setting.resume = Verder waar je was
error.nas_not_reachable = NAS niet bereikbaar
player.end_of_video = Einde video: {action}
```

- One text per line: `key = text`. Change only the part after `=`; the key on the left is what the app looks up.
- `{something}` is filled in by the app (a name, a number, a folder). Keep it, but you may move it within the sentence.
- `\n` starts a new line.
- A key that a file does not have shows the English text, so a file may be incomplete.
- Spaces at the start or end of a text are dropped. If a value has to go next to the text, use a `{placeholder}`.

## Change texts on the phone

Settings → Appearance → **Language files**:

1. **Save the … language file** writes a complete file for the current language.
2. Edit it in any text editor.
3. **Load a language file** reads it back. The changed texts show straight away.

The app also reads every `.lang` file in `Android/data/app.easynas.videos/files/lang` when it starts (handy over USB). Loaded files change the built-in texts one key at a time; **Remove loaded language files** goes back to the built-in ones.

## Add a language

1. Copy `en.lang` to, for example, `de.lang`.
2. Set `@code = de` and `@name = Deutsch`.
3. Translate the texts.
4. Load it on the phone (above), or put it in `app/src/main/assets/lang` to build it into the app.

The new language appears under Settings → Appearance → Language. With **Follow phone**, the app picks it when the phone is set to that language.

## Tips and what's new

The `welcome.*` and `tip.*` keys are the start screen. `welcome.new_text` lists what changed in the current version; change it with every release. A line starting with `•` and `
` between the lines gives a list.

## Checks

`./gradlew testDebugUnitTest` (LangTest) checks that:
- every key used in the code is in `en.lang`;
- every built-in language has exactly the same keys as English, with the same `{placeholders}`;
- no text needs a space at its start or end.
- every line is a `key = text`, a comment or empty: a text never spans two lines (use `
`).
