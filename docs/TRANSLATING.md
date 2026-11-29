# Languages and translating

EasyNasVideosViewer comes in **English** and **Dutch** (Nederlands). Every text in the app comes from a plain text file, one per language. You can change any text, or add a language of your own, without any tools: a phone and a text editor are enough.

## Get a language file

Pick one of these:

- **In the app:** Settings → Appearance → **Language files** → **Save the … language file**. You get a complete file for the language the app shows now, with every text in it.
- **From a release:** every [release](https://github.com/ericbruggema/EasyNasVideosViewer/releases/latest) has `en.lang` and `nl.lang` next to the APK.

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
- `\n` starts a new line. A text always stays on one line in the file.
- Lines starting with `#` are comments.
- `@code` is the language code (`en`, `nl`, `de`, `fr`…) and `@name` the name shown in the app.
- A key that a file does not have shows the English text, so a file may be incomplete.
- Spaces at the start or end of a text are dropped.

Save the file as plain text in UTF-8 (most editors do this by default).

## Change texts on the phone

Settings → Appearance → **Language files**:

1. **Save the … language file** writes a complete file for the current language.
2. Edit it in any text editor.
3. **Load a language file** reads it back. The changed texts show straight away.

The app also reads every `.lang` file in `Android/data/app.easynas.videos/files/lang` when it starts, which is handy over USB. Loaded files change the built-in texts one key at a time, so a file with only the texts you changed is fine too. **Remove loaded language files** goes back to the built-in texts.

## Add a language

1. Save the English file from the app (or download `en.lang` from a release) and rename it, for example to `de.lang`.
2. Set `@code = de` and `@name = Deutsch`.
3. Translate the texts after `=`. Untranslated lines can stay English or be removed.
4. Load it in the app (above).

The new language appears under Settings → Appearance → **Language**. With **Follow phone**, the app picks it when the phone is set to that language.

## Share your translation

Made a translation others could use? Open an [issue](https://github.com/ericbruggema/EasyNasVideosViewer/issues) and attach the `.lang` file. It may be built into a next version.
