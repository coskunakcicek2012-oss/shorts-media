# Skills-Audit: skills.sh Top-Skills (> 700.000 Installationen)

**Stand:** 2026-11-03 · **Quelle der Zahlen:** [LinklyAI/best-skills](https://github.com/LinklyAI/best-skills) – tagesaktueller Export der skills.sh-Installationszahlen (`data/2026-11-03/rankings/top-installs.csv`).
skills.sh selbst war aus der Cloud-Umgebung nicht erreichbar (Netzwerk-Policy), daher dieser Umweg. Stichprobe: `find-skills` = 4.174.762 Installationen, deckt sich mit der skills.sh-Startseite (~4,2 Mio.).

**Ergebnis:** 52 Skills liegen über 700k. **5 davon installiert**, 47 bewusst nicht installiert (schon vorhanden, nicht relevant oder Risiko).

## Installiert (in `.claude/skills/`, gilt automatisch für jede Claude-Code-Session in diesem Repo)

| Skill | Quelle | Installs | Warum wir ihn brauchen |
|---|---|---|---|
| `hyperframes` | heygen-com/hyperframes @ `1071ff3` | 1.348.933 | Kern-Skill: Videos (auch Vertikal/Shorts, Captions, Titel) als HTML bauen und rendern. Der HyperFrames-Connector sagt selbst: In Claude Code nur mit diesen lokalen Skills nutzbar (`compose`/`render_video` sind dort gesperrt). |
| `hyperframes-cli` | heygen-com/hyperframes @ `1071ff3` | 1.387.516 | CLI-Bedienung: anlegen, prüfen, Vorschau, lokal/Cloud rendern. |
| `hyperframes-registry` | heygen-com/hyperframes @ `1071ff3` | 1.144.900 | ~450 fertige Bausteine: Übergänge, Kinetic Type, Captions, Overlays. |
| `media-use` | heygen-com/hyperframes @ `1071ff3` | 1.259.170 | Musik, SFX, Voiceover, Bilder, Transkripte für die Videos. |
| `frontend-design` | anthropics/skills @ `ca45fc4` | 1.066.774 | Offizieller Anthropic-Skill für hochwertige Web-/Landingpage-Designs. Haben wir bisher nicht. |

Alle Dateien sind 1:1 mit dem geprüften Upstream-Stand identisch (per `diff -r` geprüft). Lizenz: Apache-2.0 (beide).

**Hinweise zu den HyperFrames-Skills**
- `hyperframes-animation`, `hyperframes-core`, `hyperframes-creative` (ebenfalls > 900k) wurden von HeyGen offiziell eingestellt und in `hyperframes` und `media-use` zusammengeführt (Beleg: `packages/cli/src/utils/skillsManifest.ts`, `RETIRED_DOMAIN_SKILLS`). Mit den installierten Skills sind sie also abgedeckt.
- `media-use` sendet Nutzungsdaten an PostHog. Ohne HeyGen-Login sind sie anonym, nach dem Login sind sie mit E-Mail und Username des HeyGen-Kontos verknüpft. Abschalten mit der Umgebungsvariable `HYPERFRAMES_NO_TELEMETRY=1` oder `DO_NOT_TRACK=1`. Das ist in `.claude/settings.json` bereits gesetzt.
- `media-use` liest Keys auch aus einer `.env`-Datei im Projekt oder in übergeordneten Ordnern. Keys also nur gezielt dort ablegen.
- Für HeyGen-Funktionen (Avatar, HeyGen-TTS, Cloud-Render) braucht es `HEYGEN_API_KEY`. Optional sind `ELEVENLABS_API_KEY` und `GEMINI_API_KEY`. Ohne Keys laufen die lokalen/kostenlosen Wege.

## Nicht installiert – mit Begründung

### Schon vorhanden (Duplikat)
| Skill | Installs | Vorhanden als |
|---|---|---|
| find-skills (vercel-labs) | 4.174.762 | Auf Wunsch trotzdem installiert (2026-11-25, `.agents/skills/find-skills`, Commit `57217cf`), parallel zu `anthropic-skills:find-skills` |
| grill-me (mattpocock) | 1.483.241 | `anthropic-skills:grilling` |
| grilling (mattpocock) | 1.041.265 | `anthropic-skills:grilling` |
| handoff (mattpocock) | 1.086.343 | `anthropic-skills:handoff` |
| agent-browser (vercel-labs) | 1.347.594 | browser-use-Plugin + Playwright/Chromium sind vorinstalliert |
| hyperframes-animation / -core / -creative (heygen-com) | 1.005.122 / 930.805 / 916.856 | Eingestellt, Inhalt steckt jetzt in `hyperframes` + `media-use` (installiert) |
| reddit-automation (flowkit-labs) | 1.217.031 | `social-media-skills:reddit-marketing`. Der Skill selbst ist seriös (MIT, mit Offenlegungspflicht), enthält aber Werbelinks zu doany.ai. |

### Riskant bzw. Duplikat mit Kostenfalle – bewusst NICHT installiert
| Skill | Installs | Grund |
|---|---|---|
| ai-video-generation, ai-image-generation, ai-avatar-video, twitter-automation (101-skills/superpowers) | je ~937k | (1) Sie brauchen den Drittanbieter-Account inference.sh (`belt login`, kostenpflichtig) und eine Installation per `curl … \| sh`. (2) Alle vier zeigen fast identische Zahlen und identisches Wachstum (+60 %/Woche). Das deutet auf künstlich hochgetriebene Zahlen hin. (3) Wir haben dafür schon Higgsfield, Canva, ElevenLabs, vidIQ und `social-media-skills:ai-video`/`veo-3`/`kling`/`heygen`. |

### Nicht relevant für ein Shorts-/Media-Unternehmen
| Skills | Installs | Grund |
|---|---|---|
| grill-with-docs, improve-codebase-architecture, tdd, setup-matt-pocock-skills, triage, prototype, domain-modeling, teach, codebase-design, diagnosing-bugs (mattpocock) | 0,88–1,27 Mio. | Reine Softwareentwicklungs-Workflows. Für Dev-Arbeit sind die `engineering:*`-Skills vorhanden. |
| vercel-react-best-practices (vercel-labs) | 864.653 | Nur bei eigener React/Next.js-App relevant. |
| design-mobile-apps (designed-by-ai), ui-taste (uizze.sh) | 1,19 Mio. / 929k | App-/UI-Design. Wir bauen keine Apps. `frontend-design` + `design:*` decken Web ab. |
| lark-* (21 Skills, open.feishu.cn) | je ~840–845k | Nur für Feishu/Lark (chinesische Office-Suite). Wir nutzen Google Workspace, Notion und monday.com. |

## Optional (nicht in den Top 50, aber im selben HeyGen-Paket und sehr passend für Shorts)
`reverse-any-video` (ein virales Video als editierbares Projekt nachbauen), `style-sampling` (Episoden im bewährten Explainer-Stil), `slideshow`, `figma`, `remotion-to-hyperframes`. Bei Bedarf einfach aus `heygen-com/hyperframes/skills/` dazukopieren.

## Aktualisieren
```bash
npx skills add https://github.com/heygen-com/hyperframes --skill hyperframes --skill hyperframes-cli --skill hyperframes-registry --skill media-use
npx skills add https://github.com/anthropics/skills --skill frontend-design
```
(Oder Repo klonen und die Ordner aus `skills/` nach `.claude/skills/` kopieren. Vorher den Diff ansehen.)

## Update 2026-11-25
- **HyperFrames läuft jetzt als Plugin** (`hyperframes@hyperframes`, Version 0.9.94, Marktplatz `heygen-com/hyperframes`), eingetragen in `.claude/settings.json`. Jede Session in diesem Repo lädt es automatisch. Es bringt alle 9 HyperFrames-Skills mit und hält sie automatisch aktuell. Die bisherigen Einzelkopien in `.claude/skills/` (hyperframes, hyperframes-cli, hyperframes-registry, media-use) sind entfernt, damit nichts doppelt vorliegt.
- **`connect-apps-plugin/`** (Composio, aus `ComposioHQ/awesome-claude-skills` @ `be2a406`) liegt nur griffbereit im Repo und ist **nicht aktiviert**. Er speichert den Composio-API-Schlüssel unverschlüsselt in `~/.mcp.json`. Composio ist bereits als claude.ai-Connector verbunden. Nutzung nur lokal: `claude --plugin-dir ./connect-apps-plugin`, Schlüssel nur im Terminal eingeben.

## Update 2026-11-30 – anthropics/skills (@ `e4bb5d9`)
Neu installiert in `.claude/skills/` (Apache-2.0, 1:1 vom Original, geprüft – kein Netzwerkzugriff, keine Installationsskripte):
- `canvas-design` – Poster, Cover, Grafiken als PNG/PDF (inkl. Schriften).
- `theme-factory` – 10 fertige Farb-/Schrift-Themes für Slides, Dokumente, Landingpages.
- `slack-gif-creator` – animierte GIFs bauen (auch für Social Media nutzbar; braucht Python-Pakete pillow, imageio, numpy).

Bereits vorhanden, daher nicht installiert: `docx`, `pdf`, `pptx`, `xlsx`, `skill-creator` (als `anthropic-skills:*`), `claude-api` (eingebaut), `frontend-design` (im Repo, identisch mit neuestem Stand).
Nicht relevant: `brand-guidelines` (nur Anthropic-Markenfarben), `algorithmic-art`, `mcp-builder`, `web-artifacts-builder`, `webapp-testing` (Entwicklung), `internal-comms`, `doc-coauthoring`, `academy-guide`, `discernment-nudge`.

## Geprüft und bewusst nicht installiert (2026-11-30)
- `maya-mcp` (MCP-Server für Autodesk Maya): braucht eine lokale, kostenpflichtige Maya-Installation. Für Shorts zu aufwendig; 3D läuft bei uns über Higgsfield und HyperFrames. Neu prüfen, falls das Team Maya einsetzt.
- `anthropics/claude-cookbooks`: Code-Beispiele für Entwickler, keine passenden Skills.
- `anthropics/prompt-eng-interactive-tutorial`: kein Skill; Inhalt zusammengefasst in `PROMPT-LEITFADEN.md`.

## Update 2026-12-06 – earshot (Leonxlnx/earshot @ `7a7f7c5`, MIT)
Installiert in `.claude/skills/`:
- `earshot` – Soundeffekte per Textbefehl: über 900 Sounds (UI-Klicks, Whooshes, Foley, Ambience, Game-Sounds, Drums). Wird bei jedem Aufruf neu berechnet, frei nutzbar auch kommerziell, ohne Namensnennung. Kann außerdem Audio „anhören“ und beschreiben.
- `real-sound` – kompletter Ablauf für den Soundtrack von Code-Videos (z. B. HyperFrames): Cue-Liste, Musik und Effekte aus lizenzierten Quellen (Freesound, Mixkit) inkl. Lizenzprüfung, Mischung, Mastering, Credits.

Geprüft: Skripte rufen nur ffmpeg/ffprobe auf und laden für die Lizenzprüfung Seiten von Freesound/Mixkit. Keine Installationsskripte aus dem Netz.
**Voraussetzung:** Die Skills brauchen das Programm `earshot` (`pip install "earshot @ git+https://github.com/Leonxlnx/earshot"`, Python 3.10+, ffmpeg für mp3/ogg). Es ist noch nicht installiert. Optionales Hören per Google Gemini nur mit eigenem Schlüssel und ausdrücklicher Zustimmung (Audio wird dann zu Google hochgeladen).
- `sfxwright` (m4bwav/sfxwright @ `5fc118b`, MIT): geprüft, unbedenklich, aber kein Mehrwert – überschneidet sich mit `earshot` + `real-sound` (Sound-Erzeugung, Prüfung, Lizenzen). Neu prüfen, falls wir Stable Audio über einen eigenen ComfyUI-Server nutzen.
- `OpenMontage` (OpenMontageInc/OpenMontage @ `ba0f204`, **AGPL-3.0**): kein Skill, sondern ein komplettes Videoproduktions-System (ca. 140 Skills, 13 Abläufe wie clip-factory, podcast-repurpose, talking-head, localization-dub). Nicht installiert: gehört nicht ins Skills-Repo (braucht eigenen Code, Python, Node.js, ffmpeg), überschneidet sich stark mit Higgsfield, HeyGen, OpusClip, ElevenLabs, HyperFrames und earshot und braucht für gute Ergebnisse eigene kostenpflichtige KI-Konten (ca. 1–5 $ pro Video). Option für später: Testlauf auf dem Laptop in eigenem Ordner, zuerst ohne API-Schlüssel. Lizenz-Hinweis: interne Nutzung unproblematisch; wer den Code verändert und als Online-Dienst anbietet, muss den Quellcode offenlegen.

## Update 2026-12-12 – claude-video-vision (jordanrendric/claude-video-vision @ `4a4f990`, MIT, v1.4.0)
In `.claude/settings.json` als Plugin eingetragen (wie HyperFrames), jede Session in diesem Repo lädt es automatisch.
- **Zweck:** Claude kann Videos „ansehen“: Einzelbilder per ffmpeg plus Ton als Text mit Zeitstempeln. Auch YouTube-/Shorts-Links (per yt-dlp). Für Hook-, Schnitt- und Retention-Analyse eigener und fremder Shorts.
- **Ton-Verarbeitung wählbar:** Gemini API (erkennt auch Musik/Geräusche, Gratis-Kontingent, Daten gehen an Google), lokales Whisper (kostenlos, offline, für Kundendaten) oder OpenAI.
- **Geprüft:** Code lädt nur Whisper-Modelle (Hugging Face) und ruft die gewählte API auf; Installationshilfen werden nur angezeigt.
- **Voraussetzungen auf dem Rechner:** ffmpeg, für YouTube-Links yt-dlp; Einrichtung mit `/claude-video-vision:setup-video-vision`.
- **Hinweise:** Der MCP-Server wird bei jedem Start per `npx claude-video-vision@latest` aus npm geladen (immer neueste Version, nicht festgenagelt). YouTube-Download per yt-dlp verstößt formal gegen YouTubes Nutzungsbedingungen – fremde Videos nur analysieren, kein Material weiterverwenden.
