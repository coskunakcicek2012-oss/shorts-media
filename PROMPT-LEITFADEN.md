# Prompt-Leitfaden für Shorts-Media

Wie wir Aufträge an Claude (und andere KI-Tools wie Higgsfield, HeyGen, ElevenLabs) so schreiben, dass beim ersten Versuch etwas Brauchbares herauskommt.

**Grundlage:** Anthropics offizieller Kurs [Prompt Engineering Interactive Tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial) (9 Kapitel plus Anhang), zusammengefasst und auf unsere Arbeit übertragen. Der Kurs stammt von 2024. Die Prinzipien gelten weiter, einzelne technische Details (Modellnamen, API-Tricks) haben wir weggelassen.

---

## Die Kurzfassung (zum Ausdrucken)

1. **Klar und direkt sein.** Sag genau, was du willst, für wen und in welchem Format.
2. **Kontext geben.** Wer sind wir, wer schaut zu, wozu ist das Ergebnis da?
3. **Eine Rolle vergeben.** „Du bist erfahrene TikTok-Skriptautorin …“
4. **Material und Auftrag trennen.** Texte, Transkripte und Daten in eigene Abschnitte mit `<tags>`.
5. **Format vorgeben.** Länge, Aufbau, Sprache, Tabelle oder Liste – lieber zeigen als beschreiben.
6. **Erst denken lassen, dann antworten.** Bei kniffligen Aufgaben: „Überlege zuerst …, dann schreibe …“
7. **Beispiele mitgeben.** Ein bis drei gute Beispiele wirken stärker als jede Beschreibung.
8. **Erfinden verhindern.** Erlauben, „weiß ich nicht“ zu sagen, und Aussagen am Material belegen lassen.
9. **Große Aufgaben in Schritte zerlegen.** Lieber drei kleine Prompts nacheinander als einen Monster-Prompt.

---

## 1. Grundaufbau eines Prompts

Ein guter Prompt hat fast immer diese Teile, in dieser Reihenfolge:

1. **Rolle / Kontext** – wer antwortet, für wen, warum
2. **Material** – Texte, Daten, Transkripte (in Tags)
3. **Auftrag** – was genau zu tun ist
4. **Regeln** – was erlaubt und was verboten ist
5. **Beispiele** (optional, aber oft entscheidend)
6. **Denken** – bei kniffligen Aufgaben erst überlegen lassen
7. **Format** – wie das Ergebnis aussehen soll

Regeln und Rollen, die *immer* gelten sollen, gehören in die Projekt- bzw. Systemanweisung, dann musst du sie nicht jedes Mal wiederholen.

> **Faustregel aus dem Kurs:** Stell dir vor, du gibst den Auftrag einer klugen neuen Kollegin am ersten Arbeitstag. Sie kennt weder uns noch unsere Kanäle. Alles, was sie wissen muss, gehört in den Prompt.

## 2. Klar und direkt

Claude errät keine unausgesprochenen Wünsche. Vage Prompts liefern Durchschnitt.

❌ *„Schreib ein Skript über Kaffee.“*

✅ *„Schreib ein Skript für einen 30-Sekunden-YouTube-Short über 3 Fehler beim Kaffeekochen zu Hause. Zielgruppe: 20–35, deutschsprachig, Einsteiger. Ton: locker, leicht frech. Der Hook muss in den ersten 2 Sekunden fallen. Gib mir: Hook, 3 Szenen mit Sprechertext und Bildbeschreibung, Call-to-Action. Maximal 80 gesprochene Wörter.“*

Tipp: Wenn du eine bestimmte Sache **unbedingt** willst (z. B. „nur auf Deutsch“, „keine Emojis“), sag es ausdrücklich.

## 3. Rollen vergeben

Eine Rolle ändert Ton, Fachwissen und Blickwinkel spürbar.

✅ *„Du bist eine Social-Media-Strategin mit 10 Jahren Erfahrung mit viralen Kurzvideos im deutschsprachigen Raum. Bewerte die folgenden 5 Hooks …“*

Je genauer die Rolle (Branche, Erfahrung, Publikum), desto besser.

## 4. Material und Anweisungen trennen

Sobald du Texte, Transkripte, Kommentare oder Zahlen mitgibst: in **XML-Tags** einpacken. So verwechselt Claude dein Material seltener mit deinem Auftrag.

```
Hier ist das Transkript unseres letzten Videos:
<transkript>
… (Text einfügen) …
</transkript>

Hier sind die 20 häufigsten Kommentare:
<kommentare>
… (Kommentare einfügen) …
</kommentare>

Auftrag: Finde die 3 Fragen, die Zuschauer am häufigsten stellen,
und schlage zu jeder eine Idee für einen Folge-Short vor.
```

Der Name des Tags ist egal, er sollte nur klar sein (`<skript>`, `<briefing>`, `<daten>`).

## 5. Ausgabeformat vorgeben

Sag genau, wie das Ergebnis aussehen soll – am besten mit einer Vorlage.

✅ *„Antworte als Tabelle mit den Spalten: Sekunde | Bild | Sprechertext | Texteinblendung.“*

✅ *„Schreib jeden Titelvorschlag in eigene `<titel>`-Tags, damit ich sie automatisch weiterverarbeiten kann.“*

✅ *„Nur das Skript, keine Einleitung, keine Erklärung danach.“*

## 6. Erst denken, dann antworten

Bei Aufgaben mit Abwägung (Bewertung, Auswahl, Analyse) wird das Ergebnis besser, wenn Claude erst überlegt.

✅ *„Analysiere zuerst in `<analyse>`-Tags, was die 3 erfolgreichsten Videos gemeinsam haben (Hook, Länge, Thema, Schnitt). Gib danach in `<empfehlung>`-Tags 5 konkrete Ideen für nächste Woche.“*

Wichtig: Das Denken muss **vor** der Antwort stehen, nicht danach. (Neuere Modelle mit eingebautem Denkmodus machen das teils automatisch, ausdrücklich verlangen schadet aber nicht.)

## 7. Mit Beispielen arbeiten (Few-Shot)

Beispiele sind das stärkste Werkzeug, um Stil und Format zu treffen.

```
Schreib 5 neue Hooks im Stil dieser Beispiele:

<beispiel>Niemand sagt dir das, aber dein Kaffee ist zu heiß.</beispiel>
<beispiel>Ich habe 30 Tage nur Leitungswasser getrunken. Tag 12 war seltsam.</beispiel>
<beispiel>Dieser 2-Euro-Trick spart dir jeden Monat 40 Euro.</beispiel>

Thema der neuen Hooks: Morgenroutine.
```

Tipps:
- 2–3 Beispiele reichen meist.
- Beispiele sollten unterschiedlich sein, sonst kopiert Claude zu stark.
- Nimm echte Top-Performer aus euren Kanälen.

## 8. Halluzinationen vermeiden

Claude kann Dinge erfinden (halluzinieren), vor allem wenn die Antwort nicht im Material steht. Gegenmittel:

- **Erlaubnis zum Passen:** *„Wenn die Information nicht im Material steht, schreib ‚nicht im Material‘. Erfinde nichts.“*
- **Erst Belege, dann Antwort:** *„Zitiere zuerst die relevanten Stellen aus dem Transkript in `<zitate>`-Tags. Beantworte die Frage danach nur auf dieser Grundlage.“*
- **Zahlen, Namen, Statistiken, Studien** immer selbst prüfen, bevor sie in ein Video kommen.

## 9. Komplexe Prompts von Grund auf

Für wiederkehrende, wichtige Aufgaben lohnt sich ein ausgearbeiteter Prompt. Vorlage:

```
[1. ROLLE]
Du bist Chefredakteurin für unseren YouTube-Shorts-Kanal „…“.

[2. KONTEXT]
Unser Kanal erklärt Alltagswissen in unter 45 Sekunden.
Zielgruppe: 18–35, deutschsprachig. Ton: locker, faktenbasiert, nie reißerisch.

[3. MATERIAL]
<briefing>
… Thema, Quellen, Wünsche …
</briefing>

[4. AUFTRAG]
Schreib ein fertiges Skript für einen Short zu diesem Thema.

[5. REGELN]
- Hook in den ersten 2 Sekunden
- maximal 90 gesprochene Wörter
- jede Faktenaussage muss im Briefing belegt sein
- keine Emojis im Sprechertext

[6. BEISPIEL]
<beispiel>
… ein gelungenes Skript von uns …
</beispiel>

[7. DENKEN]
Überlege zuerst in <planung>-Tags: Was ist die überraschendste Aussage? Womit steigen wir ein?

[8. FORMAT]
Gib danach das Skript als Tabelle: Sekunde | Bild | Sprechertext | Einblendung.
```

Solche Vorlagen am besten speichern (z. B. als gespeicherte Vorlage oder Skill), damit das ganze Team sie nutzt.

## Anhang: Fortgeschrittene Techniken

- **Prompts verketten:** Großen Auftrag in Schritte teilen und das Ergebnis eines Schritts in den nächsten geben. Beispiel: (1) 20 Themenideen → (2) die 5 besten auswählen und begründen → (3) zu jedem ein Skript → (4) Skripte kritisch prüfen und verbessern lassen.
- **Selbstkorrektur:** *„Prüfe dein Skript gegen die Regeln oben und liste jeden Verstoß auf. Korrigiere danach.“*
- **Eigene Quellen nutzen (Suche & Retrieval):** Claude kann in euren Dokumenten (Briefings, Transkripte, Markenrichtlinien) oder im Web suchen und daraus antworten. Gib die Quellen mit oder sag, wo gesucht werden soll, und verlange Belege.
- **Werkzeuge nutzen:** Claude kann über Connectoren und Skills echte Aktionen ausführen (z. B. Video-Statistiken holen, Bilder erzeugen). Dann im Prompt sagen, *welches* Werkzeug wofür genutzt werden soll.
- **Testen statt raten:** Wichtige Prompts mit mehreren Beispielen ausprobieren und die Ergebnisse vergleichen, bevor sie zum Standard werden.

---

## Spezial: Prompts für Bild- und Video-KI

Für Bild- und Videogeneratoren (Higgsfield, HeyGen, Veo, Kling usw.) gelten dieselben Grundideen, nur konkreter auf das Bild bezogen:

- **Motiv** – wer oder was, wie sieht es aus
- **Handlung** – was passiert (bei Video: in welcher Reihenfolge)
- **Umgebung** – Ort, Tageszeit, Wetter
- **Kamera** – Einstellung (Nahaufnahme, Totale), Bewegung (Schwenk, Zoom), Perspektive
- **Licht und Stil** – z. B. „weiches Morgenlicht, warmer Farbton, realistisch, 35-mm-Look“
- **Format** – 9:16 für Shorts/Reels/TikTok, Länge in Sekunden
- **Ausschlüsse** – was nicht vorkommen soll (Text im Bild, Logos, zusätzliche Personen). Manche Modelle überlesen Verneinungen, daher lieber positiv formulieren: „leerer Hintergrund“ statt nur „keine Personen“.

✅ *„9:16, 6 Sekunden. Nahaufnahme einer Hand, die frisch gemahlenen Kaffee in einen Filter gibt. Langsamer Push-in der Kamera. Weiches Morgenlicht von links, Dampf steigt auf. Realistischer Look, warme Farben. Kein Text, keine Logos.“*

## Spezial: Prompts für Stimme und Avatar (ElevenLabs, HeyGen)

- **Text fürs Sprechen schreiben:** kurze Sätze, Zahlen und Abkürzungen ausschreiben („zwanzig Prozent“ statt „20 %“).
- **Stimme beschreiben:** Alter, Tonlage, Tempo, Stimmung (z. B. „junge Frauenstimme, energisch, etwas schneller als normal“).
- **Aussprache sichern:** schwierige Namen und Fachwörter so schreiben, wie sie gesprochen werden, oder ins Aussprache-Wörterbuch eintragen.
- **Pausen und Betonung:** Absätze und Satzzeichen bewusst setzen; wichtige Wörter an den Satzanfang oder ans Satzende.

Und unsere Hausregel: **Vor jeder Bild- oder Videogenerierung erst ein Storyboard zeigen und freigeben lassen.**
