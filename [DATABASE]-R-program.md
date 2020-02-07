# R

SELECT * from vw_public3 where species='arctos'; <p>
ger 480 poster.

1. start with 
2. `COPY (SELECT * from vw_public3 where species='arctos') TO '/tmp/vw_public_arctos.csv' DELIMITER ',' CSV HEADER;`
3. or -> `COPY (SELECT * from vw_public3 where species='arctos' and decimallatitude > 0  and decimallongitude > 0) TO '/tmp/vw_public_arctos_cleaned.csv' DELIMITER ',' CSV HEADER;` 

```
install.packages("leaflet")
library(leaflet)

install.packages("dplyr")
library(dplyr)

# basemaps -> https://leaflet-extras.github.io/leaflet-providers/preview/ 

# File=lat-long-tisdag.csv has 3 columns= 'lat','lng' and 'type'

# här -> decimallatitude,decimallongitude 
public <- read.csv("/home/ingimar/Documents/000_seqdb/2020-databasen/vw_public_db.csv",stringsAsFactors=FALSE)

public

# File=latlong.csv has 2 columns= 'lat','lng'
#ct <- read.csv("/home/ingimar/Documents/2019-NRM-Julia_stigenberg/R-code/latlong.csv",stringsAsFactors=FALSE)
#ct

# dark_all , light_all , light_only_labels
m <- leaflet(public) %>% addTiles('http://{s}.basemaps.cartocdn.com/dark_all/{z}/{x}/{y}.png', 
                               attribution='Map tiles by <a href="http://nrm.se">NRM-CGI</a>, <a href="http://creativecommons.org/licenses/by/3.0">CC BY 3.0</a> &mdash; Map data &copy;
                              <a href="http://www.openstreetmap.org/copyright">OpenStreetMap</a>')
#m

m %>% addCircles(~decimallongitude, ~decimallatitude, popup=ct0$type, weight = 3, radius=40, 
                 color="#ffa500", stroke = TRUE, fillOpacity = 0.8) %>% 
  addLegend("bottomright", colors= "#ffa500", labels="NRM-CGI", title="bears")

```

# Referenser
1. https://www.tychobra.com/posts/2020-01-29-shiny-crud-traditional/
1. Tror att det basta for sql med R ar https://github.com/r-dbi/odbc 