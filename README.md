# Didula Samaraweera’s homepage

The site is static HTML and CSS with local fonts and a portrait. The deployable files are in `dist/`.

## Preview

```sh
python3 -m http.server 8000 --bind 127.0.0.1 --directory dist
```

Open [localhost:8000](http://localhost:8000). You can also open `dist/index.html` directly in a browser.

## Edit

- Update the bio, news, publication entries, and links in `dist/index.html`.
- Include the verified venue rank when mentioning a publication. Use [ICORE](https://portal.core.edu.au/) ranks `A*`, `A`, or `B` for conferences where applicable and the [SCImago](https://www.scimagojr.com/) quartile for journals, such as `Q1`. Mark standalone preprints `Unranked`.
- Adjust layout and colors in `dist/style.css`.
- Replace `dist/assets/didula-thavisha.jpg` to update the portrait.

The initial bio uses the [Choreo Labs team profile](https://choreolabs.com/about/team/didula-samaraweera). The portrait comes from the [public GitHub profile](https://github.com/DidulaThavisha). The fonts are included under their respective SIL Open Font Licenses in `dist/assets/`.
