# Kristallfundorte NRW – Dynamische Geländekarte (QGIS)

![Kartenausschnitt Kristallfundorte](output/kristall-map.png)

> **Status:** Laufendes Arbeitstool (*Living Map*) – wird fortlaufend nach Wanderungen und Geländebegehungen um neue Fund- und Suchgebiete erweitert.

## Projektziel
Aufbau einer digitalen Arbeits- und Orientierungskarte für geologische bzw. mineralogische Wanderungen im Raum **Sauerland / Arnsberger Wald / Paderborner Land (NRW)**. Die Karte verknüpft topographische und geologische Basisdaten mit selbst kartierten Fund- und Suchzonen.

## Inhalt & Layer-Struktur
* **Basiskarte:** Topographische Übersichtskarte (Gelände, Wege- und Straßennetz)
* **Geologische / Thematische Layer:** Relevante Gesteinseinheiten / potenzielle Fundstrukturen (NRW-Landesdaten)
* **Eigene Kartierung (Polygone):** Farblich differenzierte Fund- und Suchgebiete (z. B. nach Mineraltyp oder Begehungsstatus)

## Methodik & Tools
* **Software:** QGIS 3.x
* **Koordinatenbezugssystem (KBS):** EPSG:25832 (ETRS89 / UTM zone 32N)
* **Workflow:**
  1. Einbindung und Überlagerung topographischer und geologischer Geodaten
  2. Digitalisierung und laufende Aktualisierung von Such- und Fundflächen nach Geländebegehungen
  3. Export georeferenzierter Kartenausschnitte (inkl. World File `.pgw`) für die Orientierung

## Datenquellen & Hinweise
* **Geodaten:** [z. B. Open.NRW / Geologischer Dienst NRW / OpenStreetMap]
* **Räumliche Abdeckung:** Fokus auf Nordrhein-Westfalen (Landesdaten enden an der Grenze zu Hessen).
* **Standortschutz:** Exakte Punktkoordinaten sensibler Fundstellen werden aus Gründen des Natur- und Standortschutzes als generalisierte Suchflächen dargestellt.

## Changelog (Auswahl)
* **12/2026:** Erstveröffentlichung des Repositorys mit Basis-Ausschnitt (Raum Arnsberger Wald / Paderborn / Eggegebirge)
