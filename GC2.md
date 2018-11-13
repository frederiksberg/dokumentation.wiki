# Scheduler
## GC2.io
Vi henter fremmedtabeller ind fra GC2.io ind i materitalized view i PostgreSQL hver nat på den interne gc2 server. Der er lavet en styretabel med de lag der ønskes at udstille til brugerne, da det langt fra er alle temaer fra f.eks. DAI der har interesse for sagsbehandlerne. Tabellen hedder `gc2_io_wfs_management.wfs_schema_table_names`. Når der skal oprettes/slettes/freshes views eller schema er der lavet SQL statements i to views:
* `gc2_io_wfs_management.wfs_table_management_sql`
* `gc2_io_wfs_management.wfs_schema_management_sql`



## Grid til WFS
Når der hentes WFS data i scheduler kan der bruges et grid for at undgå at ramme loftet på services. Gridded genereres ved nedenstående php script som køres fra gc2core docker containeren. 

`/var/www/geocloud2/app/scripts/utils php -f grid.php frederiksberg gc2_io_wfs_management bbox frb_grid_500m`

Parametrene er:
* Database
* Schema
* Input polygon
* Navn på grid

Herefter kan gridded bruges i scheduler urlen f.eks.

`gc2_io_wfs_management.frb_grid_500m|https://some_wfs_url`

## Lokale jobs
Enkelte jobs kører i vores lokale gc2, da det enten ikke er landsdækkende (fx Frederiksberg Forsyning) eller der hvor gird systemet i scheduleren fejler. Herunder ses tabel med de jobs for nationale data, som kører lokalt pga. grid fejl.

| Service | Lag |
|---|---|
|  Kulturarvsstyrelsen	 | bygning_fredningstatus_hoej  |
|  Kulturarvsstyrelsen	 | bygning_fredningstatus_med  |
|  Kulturarvsstyrelsen	 | bygning_fredningstatus_lav  |
|Vejman| Tilladelser|

## Download schema
Nogle services har ikke schema tilgængeligt. Det er en af de unoder jeg har støt på et par gange. Derfor lavede jeg optionen, med ikke at downloade schema. Det kan så gå galt i grid-download, da ikke er noget schema til at styre strukturen i de enkelte celler. Fx kan ogr2ogr godt synes et felt er INT i en celle og CHAR i en anden.


