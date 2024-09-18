# Dashboard Disasters

**REVIEW Time**
Common elements:
1 Timer - Clock https://svs.gsfc.nasa.gov/prepub/abg/eic_aq_header/date-time.html?s=97


## new urls
Global FIRMS, https://firms2.modaps.eosdis.nasa.gov/map2/#t:tsd-daily;d:7days;l:fires_all,countries,volcanoes,earth;v:kiosk;@0.0,0.0,3.0z
GDACS, http://<IP>/webpages/widgets/disasters-dashboard/gdacs/index.html
Earthquakes, https://earthquake.usgs.gov/earthquakes/map/?extent=-62.34961,-151.875&extent=61.93895,151.875&baseLayer=street&list=false
Landslides, http://<IP>/webpages/widgets/disasters-dashboard/landslides/index.html
US/Canada FIRMS, https://firms2.modaps.eosdis.nasa.gov/usfs/map2/#d:24hrs;l:fires_all,active-ca,active-usa,fire-perimeter,countries,volcanoes,earth;v:kiosk;@-100.0,40.0,4.0z
NOAA Water, http://<IP>/webpages/widgets/disasters-dashboard/water/index.html

## Stage1 [Current Global Disaster Monitoring]

Mask: D008_MP_Mask_01.png

* Main Left ML_S14 [NRT SST]

* Main Center MC_S1_01 [FIRMS Global] custom url
https://firms2.modaps.eosdis.nasa.gov/map2/#t:tsd-daily;d:7days;l:fires_all,countries,volcanoes,earth;v:kiosk;@0.0,0.0,3.0z

* Main Center MC_S1_02 [GDACS] url
* Main Center MC_S1_03 [Earthquakes] url
* Main Center MC_S1_04 [Landslides] url

* Main Right MR_S1_01 [DRCS world map] url or image
* Main Right MR_S1_02 [DRCS stats widget]  tbd

---

## Stage 2  [Current US view]

* Main Left ML_S14 [NRT SST]

* Main Center MC_S2_01 [FIRMS US & Canada] custom url

* Main Center MC_S2_02 [NOAA Weather Service] url/image
http://localhost/webpages/widgets/disasters-dashboard/gdacs/index.html

* Main Center MC_S2_03 [NOAA Water Prediction Service] url

* Main Center MC_S2_04 [NOAA Hurricane Prediction] url/image

* Main Right MR_S2_01 [EO Natural Hazards RSS feed] url

* Main Right MR_S2_02 [TBD]

---

## Stage 3  [Global Modeling Assimilation Office]

* Main Left ML_S14 [NRT SST]

* Main Center MC_S3_01 [California Floods 2024] GMAO movie
* Main Center MC_S3_02 [US Tornadoes] GMAO movie
* Main Center MC_S3_03 [Floods in Brazil 2024] GMAO movie
* Main Center MC_S3_04 [Fires in BC] GMAO movie

* Main Right MR_S3_01 [DRCS World Map - activites] url/image
* Main Right MR_S3_02 [DRCS Stats Widget] custom URL/image

---


---



