# imagehive-data

Data files published as release assets. Nothing in this repository is code.

## gazetteer.bin

A table of places for turning a latitude and longitude into a country, its
first-level region and a town, without a network connection:

- every country GeoNames lists, with its land outline from Natural Earth's
  1:50m Admin 0 countries;
- every first-level administrative region GeoNames lists (`admin1CodesASCII.txt`);
- every populated place GeoNames lists in `cities500.txt` (places of 500 or more
  inhabitants, and the seats of administrative divisions), without historical,
  abandoned, destroyed and religious places, each city district linked to its
  city;
- for each place its GeoNames name and, where GeoNames has them, its German and
  English names.

The file is serialized with [postcard](https://crates.io/crates/postcard) 1.x.
Each release names the day its inputs were downloaded and lists the SHA-256 of
the file.

## Sources and licences

- **GeoNames** — <https://www.geonames.org>, the dump files `cities500.txt`,
  `admin1CodesASCII.txt`, `countryInfo.txt` and `alternateNamesV2.txt` from
  <https://download.geonames.org/export/dump/>. Licensed under
  [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/)
  (CC BY 4.0). The table is derived from them: rows are selected, reduced to
  the columns above, and city districts are linked to their cities.
- **Natural Earth** — <https://www.naturalearthdata.com>, `ne_50m_admin_0_countries`
  from <https://github.com/nvkelso/natural-earth-vector> at tag `v5.1.2`. Public
  domain. Outlines are stored as single-precision coordinates; land Natural
  Earth gives no ISO country code is left out.

`gazetteer.bin` is licensed under CC BY 4.0 as a derivative of the GeoNames data.
