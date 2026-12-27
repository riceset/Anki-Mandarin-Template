<h1 align="center">Anki Mandarin Template</h1>

<p align="center"><b><i>A minimal Hanzi flashcard layout with Zhuyin readings for Anki.</i></b></p>

<p align="center"><img src="https://github.com/riceset/Anki-Mandarin-Template/assets/48802655/4870f64b-d71c-4481-8e39-f7789cfe89eb" alt="Historical original animated demonstration of the Mandarin card template"></p>

*Original demonstration; a new capture in Anki was not available.*

## How the card works

The front displays the Hanzi. The back displays ruby-annotated Bopomofo, the definition, and optional sound. The note type can also store Pinyin fields for use with Chinese Support, even though the checked-in back template displays the Bopomofo reading.

| Field | Example |
| --- | --- |
| Hanzi | 你好 |
| Definition | Hello; hi |
| Bopomofo | ㄋㄧˇ ㄏㄠˇ |
| Pinyin | nǐ hǎo |
| Ruby (Bopomofo) | Hanzi with Zhuyin annotations |
| Ruby (Pinyin) | Hanzi with Pinyin annotations |
| Sound | Optional audio |

The actual back template includes:

```html
<div class="prettify-field prettify-field--front">
    {{Ruby (Bopomofo)}}
</div>
```

## Install

1. Create an Anki note type with the seven field names in the table.
2. Paste [theme/front.html](theme/front.html) into Front Template, [theme/back.html](theme/back.html) into Back Template, and [theme/style.css](theme/style.css) into Styling.
3. Use the [Chinese Support add-on](https://ankiweb.net/shared/info/1752008591) to populate reading fields.

The project historically documented Anki 2.1.0–2.1.66 and 23.10+. Current desktop and mobile compatibility is not verified. The template references optional local custom fonts; fallback appearance can differ by device.
