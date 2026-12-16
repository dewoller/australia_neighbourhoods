# Australia Land Use Summary

The land-use profile surrounding a neighbourhood is a determinant of health and associated with socioeconomic outcomes. In Australia, there is no national publicly available dataset detailing the land-use profile surrounding residential neighbourhoods. Using PostGIS a centroid was placed in every Australian Bureau of Statistics (ABS) defined Mesh Block (MB) – the smallest geographical structure in Australian geography which details the category of land-use (i.e. residential, parkland, commercial, industrial etc.). Each MB was assigned a remoteness classification and socioeconomic status, as defined by the ABS. After a buffer based on a radius of 400 metres, 1-kilometre, 2-kilometres, and 5-kilometres was calculated around each centroid, the square metre of, and the percentage of the buffer covered by, each land-use category was calculated. This dataset will support the decisions of urban planners, diverse government departments, researchers and those involved in public and environmental health.

This repository is the code used to:
1) generate the summary, in PostGIS, and
2) verify the summary, using R

## Licence and attribution

The code and the derived summary data are released under [CC BY 4.0](LICENSE).
The input geographies (Mesh Blocks, remoteness areas, SEIFA) come from the
Australian Bureau of Statistics, also under CC BY 4.0: © Commonwealth of Australia, ABS.

Rendered analysis: https://dewoller.github.io/australia_neighbourhoods/

Status: finished, archived December 2026.
