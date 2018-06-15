The main problem, I suppose, is that geometries entry in DB (mapit_geometry -> polygon) is configured with SRID 27700. To change the value in column execute:
SELECT UpdateGeometrySRID('mapit_geometry','polygon',4326);

After this all geometries should be reloaded in DB