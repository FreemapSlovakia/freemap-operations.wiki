# Generovanie dlaždíc Ortofotomozaika SR

1. Stiahnúť časti Slovenska z https://www.geoportal.sk/sk/udaje/ortofotomozaika/ a rozbaliť do jedného adresára
1. Vygenerovať vrt: `gdalbuildvrt -allow_projection_difference sk.vrt *.tif`
1. Pripraviť si sýstém na presnú reprojekciu z S-JTSK: https://www.geoportal.sk/files/gz/s-jtsk_jtsk03_v_qgis.pdf
1. Vygenerovať reprojektnutý GeoTIFF optimalizovaný pre Z19 (pixel-aligned): `gdalwarp -s_srs 'EPSG:5514' -t_srs 'EPSG:3857' -ct "+proj=pipeline +step +inv +proj=krovak +lat_0=49.5 +lon_0=24.8333333333333 +alpha=30.2881397527778 +k=0.9999 +x_0=0 +y_0=0 +ellps=bessel +step +inv +proj=hgridshift +grids=Slovakia_JTSK03_to_JTSK.gsb +step +proj=krovak +lat_0=49.5 +lon_0=24.8333333333333 +alpha=30.2881397527778 +k=0.9999 +x_0=0 +y_0=0 +ellps=bessel +step +inv +proj=krovak +lat_0=49.5 +lon_0=24.8333333333333 +alpha=30.2881397527778 +k=0.9999 +x_0=0 +y_0=0 +ellps=bessel +step +proj=push +v_3 +step +proj=cart +ellps=bessel +step +proj=helmert +x=485.021 +y=169.465 +z=483.839 +rx=-7.786342 +ry=-4.397554 +rz=-4.102655 +s=0 +convention=coordinate_frame +step +inv +proj=cart +ellps=WGS84 +step +proj=pop +v_3 +step +proj=webmerc +lat_0=0 +lon_0=0 +x_0=0 +y_0=0 +ellps=WGS84" -co JPEG_QUALITY=95 -co COMPRESS=JPEG -co PHOTOMETRIC=YCBCR -co NUM_THREADS=24 -co TILED=YES -co BIGTIFF=YES -wo NUM_THREADS=ALL_CPUS -multi -r bilinear -te 1873395.12623 6061762.09114 2512485.11972 6380198.75097 -ts 2140416 106--xyz6496 sk.vrt ../sk-wrapped.tif`
1. Voliteľne orezať: Orezanie: https://groups.google.com/g/osm_sk/c/po6X5eMkxUI (TODO pridať do repozitára vygenerovaný shapefile na orezanie a príkazy)
1. Vygenerovať tiles: `gdal2tiles.py -r bilinear -z 0-19 --xyz -x --processes=24 -n -w none sk-wrapped.tif ofmozaika`

Postup aj s poznámkami je spomenutý na https://groups.google.com/g/osm_sk/c/W3Ayv1OflF4/m/zOJk9kWxAAAJ
