# Geodaten

## OpenStreetMap
© OpenStreetMap-Mitwirkende, extrahiert am 07.12.2026 mit der OSM 0.6 Map API.
Lizenz: Open Database License 1.0 (ODbL).
https://www.openstreetmap.org/copyright
https://opendatacommons.org/licenses/odbl/1-0/
BBOX der Rohdaten: 8.498°–8.534° E, 47.342°–47.375° N. Lokale Kartengrenzen siehe map-Datensatz.
Die lokale Datenbank ist eine abgeleitete, komprimierte Datenbank und unter ODbL verfügbar.

## swisstopo
© Bundesamt für Landestopografie swisstopo.
SwissALTI3D, 2 m GeoTIFF-Kacheln, 8-m-Abtastung: https://data.geo.admin.ch/api/stac/v0.9/collections/ch.swisstopo.swissalti3d
SWISSIMAGE Luftbilder (WMTS 21781, Matrix 23, 2 m/Pixel, Stand Abruf 07.12.2026): https://wmts.geo.admin.ch/1.0.0/ch.swisstopo.swissimage/
Nutzungsbedingungen: https://www.swisstopo.admin.ch/de/nutzungsbedingungen-kostenlose-geodaten-und-geodienste
Aerial und terrain sind vom abgeleiteten OSM-Strassennetz getrennte, eigenständige Rasterdaten.

## Reproduktion
Die jeweiligen Skripte in scripts/ dokumentieren Projektion, Höhenabtastung, Export der node-via-Abbiegebeschränkungen und Luftbildabruf. Die manifest.json listet die aufzureihenden Binärteile auf. Map und terrain sind gzip-komprimierte JSON-Daten, aerial ist JPEG.
