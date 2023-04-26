TO DO:
- Obtener datos historicos que hacen falta en "Flares DB".
- Comparar el flujo de mayo 2017 de GOES 15 (flares-goes-x-ray-unified) y GOES 16 (https://data.ngdc.noaa.gov/platforms/solar-space-observing-satellites/goes/goes16/l2/data/xrsf-l2-flsum_science/)
- Corregir el flujo de GOES 1-15 (dividir entre .7) para crear flares-goes-xray-unified-fixed
- Añadir DTSN para cada fulguración (agregar columna disk_complexity)
- Dockerizar el servicio (va funcionar para goes-R)