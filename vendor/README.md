# Deep Field browser assets

The static site serves these files directly. No package installation is required to run it.

- Archivo and Newsreader are the Latin standard normal WOFF2 files from Fontsource Variable 5.3.1.
- IBM Plex Mono is the Latin 400 normal WOFF2 file from Fontsource 5.3.2.
- The Three.js 0.186.1 bundle contains the exports used by the Earth renderer. To reproduce it, run the following from the repository root with npm and Bash.

```bash
build=$(mktemp -d)
npm install --prefix "$build" three@0.186.1 esbuild@0.28.2
exports=$(grep -oE 'THREE\.[A-Za-z0-9_]+' index.html | sort -u | cut -c7- | paste -sd,)
echo "export { $exports } from 'three';" > "$build/entry.js"
"$build/node_modules/.bin/esbuild" "$build/entry.js" --bundle --minify --format=esm --outfile=vendor/three.js
```

Each library's license is included alongside its assets. The fallback image in `tex/earth.webp` is a static render of the site's Earth shader and existing textures.

## Sky catalog

`stars.js` contains the 25,723 entries through visual magnitude 7.5 from [D3-Celestial stars.8.json](https://github.com/ofrohn/d3-celestial/blob/master/data/stars.8.json). The four values per star are right ascension and declination in degrees, visual magnitude and B−V colour index rounded to two decimals. Missing colour indices use 0.45. The source catalog is Anderson & Francis (2012), XHIP, VizieR V/137D. See `stars-LICENSE` for the D3-Celestial terms.

## Planetary flybys

The Mars, Jupiter and Saturn surface maps come from CelestiaContent. See
`planets-LICENSE` for source credits and terms. The corresponding WebP files
are fallback renders from the site's planet shader. The solar system and
nearest-star diagrams are illustrative. The travel readout interpolates between
rounded distances, with a logarithmic scale outside the solar system.
