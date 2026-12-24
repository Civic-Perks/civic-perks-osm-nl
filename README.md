# Netherlands — OpenStreetMap places and cities

The named places and the cities of **Netherlands** (NL), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 1,120,643 places in 81 part(s) of this repository
- 13,394 cities, towns, villages and hamlets in 2 file(s) under `cities/`
- 81,617 transport stops and 4,778 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **36 cities**, **276 towns** and 13,082 smaller settlements, 13,394 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| 's-Hertogenbosch | city | 51.6889 | 5.3031 |
| Alkmaar | city | 52.6313 | 4.7504 |
| Almere | city | 52.3705 | 5.2186 |
| Amersfoort | city | 52.1562 | 5.3897 |
| Amsterdam | city | 52.3731 | 4.8925 |
| Apeldoorn | city | 52.2156 | 5.9639 |
| Arnhem | city | 51.9843 | 5.9109 |
| Assen | city | 52.9952 | 6.5605 |
| Breda | city | 51.5888 | 4.7760 |
| Delft | city | 52.0114 | 4.3584 |
| Den Haag | city | 52.0800 | 4.3114 |
| Deventer | city | 52.2532 | 6.1585 |
| Dordrecht | city | 51.8144 | 4.6692 |
| Ede | city | 52.0458 | 5.6702 |
| Eindhoven | city | 51.4393 | 5.4786 |
| Emmen | city | 52.7889 | 6.8939 |
| Enschede | city | 52.2210 | 6.8941 |
| Groningen | city | 53.2191 | 6.5680 |
| Haarlem | city | 52.3885 | 4.6388 |
| Heerlen | city | 50.8877 | 5.9773 |
| Helmond | city | 51.4791 | 5.6558 |
| Hilversum | city | 52.2241 | 5.1719 |
| Leeuwarden | city | 53.2006 | 5.7919 |
| Leiden | city | 52.1595 | 4.4909 |
| Lelystad | city | 52.5151 | 5.4769 |
| Maastricht | city | 50.8512 | 5.6910 |
| Middelburg | city | 51.4997 | 3.6137 |
| Nijmegen | city | 51.8475 | 5.8638 |
| Purmerend | city | 52.5025 | 4.9615 |
| Roermond | city | 51.1934 | 5.9883 |
| Rotterdam | city | 51.9244 | 4.4778 |
| Tilburg | city | 51.5562 | 5.0886 |
| Utrecht | city | 52.0907 | 5.1216 |
| Venlo | city | 51.3702 | 6.1689 |
| Zoetermeer | city | 52.0622 | 4.4901 |
| Zwolle | city | 52.5090 | 6.0944 |
| 's-Gravenzande | town | 52.0028 | 4.1604 |
| Aalsmeer | town | 52.2669 | 4.7493 |
| Aalten | town | 51.9286 | 6.5810 |
| Almelo | town | 52.3564 | 6.6636 |
| Alphen aan den Rijn | town | 52.1343 | 4.6561 |
| Amstelveen | town | 52.2965 | 4.8557 |
| Amstelveen | town | 52.3028 | 4.8597 |
| Anna Paulowna | town | 52.8603 | 4.8247 |
| Appingedam | town | 53.3204 | 6.8578 |
| Asten | town | 51.4041 | 5.7459 |
| Baarle | town | 51.4426 | 4.9309 |
| Baarn | town | 52.2111 | 5.2932 |
| Barendrecht | town | 51.8567 | 4.5369 |
| Barneveld | town | 52.1397 | 5.5870 |
| Bedum | town | 53.3003 | 6.5962 |
| Beilen | town | 52.8611 | 6.5124 |
| Bennekom | town | 51.9980 | 5.6759 |
| Bergen | town | 52.6702 | 4.7012 |
| Bergen op Zoom | town | 51.4945 | 4.2871 |
| Berkel en Rodenrijs | town | 51.9914 | 4.4739 |
| Best | town | 51.5034 | 5.3939 |
| Beuningen | town | 51.8587 | 5.7674 |
| Beverwijk | town | 52.4858 | 4.6579 |
| Bilthoven | town | 52.1290 | 5.2046 |
| Bladel | town | 51.3668 | 5.2154 |
| Bodegraven | town | 52.0834 | 4.7511 |
| Bolsward | town | 53.0620 | 5.5229 |
| Borculo | town | 52.1148 | 6.5180 |
| Borger | town | 52.9241 | 6.7906 |
| Borne | town | 52.3018 | 6.7502 |
| Boskoop | town | 52.0742 | 4.6631 |
| Boxmeer | town | 51.6487 | 5.9451 |
| Boxtel | town | 51.5883 | 5.3248 |
| Brielle | town | 51.9017 | 4.1626 |
| Brunssum | town | 50.9431 | 5.9706 |
| Buitenpost | town | 53.2540 | 6.1442 |
| Bunschoten-Spakenburg | town | 52.2452 | 5.3732 |
| Burgum | town | 53.1955 | 5.9871 |
| Bussum | town | 52.2774 | 5.1631 |
| Capelle aan den IJssel | town | 51.9313 | 4.5884 |
| Castricum | town | 52.5497 | 4.6696 |
| Coevorden | town | 52.6612 | 6.7407 |
| Cuijk | town | 51.7299 | 5.8800 |
| Culemborg | town | 51.9573 | 5.2253 |
| Dalfsen | town | 52.5112 | 6.2539 |
| De Bilt | town | 52.1097 | 5.1787 |
| De Lier | town | 51.9752 | 4.2471 |
| De Meern | town | 52.0812 | 5.0364 |
| Dedemsvaart | town | 52.5996 | 6.4593 |
| Delfzijl | town | 53.3326 | 6.9135 |
| Den Burg | town | 53.0552 | 4.7967 |
| Den Helder | town | 52.9580 | 4.7603 |
| Denekamp | town | 52.3747 | 7.0053 |
| Deurne | town | 51.4639 | 5.7946 |
| Diemen | town | 52.3421 | 4.9608 |
| Doesburg | town | 52.0140 | 6.1394 |
| Doetinchem | town | 51.9655 | 6.2891 |
| Dokkum | town | 53.3244 | 5.9992 |
| Dongen | town | 51.6247 | 4.9369 |
| Drachten | town | 53.1091 | 6.0948 |
| Driebergen-Rijsenburg | town | 52.0523 | 5.2835 |
| Dronten | town | 52.5237 | 5.7160 |
| Drunen | town | 51.6863 | 5.1310 |
| Druten | town | 51.8885 | 5.6049 |
| Duiven | town | 51.9496 | 6.0246 |
| Edam | town | 52.5119 | 5.0563 |
| Eelde | town | 53.1346 | 6.5634 |
| Eibergen | town | 52.1033 | 6.6512 |
| Eijsden | town | 50.7783 | 5.7075 |
| Elburg | town | 52.4450 | 5.8404 |
| Elst | town | 51.9188 | 5.8453 |
| Emmeloord | town | 52.7087 | 5.7466 |
| Enkhuizen | town | 52.7036 | 5.2901 |
| Epe | town | 52.3484 | 5.9836 |
| Ermelo | town | 52.3001 | 5.6231 |
| Etten-Leur | town | 51.5696 | 4.6357 |
| Franeker | town | 53.1880 | 5.5410 |
| Geldermalsen | town | 51.8799 | 5.2876 |
| Geldrop | town | 51.4227 | 5.5607 |
| Geleen | town | 50.9700 | 5.8267 |
| Gemert | town | 51.5590 | 5.6865 |
| Gennep | town | 51.7013 | 5.9691 |
| Gieten | town | 53.0033 | 6.7638 |
| Goes | town | 51.5031 | 3.8898 |
| Goirle | town | 51.5232 | 5.0660 |
| Goor | town | 52.2322 | 6.5809 |
| Gorinchem | town | 51.8296 | 4.9739 |
| Gorredijk | town | 53.0060 | 6.0642 |
| Gouda | town | 52.0115 | 4.7106 |
| Grave | town | 51.7597 | 5.7411 |
| Groenlo | town | 52.0426 | 6.6170 |
| Groesbeek | town | 51.7741 | 5.9305 |
| Haaksbergen | town | 52.1565 | 6.7402 |
| Hardenberg | town | 52.5755 | 6.6188 |
| Harderwijk | town | 52.3491 | 5.6189 |
| Haren | town | 53.1710 | 6.6061 |
| Harlingen | town | 53.1752 | 5.4142 |
| Hattem | town | 52.4773 | 6.0560 |
| Heemskerk | town | 52.5103 | 4.6723 |
| Heemstede | town | 52.3528 | 4.6217 |
| Heerde | town | 52.3896 | 6.0393 |
| Heerenveen | town | 52.9568 | 5.9270 |
| Heerhugowaard | town | 52.6632 | 4.8327 |
| Heesch | town | 51.7352 | 5.5266 |
| Heiloo | town | 52.6050 | 4.7125 |
| Hellevoetsluis | town | 51.8339 | 4.1437 |
| Hendrik-Ido-Ambacht | town | 51.8439 | 4.6357 |
| Hengelo | town | 52.2659 | 6.7924 |
| Hillegom | town | 52.2923 | 4.5835 |
| Hilvarenbeek | town | 51.4852 | 5.1357 |
| Hoek van Holland | town | 51.9772 | 4.1315 |
| Hoevelaken | town | 52.1757 | 5.4577 |
| Hoofddorp | town | 52.3055 | 4.6927 |
| Hoogeveen | town | 52.7202 | 6.4759 |
| Hoogezand | town | 53.1638 | 6.7557 |
| Hoogvliet | town | 51.8653 | 4.3641 |
| Hoorn | town | 52.6533 | 5.0736 |
| Horst | town | 51.4525 | 6.0539 |
| Houten | town | 52.0271 | 5.1621 |
| Huissen | town | 51.9383 | 5.9394 |
| Huizen | town | 52.2958 | 5.2567 |
| Hulst | town | 51.2823 | 4.0532 |
| IJmuiden | town | 52.4574 | 4.6116 |
| IJsselstein | town | 52.0246 | 5.0459 |
| Joure | town | 52.9644 | 5.8027 |
| Julianadorp | town | 52.8907 | 4.7446 |
| Kaatsheuvel | town | 51.6598 | 5.0320 |
| Kampen | town | 52.5560 | 5.9033 |
| Katwijk | town | 52.2005 | 4.4146 |
| Kerkrade | town | 50.8655 | 6.0632 |
| Klazienaveen | town | 52.7254 | 6.9852 |
| Kollum | town | 53.2798 | 6.1487 |
| Krimpen aan den IJssel | town | 51.9144 | 4.5888 |
| Landgraaf | town | 50.9081 | 6.0265 |
| Laren | town | 52.2566 | 5.2252 |
| Leek | town | 53.1632 | 6.3771 |
| Leerdam | town | 51.8937 | 5.0924 |
| Leiderdorp | town | 52.1618 | 4.5341 |
| Leidschendam | town | 52.0862 | 4.3947 |
| Lemmer | town | 52.8445 | 5.7099 |
| Leusden | town | 52.1304 | 5.4287 |
| Lichtenvoorde | town | 51.9891 | 6.5717 |
| Lisse | town | 52.2576 | 4.5630 |
| Lochem | town | 52.1585 | 6.4145 |
| Losser | town | 52.2620 | 7.0046 |
| Maarssen | town | 52.1356 | 5.0355 |
| Maassluis | town | 51.9220 | 4.2541 |
| Medemblik | town | 52.7687 | 5.1062 |
| Meppel | town | 52.6938 | 6.1978 |
| Middelharnis | town | 51.7576 | 4.1657 |
| Mierlo | town | 51.4438 | 5.6188 |
| Mijdrecht | town | 52.2060 | 4.8648 |
| Monnickendam | town | 52.4571 | 5.0373 |
| Monster | town | 52.0223 | 4.1715 |
| Naaldwijk | town | 51.9930 | 4.2074 |
| Nieuw-Vennep | town | 52.2646 | 4.6340 |
| Nieuwegein | town | 52.0367 | 5.0836 |
| Nieuwerkerk aan den IJssel | town | 51.9675 | 4.6117 |
| Nijkerk | town | 52.2219 | 5.4825 |
| Nijverdal | town | 52.3592 | 6.4654 |
| Noordwijk | town | 52.2411 | 4.4462 |
| Nootdorp | town | 52.0426 | 4.3931 |
| Nuenen | town | 51.4743 | 5.5490 |
| Nunspeet | town | 52.3786 | 5.7809 |
| Oegstgeest | town | 52.1854 | 4.4739 |
| Oirschot | town | 51.5036 | 5.3102 |
| Oisterwijk | town | 51.5779 | 5.1938 |
| Oldenzaal | town | 52.3117 | 6.9242 |
| Ommen | town | 52.5208 | 6.4252 |
| Oostburg | town | 51.3272 | 3.4895 |
| Oosterbeek | town | 51.9885 | 5.8421 |
| Oosterhout | town | 51.6448 | 4.8610 |
| Oosterwolde | town | 52.9892 | 6.2908 |
| Oss | town | 51.7696 | 5.5254 |
| Oud-Beijerland | town | 51.8214 | 4.4165 |
| Ouddorp | town | 51.8093 | 3.9359 |
| Oude Pekela | town | 53.1074 | 7.0139 |
| Oudenbosch | town | 51.5889 | 4.5279 |
| Papendrecht | town | 51.8349 | 4.6937 |
| Pijnacker | town | 52.0201 | 4.4342 |
| Putten | town | 52.2609 | 5.6102 |
| Raalte | town | 52.3857 | 6.2718 |
| Reusel | town | 51.3614 | 5.1615 |
| Rheden | town | 52.0044 | 6.0303 |
| Rhenen | town | 51.9609 | 5.5722 |
| Ridderkerk | town | 51.8715 | 4.6000 |
| Rijen | town | 51.5880 | 4.9194 |
| Rijssen | town | 52.3080 | 6.5213 |
| Rijswijk | town | 52.0446 | 4.3188 |
| Roden | town | 53.1405 | 6.4275 |
| Roosendaal | town | 51.5331 | 4.4561 |
| Rosmalen | town | 51.7187 | 5.3629 |
| Schagen | town | 52.7882 | 4.8045 |
| Schiedam | town | 51.9172 | 4.4019 |
| Schijndel | town | 51.6177 | 5.4363 |
| Schoonhoven | town | 51.9464 | 4.8516 |
| Schoorl | town | 52.7009 | 4.6940 |
| Sint-Oedenrode | town | 51.5646 | 5.4610 |
| Sittard | town | 50.9974 | 5.8667 |
| Sliedrecht | town | 51.8251 | 4.7742 |
| Sneek | town | 53.0335 | 5.6611 |
| Soest | town | 52.1746 | 5.2910 |
| Someren | town | 51.3859 | 5.7134 |
| Son en Breugel | town | 51.5173 | 5.5008 |
| Spijkenisse | town | 51.8465 | 4.3288 |
| Stadskanaal | town | 52.9926 | 6.9624 |
| Staphorst | town | 52.6473 | 6.2075 |
| Steenbergen | town | 51.5860 | 4.3151 |
| Steenwijk | town | 52.7895 | 6.1211 |
| Stein | town | 50.9694 | 5.7670 |
| Stiens | town | 53.2608 | 5.7642 |
| Ter Apel | town | 52.8742 | 7.0618 |
| Terneuzen | town | 51.3255 | 3.8403 |
| Tholen | town | 51.5354 | 4.2233 |
| Tiel | town | 51.8874 | 5.4373 |
| Tubbergen | town | 52.4081 | 6.7817 |
| Twello | town | 52.2356 | 6.1043 |
| Uden | town | 51.6591 | 5.6149 |
| Uithoorn | town | 52.2411 | 4.8251 |
| Uithuizen | town | 53.4074 | 6.6732 |
| Urk | town | 52.6654 | 5.5988 |
| Vaals | town | 50.7710 | 6.0191 |
| Vaassen | town | 52.2902 | 5.9687 |
| Valkenburg | town | 50.8648 | 5.8312 |
| Valkenswaard | town | 51.3507 | 5.4595 |
| Veendam | town | 53.1028 | 6.8695 |
| Veenendaal | town | 52.0260 | 5.5539 |
| Veghel | town | 51.6135 | 5.5447 |
| Veldhoven | town | 51.4191 | 5.4046 |
| Velp | town | 51.9959 | 5.9751 |
| Venray | town | 51.5270 | 5.9754 |
| Vianen | town | 51.9890 | 5.0939 |
| Vlaardingen | town | 51.9098 | 4.3403 |
| Vleuten | town | 52.1074 | 5.0135 |
| Vlijmen | town | 51.6943 | 5.2091 |
| Vlissingen | town | 51.4481 | 3.5698 |
| Volendam | town | 52.4964 | 5.0683 |
| Voorburg | town | 52.0703 | 4.3559 |
| Voorschoten | town | 52.1275 | 4.4466 |
| Voorthuizen | town | 52.1872 | 5.6072 |
| Vriezenveen | town | 52.4087 | 6.6148 |
| Vroomshoop | town | 52.4602 | 6.5706 |
| Vught | town | 51.6568 | 5.2893 |
| Waalwijk | town | 51.6853 | 5.0705 |
| Waddinxveen | town | 52.0443 | 4.6559 |
| Wageningen | town | 51.9663 | 5.6663 |
| Wassenaar | town | 52.1428 | 4.4011 |
| Wateringen | town | 52.0235 | 4.2746 |
| Weert | town | 51.2538 | 5.7066 |
| Weesp | town | 52.3073 | 5.0421 |
| Werkendam | town | 51.8079 | 4.8987 |
| Westerbork | town | 52.8492 | 6.6103 |
| Westervoort | town | 51.9627 | 5.9672 |
| Wezep | town | 52.4579 | 5.9995 |
| Wierden | town | 52.3580 | 6.5922 |
| Wijchen | town | 51.8072 | 5.7262 |
| Wijk bij Duurstede | town | 51.9752 | 5.3374 |
| Winschoten | town | 53.1430 | 7.0381 |
| Winsum | town | 53.3284 | 6.5164 |
| Winterswijk | town | 51.9746 | 6.7224 |
| Woerden | town | 52.0859 | 4.8833 |
| Wolvega | town | 52.8763 | 6.0018 |
| Yerseke | town | 51.4936 | 4.0453 |
| Zaandam | town | 52.4425 | 4.8299 |
| Zaltbommel | town | 51.8067 | 5.2410 |
| Zandvoort | town | 52.3720 | 4.5302 |
| Zeewolde | town | 52.3311 | 5.5430 |
| Zeist | town | 52.0893 | 5.2276 |
| Zevenaar | town | 51.9357 | 6.0789 |
| Zevenbergen | town | 51.6450 | 4.6062 |
| Zierikzee | town | 51.6498 | 3.9208 |
| Zuidhorn | town | 53.2481 | 6.4050 |
| Zuidlaren | town | 53.0941 | 6.6872 |
| Zundert | town | 51.4704 | 4.6610 |
| Zutphen | town | 52.1397 | 6.1948 |
| Zwijndrecht | town | 51.8162 | 4.6405 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
