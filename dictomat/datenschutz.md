---
layout: default
title: Datenschutzerklärung
---

# Datenschutzerklärung für Dictomat

Stand: 1. Januar 2027 · [English version](privacy.html)

## Wer verantwortlich ist

Julian Alt

E-Mail: junolabs@julian-alt.de

Unter dieser Adresse erreichst du den Anbieter mit allen Fragen zum Datenschutz.

## Die kurze Fassung

Ohne eigenen Dienst werden deine Aufnahmen auf deinem Gerät erkannt, und Dictomat überträgt
nichts. Trägst **du selbst** in der App Dienste ein, schickt Dictomat deine Aufnahmen und Texte
direkt an diese Dienste, und nur dorthin. Es gibt keinen Server des Anbieters, kein Nutzerkonto, keine
Werbung und keine Auswertung deiner Nutzung. Der Anbieter erhält weder deine Aufnahmen noch
deine Texte noch deine API-Schlüssel.

## Erkennung auf dem Gerät

Solange du keinen Dienst für die Transkription eingetragen hast, übergibt Dictomat die Aufnahme an
die Spracherkennung, die Android für die Erkennung auf dem Gerät bereitstellt. Das Gleiche
geschieht, wenn dein Dienst nicht erreichbar ist. Diese Erkennung ist Teil deines Android-Systems
und kommt je nach Gerät von Google oder vom Hersteller. Dictomat verwendet ausschließlich die
Variante, die auf dem Gerät arbeitet. Fehlt ein Sprachpaket, lädt Android es, wenn du in Dictomat
auf „Laden“ tippst.

## Was an deine Dienste geht

Eigene Dienste sind freiwillig. Ein Dienst kann Sprache in Text umwandeln, ein zweiter den Text
bereinigen und Befehle ausführen. Adresse, Modell und API-Schlüssel trägst du selbst ein. Die
App überträgt verschlüsselt (HTTPS):

- **An den Dienst für die Transkription:** die Tonaufnahme, die gewählte Sprache und als
  Schreibhilfe deine Wörter aus dem Wortschatz, die zusätzlichen Wörter eines Stils und bei
  längeren Diktaten das Ende des zuvor erkannten Textes.
- **An den Dienst für die Bereinigung**, wenn du ihn eingerichtet und die Bereinigung nicht
  abgeschaltet hast: den erkannten Text, deine Wörter und die Regeln des Stils.
- **Bei einem Sprachbefehl zu markiertem Text:** zusätzlich den Text, den du markiert hast, und
  deine Anweisung.
- **Wenn du einen Eintrag im Verlauf wiederholst:** dieselben Daten wie beim ersten Mal.
- **Beim Test der Verbindung:** eine kurze Testanfrage.

Der jeweilige Dienst erhält dabei auch den API-Schlüssel, den du für ihn eingetragen hast, und
wie bei jeder Internetverbindung deine IP-Adresse. Der Inhalt deiner Textbausteine bleibt auf
dem Gerät.

Was ein Dienst mit diesen Daten macht, wie lange er sie speichert und in welchem Land er sie
verarbeitet, bestimmt dieser Dienst. Lies bitte seine Datenschutzerklärung, bevor du ihn
einträgst. Der Anbieter von Dictomat hat darauf keinen Einfluss und keinen Zugriff.

## Mikrofon

Dictomat nimmt nur auf, während du diktierst: vom Start über die Bubble oder die Bearbeiten-Taste
daneben bis zum Ende der Aufnahme. Dafür fragt die App nach der Mikrofon-Berechtigung.

## Bedienungshilfe (AccessibilityService)

Um in anderen Apps die Bubble zu zeigen und Text einzufügen, nutzt Dictomat die Schnittstelle für
Bedienungshilfen von Android. Die App erklärt das vor dem Einschalten und wird erst aktiv, wenn
du zugestimmt hast. Über diese Schnittstelle

- erkennt sie, ob ein Textfeld aktiv ist, welcher Art es ist, zu welcher App es gehört und wo
  die Tastatur liegt,
- erkennt sie, welche App im Vordergrund ist, wenn du Apps gesperrt hast,
- liest sie bei einem Diktat bis zu 20 Zeichen vor und nach der Schreibmarke sowie markierten
  Text, damit Leerzeichen, Großschreibung und Satzzeichen stimmen. Die Zeichen neben der
  Schreibmarke bleiben auf dem Gerät; dein Dienst für die Bereinigung erfährt nur, ob der Text
  einen begonnenen Satz fortsetzt,
- liest sie markierten Text, wenn du auf „Wort merken“ tippst, damit du das Wort berichtigen und
  in den Wortschatz aufnehmen kannst,
- fügt sie den fertigen Text ein und löst, wenn du es ansagst und der Stil es erlaubt, das
  Absenden aus.

Markierter Text wird nur übertragen, wenn du ihn per Sprachbefehl ändern lässt. In Passwort-,
PIN- und Telefonfeldern bleibt Dictomat aus. Andere Bildschirminhalte sammelt die App nicht.

Lässt sich ein Text nicht einfügen, kopiert Dictomat ihn in die Zwischenablage und kennzeichnet
ihn dort als vertraulich.

## Was auf deinem Gerät gespeichert wird

Im privaten Speicherbereich der App, den andere Apps nicht lesen können, liegen:

- **Verlauf:** erkannter und eingefügter Text, Zeitpunkt, Dauer und die App, in die du diktiert
  hast. Die Texte von Sprachbefehlen gehören dazu.
- **Aufnahmen für einen neuen Versuch:** Konnte ein Diktat nicht oder wegen eines nicht
  erreichbaren Dienstes nur auf dem Gerät erkannt werden, bleibt die Aufnahme im Verlauf. Nach
  einem erfolgreichen neuen Versuch wird sie gelöscht.
- **Statistik:** nur Zahlen je Diktat, etwa Wörter und Dauer, nie Text.
- **Wortschatz:** Wörter, Ersetzungen, Textbausteine, Stile, Sprachbefehle und gesperrte Apps
- **Einstellungen** einschließlich der Adressen deiner Dienste und deiner Tippgeschwindigkeit
- **API-Schlüssel**, verschlüsselt mit einem Schlüssel aus dem Android Keystore

Damit du Stile und Sperren für einzelne Apps festlegen kannst, liest Dictomat die Namen der
installierten Apps. Diese Liste wird nicht übertragen.

Dictomat ist von der Datensicherung und der Geräteübertragung von Android ausgenommen.

Ab Version 0.3.0 kannst du selbst eine Sicherung in eine Datei schreiben. Sie enthält Einstellungen mit den
Adressen deiner Dienste und den Wortschatz, und nur wenn du das auswählst auch die Texte des
Verlaufs und die Statistik. API-Schlüssel und Aufnahmen sind nie enthalten. Die Datei ist nicht
verschlüsselt. Du bestimmst, wo sie gespeichert wird; wählst du einen Cloud-Speicher, liegt sie
bei dessen Anbieter. Löschen musst du sie dort selbst, auch nach dem Deinstallieren der App.

## Wie lange die Daten bleiben

- **Verlauf und Aufnahmen darin:** ohne deine Änderung 14 Tage. Du kannst die Dauer
  ändern, den Verlauf abschalten, einzelne Einträge oder alles löschen.
- **Statistik:** bis du sie in der App löschst.
- **Alles andere:** bis du es in der App änderst oder entfernst.

Wenn du die App deinstallierst oder ihre Daten in den Android-Einstellungen löschst, ist alles
auf dem Gerät entfernt. Was bei deinen Diensten liegt, löschst du dort.

## Was die App nicht tut

- Keine Werbung und keine Werbe-SDKs
- Keine Analyse, kein Crash-Reporting, keine Nutzungsstatistik beim Anbieter
- Keine Werbe-ID (Advertising ID) und kein Geräte-Fingerprinting
- Kein Verkauf von Daten

## Deine Rechte

Dir stehen nach DSGVO die Rechte auf Auskunft, Berichtigung, Löschung, Einschränkung,
Datenübertragbarkeit und Widerspruch zu. Der Anbieter hat keine Diktate und keine
Nutzungsdaten von dir; was auf dem Gerät liegt, siehst und löschst du selbst, wie oben
beschrieben. Für Daten bei deinen Diensten wende dich an diese. Wenn du dennoch eine Frage
hast, erreichst du den Anbieter unter junolabs@julian-alt.de. Du hast außerdem das Recht, dich
bei einer Datenschutz-Aufsichtsbehörde zu beschweren.

## Alter

Dictomat richtet sich an Erwachsene ab 18 Jahren.

## Änderungen

Wird diese Erklärung geändert, steht das neue Datum oben. Ändert eine neue Version der App etwas
an diesen Aussagen, wird die Erklärung vor dieser Version aktualisiert.
