# Jewish FOMO: the dedications

The Jewish FOMO app shows a dedication at the top of its home page. It reads the words from
[`dedications.json`](dedications.json) in this repository.

**To change it:** open [the file's edit page](https://github.com/YosiDov/jewish-fomo-dedications/edit/main/dedications.json),
change the words between the quotation marks, and press **Commit changes**. Phones show the change when the app is
opened, at most six hours later.

- `"standing"` is the everyday dedication, shown on every day that has none of its own.
- `"dedications"` holds the ones for a single Hebrew date.

## One dedication for a date

```json
{
  "date": "14 Shevat 5787",
  "html": "<b>לעילוי נשמת</b><br>שרה בת אברהם ע״ה",
  "lang": "he",
  "link": "https://example.org",
  "background": "#F7F3EA",
  "background2": "#E8DDC5",
  "color": "#1A1F4D",
  "size": 16,
  "image": "https://example.org/logo.png"
}
```

- `date`: the day in digits, the month (Tishrei, Cheshvan, Kislev, Tevet, Shevat, Adar, Adar I, Adar II, Nisan, Iyar,
  Sivan, Tammuz, Av, Elul, or in Hebrew) and the Hebrew year. Without the year it comes back every year, like a
  yahrzeit. It shows from sunset the evening before. In a year with two Adars, a yearly *Adar* is shown in Adar I and a
  yearly *Adar II* in the second.
- `text` for plain words, or `html` for simple HTML: `<b>`, `<i>`, `<u>`, `<br>`, `<big>`, `<small>`,
  `<font color="#8A5D0C">`, `<a href="https://…">`. 600 characters at most.
- `lang`: the words' language (`he`, `en`, `es`, …), for their direction and letters.
- Everything else is optional: `link` (opened when the dedication is tapped), `background`, `background2` (a gradient),
  `color`, `size` (12 to 22) and `image` (a small picture, `https://`, 400 KB at most).

When two fall on the same day, the first one in the file is shown. If the file has a mistake in it, the phones keep
the last good copy.
