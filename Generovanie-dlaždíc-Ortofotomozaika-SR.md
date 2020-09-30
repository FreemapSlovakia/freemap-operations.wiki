1. Stiahnúť časti Slovenska z https://www.geoportal.sk/sk/udaje/ortofotomozaika/ a rozbaliť do jedného adresára
1. Vygenerovať vrt: `gdalbuildvrt -allow_projection_difference sk.vrt *.tif`
1. Pripraviť si sýstém na presnú reprojekciu z S-JTSK: https://www.geoportal.sk/files/gz/s-jtsk_jtsk03_v_qgis.pdf
1. Vygenerovať reprojektnutý GeoTIFF optimalizovaný pre Z19 (pixel-aligned): `gdalwarp -s_srs 'EPSG:5514' -t_srs 'EPSG:3857' -ct "+proj=pipeline +step +inv +proj=krovak +lat_0=49.5 +lon_0=24.8333333333333 +alpha=30.2881397527778 +k=0.9999 +x_0=0 +y_0=0 +ellps=bessel +step +inv +proj=hgridshift +grids=Slovakia_JTSK03_to_JTSK.gsb +step +proj=krovak +lat_0=49.5 +lon_0=24.8333333333333 +alpha=30.2881397527778 +k=0.9999 +x_0=0 +y_0=0 +ellps=bessel +step +inv +proj=krovak +lat_0=49.5 +lon_0=24.8333333333333 +alpha=30.2881397527778 +k=0.9999 +x_0=0 +y_0=0 +ellps=bessel +step +proj=push +v_3 +step +proj=cart +ellps=bessel +step +proj=helmert +x=485.021 +y=169.465 +z=483.839 +rx=-7.786342 +ry=-4.397554 +rz=-4.102655 +s=0 +convention=coordinate_frame +step +inv +proj=cart +ellps=WGS84 +step +proj=pop +v_3 +step +proj=webmerc +lat_0=0 +lon_0=0 +x_0=0 +y_0=0 +ellps=WGS84" -co JPEG_QUALITY=95 -co COMPRESS=JPEG -co PHOTOMETRIC=YCBCR -co NUM_THREADS=24 -co TILED=YES -co BIGTIFF=YES -wo NUM_THREADS=ALL_CPUS -multi -r bilinear -te 1873395.1262413848 6061762.091127617 2512485.1197337434 6380199.049545804 -ts 2140416 1066497 sk.vrt ../sk-wrapped.tif`
1. Voliteľne orezať: Orezanie: https://groups.google.com/g/osm_sk/c/po6X5eMkxUI (TODO pridať do repozitára vygenerovaný shapefile na orezanie a príkazy)
1. Vygenerovať tiles: `gdal2tiles.py -r average -z 0-19 --xyz -x --processes=$(getconf _NPROCESSORS_ONLN) -n -w none sk-wrapped.tif ofmozaika`

Postup vypočítania parametrov `-te` a `-ts` pre zvolenú oblasť:
1. Na https://tools.geofabrik.de/calc/#type=geofabrik_standard&bbox=16.828995,47.72824,22.570038,49.616939&tab=1&proj=EPSG:3857 si zvoľte želanú oblasť a skopírujte údaje z poľa _Simple copy_. Príklad: `1873395 6061762 2512486 6380199`
1. Spustite skript `computeTeTs.js [zoom] [minX] [minY] [maxX] [maxY]`. Príklad: `node computeTeTs.js 19 1873395 6061762 2512485 6380199`

Skript `computeTeTs.js`:
```javascript
const earthRadius = 6378137;

const circ = earthRadius * Math.PI * 2;

const zoom = process.argv[2];

const pixels = Math.pow(2, zoom) * 256;

const meterToPixel = circ / pixels;

const bboxPixels = process.argv
  .slice(3)
  .map(m => Number(m))
  .map(m => Math.round(m / meterToPixel));

const bbox = bboxPixels.map(m => m * meterToPixel);

console.log(`-te ${bbox.join(' ')} -ts ${bboxPixels[2] - bboxPixels[0]} ${bboxPixels[3] - bboxPixels[1]}`);
```

Nejaké poznámky sú spomenuté aj na https://groups.google.com/g/osm_sk/c/W3Ayv1OflF4/m/zOJk9kWxAAAJ.