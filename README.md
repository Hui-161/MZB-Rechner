# MZB-Rechner Showlaser

> Orientierungshilfe zur Berechnung der maximal zulässigen Bestrahlung (MZB) für Showlaser nach \*\*TROS Laserstrahlung 2021\*\* und \*\*IEC 60825-1:2014\*\*

\---

## Live-App

**→** [**MZB-Rechner**](https://hui-161.github.io/MZB-Rechner/)

> Einfach den Link oben anklicken – keine Installation, läuft im Browser.  
> Auf dem Smartphone als App installierbar (PWA).

\---

## Als App installieren

|Gerät|Anleitung|
|-|-|
|**iPhone / iPad**|Safari → Teilen-Symbol → „Zum Home-Bildschirm"|
|**Android**|Chrome → Menü (⋮) → „App installieren"|
|**Desktop**|Chrome/Edge → Adressleiste → Install-Symbol|

\---

## Was der Rechner kann

**MZB-Analyse (TROS Tab. A4.7)**
Alle drei Impulsfolgen-Regeln werden geprüft; maßgeblich ist die restriktivste:

* Regel 1 – Einzelimpuls: H₁ ≤ H\_EGW(t\_p)
* Regel 2 – Impulsgruppe: N × H₁ ≤ H\_EGW(0,25 s)
* Regel 3 – Mittlere Bestrahlungsstärke: E\_mean ≤ E\_EGW

**NOHD-Berechnung**
Nominelle Augengefährdungsdistanz inkl. ENOHD mit optischen Hilfsmitteln.

**Blendeffekt-Zonen**
Augengefahrenzone, Dazzle- und Glare-Bereich nach Abstand.

**Divergenz selbst messen**
Schritt-für-Schritt-Anleitung mit zwei Abstandsmessungen.

**Geräte-Presets**
Vorkonfigurierte Werte für gängige Showlaser (DS-Serie, PL-Serie, CS-Serie).

**Export \& Speichern**
Berechnungen lokal speichern, als .txt exportieren oder drucken.

\---

## Normative Grundlagen

|Regelwerk|Inhalt|
|-|-|
|TROS Laserstrahlung (2018, Änd. 2021)|Technische Regeln zur OStrV, Anhang 4|
|IEC / DIN EN 60825-1:2014|Klassifizierung, MZB-Tabellen|
|OStrV (2010)|Verordnung zu künstlicher optischer Strahlung|
|DGUV Vorschrift 11 (BGV B2)|UVV Laserstrahlung|

\---

## Technische Details

* Reine Client-App – kein Server, keine Daten werden übertragen
* Eine einzelne HTML-Datei, keine Abhängigkeiten außer Google Fonts
* PWA-fähig (offline nutzbar nach erstem Laden)
* Responsive: Desktop, Tablet, Smartphone

\---

## Haftungsausschluss

Dieses Tool dient **ausschließlich als Orientierungshilfe**. Die Ergebnisse ersetzen nicht die verbindliche Gefährdungsbeurteilung durch einen qualifizierten **Laserschutzbeauftragten (LSB)** gemäß OStrV.

Vereinfachungen: idealer Gaußstrahl, C\_E = 1, keine Scan-Umkehrpunkte, nur Kreisfiguren.  
Der Ersteller übernimmt keinerlei Haftung. Nutzung auf eigene Verantwortung.

\---

## Entwicklung

Erstellt mit Unterstützung von KI ([Claude](https://claude.ai), Anthropic).

