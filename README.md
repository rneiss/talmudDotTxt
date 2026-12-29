# Torah.txt: Mishnah, Talmud and Chasidus

Jewish texts, plain and simple: <https://rneiss.github.io/talmudDotTxt/>

The Mishnah and the Babylonian Talmud, vocalized and in English, with commentaries, and books of Chasidus, many of them only in Hebrew, in plain HTML and CSS with no JavaScript. It is the companion of [torahDotTxt](https://github.com/rneiss/torahDotTxt), which has the Tanakh and Midrash.

## Building

The scripts, styles, About page and pictures are in torahDotTxt. Clone both repositories side by side, then run these from this folder:

```bash
python3 ../torahDotTxt/fetch.py    # download the texts into cache/
python3 ../torahDotTxt/build.py    # write the site to dist/
```

Changes to the scripts or styles in torahDotTxt reach this site by themselves: every three hours it checks whether torahDotTxt has changed, and rebuilds if so. To update it right away, use **Run workflow** in the Actions tab.

## Changing things

- `config.toml`: the site's name, address and list of tractates (the Mishnah's are named `mishnah-...`, plus `pirkei-avot`)
- `books/*.toml`: the commentaries for each tractate and the exact version of each text

## Texts and licenses

The texts come from the [Sefaria export](https://github.com/Sefaria/Sefaria-Export) and are not stored in this repository. Each has its own license, listed on the site under [Versions and licenses](https://rneiss.github.io/talmudDotTxt/credits.html). Some do not allow commercial use.

## License

The settings in this repository are under the [MIT License](LICENSE), copyright (c) 2026 Russel Neiss. The scripts and styles are in [torahDotTxt](https://github.com/rneiss/torahDotTxt#license), under the same license. It does not cover the texts, as explained above.
