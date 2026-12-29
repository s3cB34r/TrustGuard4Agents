# TrustGuard for Agents

[![Lizenz: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Version](https://img.shields.io/badge/version-0.1-blue.svg)
![UNKNOWN? → fail closed](https://img.shields.io/badge/UNKNOWN%3F_%E2%86%92_fail_closed-red)

**Willkommen!** Wenn dein AI-Agent in deinem Auftrag Tools, Pakete
oder Modelle installiert, gibt dir TrustGuard eine einfache,
nachprüfbare Möglichkeit zu entscheiden, was hereinkommt — und was
draußen bleibt. Beginne mit dem [Quickstart](#quickstart) weiter
unten, lies die vollständigen Regeln in der [`SPEC.md`](SPEC.md) und
passe das Verfahren an dein eigenes Setup an. TrustGuard ist frei und
Open Source unter der [MIT-Lizenz](LICENSE).

Ein fail-closed arbeitendes Sicherheits-Gate-Verfahren für
AI-Agenten-Setups, die Tools, Pakete und Modelle von Dritten
installieren.

**Sprachen:** [English](README.md) | **Deutsch** | [简体中文](README.zh-CN.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [हिन्दी](README.hi.md) | [Español](README.es.md) | [Português](README.pt.md) | [Français](README.fr.md) | [Русский](README.ru.md) | [العربية](README.ar.md)

## Das Problem

AI-Agenten installieren zunehmend Software im Auftrag ihrer Betreiber:
Tools aus Repositories, Pakete aus Registries, Modellgewichte aus
Hubs — oft mit kaum mehr als einem flüchtigen Blick in eine README.
Ein einzelner Scanner-Lauf ist kein Freigabeverfahren, und „keine
Befunde" ist nicht dasselbe wie „geprüft und sicher".

## Die Idee

TrustGuard ist ein **Verfahren**, kein Framework und kein Stück
Software. Jedes externe Artefakt — ein Tool, ein Repository, ein
Paket, ein lokales Modell — durchläuft eine feste Folge von Stufen,
**bevor** es installiert oder ausgeführt wird. Jede Stufe erzeugt
eines von vier Verdikten:

| Verdikt | Bedeutung |
|---|---|
| **PASS** | Alle Pflichtstufen sind gelaufen, keine offenen kritischen Befunde, Evidenz dokumentiert. |
| **WARN** | Befunde oder Lücken mit einem begrenzten, ausdrücklich benannten Risiko. Nutzung nur mit der ausdrücklichen Freigabe des Owners. |
| **BLOCKED** | Keine Lizenz, eine kritische erreichbare Schwachstelle, unerklärte Datenexfiltration, eine fehlgeschlagene Prüfung des Ausführungsrisikos — oder der Owner sagt Nein. |
| **UNKNOWN** | Eine Stufe ist nicht gelaufen, ein Tool fehlte, oder die Quelle ließ sich nicht verifizieren. |

Drei Regeln halten das Ganze zusammen:

1. **UNKNOWN ist fail-closed.** Es wird niemals stillschweigend zu PASS.
2. **Der schlechteste relevante Einzelzustand einer Stufe entscheidet
   über das Gesamtverdikt.** Ein gutes Ergebnis in einer Stufe löscht
   niemals ein BLOCKED oder UNKNOWN in einer anderen aus.
3. **WARN erfordert eine menschliche Entscheidung.** Nur der Owner
   kann ein WARN freigeben — und eine Freigabe hebt niemals ein
   BLOCKED oder ein UNKNOWN auf.

Jeder Gate-Lauf wird **protokolliert**: was geprüft wurde, welche
Version und welcher Hash, wann, die Ergebnisse je Stufe, das
Gesamtverdikt und wer geprüft hat.

TrustGuard ersetzt keine Scanner. Es orchestriert vorhandene
Open-Source-Scanner und menschliche Freigabe zu einem einzigen
nachprüfbaren Entscheidungsverfahren.

## Inhalt des Repositories

- **`SPEC.md`** — die vollständige Gate-Spezifikation: Stufen 0–8,
  Verdikt-Logik, Entscheidungsregeln, Logging-Anforderungen,
  Eskalation.
- **`templates/adoption-prompt.md`** — eine kopierbare Prompt-Vorlage,
  mit der ein zweiter Agent (oder ein Reviewer-Agent) dasselbe Gate
  in seiner eigenen Umgebung übernehmen kann.
- **`templates/gate-log-template.md`** — eine leere Log-Vorlage zum
  Festhalten von Gate-Läufen.
- **`examples/synthetic-run.md`** — ein vollständig fiktiver
  Beispiel-Gate-Lauf, damit man das Format vor dem ersten echten Lauf
  sehen kann.
- **`LICENSE`** — MIT.

## Quickstart

1. **Lies `SPEC.md`** und entscheide, welche Stufen für jede
   Artefaktklasse in deiner Umgebung Pflicht sind (Tool, Paket,
   Modell).
2. **Erstelle ein Inventar** deiner Umgebung: Betriebssystem,
   Runtimes, bereits verfügbare Scanner, bereits installierte
   Software. Alles, was du nicht verifizieren kannst, startet als
   UNKNOWN.
3. **Richte ein Gate-Log ein** mit `templates/gate-log-template.md`,
   in welchem Register dein Setup auch arbeitet.
4. **Verifiziere dein Scanner-Setup** an einem absichtlich
   verwundbaren synthetischen Beispiel, bevor du ihm bei echten
   Kandidaten vertraust.
5. **Lass das Gate über alles Neue laufen**, ohne Ausnahme — auch
   über jeden Scanner, den du installieren willst, um das Gate selbst
   zu betreiben.

Um das Gate an einen weiteren Agenten in deinem Setup weiterzugeben,
übergib ihm `templates/adoption-prompt.md` mit ausgefüllten
Platzhaltern.

## Anpassung

Das Verfahren ist bewusst umgebungsunabhängig. Jedes Setup muss für
sich selbst festlegen: die Pflichtstufen je Artefaktklasse, wo das
Gate-Log liegt, und wie der Owner eine WARN-Freigabe erteilt (oder
verweigert). Diese Entscheidungen gehören in die eigenen
Betriebsnotizen, nicht in diese Spezifikation.

## Lizenz

MIT — siehe [LICENSE](LICENSE).
