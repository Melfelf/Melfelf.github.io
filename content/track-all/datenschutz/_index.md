+++
title = "Datenschutz bei Track All"
description = "Wie Track All App-Daten, optionale Verbindungen und bewusst ausgewählte Fotos verarbeitet."
template = "prose.html"
[extra]
lang = "de"
+++

[English](#english)

Stand 27. Dezember 2026, einschliesslich der Änderungen für Version 1.9.2. Verantwortlich für Track All ist Stefan Moser. Bei Datenschutzfragen und Anfragen zu Auskunft, Berichtigung oder Löschung erreichst du ihn unter [stefan@melf.ch](mailto:stefan@melf.ch?subject=Track%20All%20Datenschutz).

## Tagebuch und Berichte

Track All speichert Mahlzeiten, Getränke, Ziele, Alltagseinträge und Auswertungen standardmässig auf deinem Gerät. Das Tagebuch braucht kein Anbieterkonto. Die App enthält keine Werbung oder Analyse-SDKs. Stefan Moser verkauft keine Daten und verwendet sie nicht für personenbezogenes Tracking.

Mitteilungen werden auf deinem Gerät geplant. Wenn du eine Sicherung oder einen Bericht exportierst, wählst du den Speicherort oder Empfänger. Deine Sicherung kann persönliche und gesundheitsbezogene Einträge enthalten. Lokale Essensfotos sind von der JSON-Sicherung ausgenommen.

## Privater Bereich und Sicherungen

Track All speichert Gewohnheiten, Einnahmen, Beschwerden, Versuche und persönliche Einschätzungen im privaten Journal auf deinem Gerät. Dieses Journal wird weder über iCloud synchronisiert noch an PatternKonnex oder den Fotodienst weitergegeben. Mitteilungen zum privaten Bereich nennen keine Einzelheiten. Für die Sperre verwendet die App die Geräteauthentifizierung von iOS. Die App erhält keine biometrischen Daten. Ohne Gerätecode ist die Sperre nicht verfügbar.

Ab Version 1.9.2 schliesst Track All den Ordner des privaten Journals von der Gerätesicherung aus. Im JSON-Export sind private Einträge einschliesslich früherer Magentabletten nur enthalten, wenn du das unter **Alltag → Privat → Sperre und Sicherung** einschaltest. Bei aktiver Sperre bestätigst du den Export und Import privater Daten am Gerät. Die JSON-Datei ist unverschlüsselt. Alle Personen mit Zugriff auf die Datei können sie lesen.

## Freiwillige Übergabe an PatternKonnex

Wenn du die Bereitstellung einschaltest, schreibt Track All eine lokale Datei mit Tageswerten zu Mahlzeiten, Kalorien, Essenszeiten, Check-ins und Schlaf. Namen, Notizen, Fotos und Orte bleiben ausgenommen. PatternKonnex kann die Datei erst nach deiner Ordnerauswahl lesen. Ausschalten entfernt die bereitgestellte Datei.

## Apple Health und iCloud

Track All liest nur die Apple-Health-Kategorien, die du erlaubst. Je nach Auswahl sind das Gewicht, Schritte, Schlaf und Trainings. Importkopien werden auf dem Gerät gespeichert und lassen sich in Track All entfernen. Die App schreibt keine Daten in Apple Health.

Wenn du den iCloud-Abgleich ausdrücklich aktivierst, synchronisiert Track All Entscheidungen, To-dos, Ideen und Notizen über Apples private iCloud-Datenbank. Ernährung, Wasser, Gewicht, Ernährungsziele, Alltagseinträge, Beobachtungen und Apple-Health-Importkopien bleiben auf dem Gerät. Stefan Moser kann deinen privaten iCloud-Inhalt nicht einsehen.

Das Ausschalten beendet den Abgleich nach einem vollständigen Neustart. Bereits gespeicherte iCloud-Kopien bleiben erhalten. Das gilt auch für Daten, die mit einer früheren Beta synchronisiert wurden.

## Produkt- und Wetterabfragen

Für eine von dir ausgelöste Produktsuche erhält Open Food Facts den Suchbegriff oder Barcode sowie die technisch erforderlichen Verbindungsdaten und eine feste App-Kennung. Track All sendet dabei keine Tagebucheinträge. [Datenschutz von Open Food Facts](https://world.openfoodfacts.org/privacy)

Für freiwillige Wetterabfragen werden Koordinaten vor der Übertragung an Open-Meteo auf zwei Dezimalstellen gerundet. Open-Meteo gibt an, abgefragte Koordinaten und IP-Adressen für bis zu 90 Tage protokollieren zu können. Im Eintrag speichert Track All keine Koordinaten. [Bedingungen und Datenschutz von Open-Meteo](https://open-meteo.com/en/terms)

## Freiwillige Foto-Schätzung

Wenn du die Foto-Schätzung nutzt, erhält der über Cloudflare betriebene Dienst zunächst einen Apple-Identitätstoken für die Anmeldung. Die App fragt keine E-Mail- oder Namensfreigabe an. Der Dienst speichert eine gehashte Apple-Kennung in der Sitzung für bis zu 30 Tage. Ein kurzlebiger Zähler begrenzt Abfragen. Beim Abmelden entfernt die App das Sitzungstoken vom Gerät und fordert den Dienst auf, die Sitzung zu löschen.

Erst nach deiner Einwilligung und dem Start der Schätzung werden das ausgewählte, verkleinerte JPEG ohne EXIF- und GPS-Daten sowie dein freiwilliger Zusatztext über den Cloudflare-Dienst an OpenAI geschickt. Der Dienst speichert keine Fotos. OpenAI erhält keine Apple-Kennung, keine anderen Mahlzeiten und keine Apple-Health-Importe. Die Speicherung der API-Antwort ist deaktiviert. OpenAI kann Inhalte in Protokollen zur Missbrauchsüberwachung grundsätzlich bis zu 30 Tage vorhalten. [Cloudflare](https://www.cloudflare.com/privacypolicy/) · [Datenverarbeitung bei OpenAI](https://developers.openai.com/api/docs/guides/your-data)

Bei der freiwilligen Vorratsanalyse werden das verkleinerte Foto und die Zutatenbezeichnungen des Katalogs über denselben Dienst verarbeitet. Die bestätigte Vorratsliste und deine Rezeptauswahl bleiben auf deinem Gerät.

Gespeicherte Essensfotos bleiben auf deinem Gerät, ausserhalb der JSON-Sicherung und des iCloud-Abgleichs. Wenn du den zugehörigen Eintrag löschst, entfernt Track All das lokale Foto.

## Sprache, Kurzbefehle und lokale Textvorschläge

Die Mikrofontaste in Track All transkribiert Sprache auf dem Gerät. Track All speichert kein Roh-Audio. Bei Siri oder Kurzbefehlen verarbeitet zunächst Apples System die Eingabe. Lokale Textvorschläge für bewusst ausgewählte Notizen verwenden auf unterstützten Geräten Apples Modell auf dem Gerät. Freigegebene Apple-Health-Daten werden für diese Funktionen nicht an ein Sprachmodell gesendet.

[Support für Track All](/track-all/support/)

## English

Track All stores your diary on your device. No ads, analytics tracking or sale of personal data. Contact [Stefan Moser](mailto:stefan@melf.ch) with privacy or deletion requests.

Apple Health access is optional and read-only. Imported weight, steps, sleep and workout data stay on your device. Optional private iCloud sync covers decisions, tasks, ideas and notes only. Turning it off takes effect after a full restart and does not delete earlier cloud copies.

Your private journal is stored separately. The app receives no biometric data. Without a device passcode the lock is unavailable. Version 1.9.2 excludes the journal folder from device backups. Private entries are excluded from manual JSON exports by default. Exported files are unencrypted and may contain health information. An optional local PatternKonnex file contains daily meal counts, calories, meal times, check-ins and sleep summaries. Turning off sharing deletes that file.

Optional product searches send the search term or barcode to Open Food Facts. Optional weather lookups send rounded coordinates to Open-Meteo. For voluntary photo estimates, Sign in with Apple authenticates you with our Cloudflare service. With consent, the service forwards a resized image without location metadata and optional context or ingredient catalog labels to OpenAI. It does not forward your Apple ID, other diary entries or Health imports. Signing out requests session deletion. Local meal photos are excluded from JSON backups and iCloud sync. See the German policy above for processing terms and links to the providers.
