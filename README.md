# Feder

[![Lizenz: CC0-1.0](https://img.shields.io/badge/Lizenz-CC0--1.0-lightgrey.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent_Skills-SKILL.md-555.svg)](https://agentskills.io/specification)

*Ordnung und Unterweisung für den Schreiber historisch anmutender Prosa*

Feder ist ein Werkzeug für künstliche Schreiber und zugleich eine Schrift für menschliche Leser, abgefaßt nach Art einer Unterweisung, wie man sie einem Schreiber mit auf den Weg gibt. Es kleidet deutsche Texte in den Ton des achtzehnten und neunzehnten Jahrhunderts, wahlweise in den Briefton, den biedermeierlichen oder den pathetischen Ton, und läßt den Sinn des Gesagten dabei unangetastet.

Von [mrbilly420](https://x.com/mrbilly420).

## Vom Gedanken dahinter

Die meisten Anweisungen an künstliche Schreiber beschreiben den gewünschten Ton von außen, in nüchterner Sprache unserer Tage. Diese Unterweisung geht den umgekehrten Weg: Sie ist selbst in jener Sprache abgefaßt, die sie vom Schreiber verlangt. So liest der Agent nicht bloß, wie er schreiben soll, er hört es bereits; die Anweisung ist zugleich ihr eigenes Muster.

## Wie man es einrichtet

```bash
git clone https://github.com/mrbilly420/feder.git ~/.agents/skills/feder
```

Je nach Agent gebührt dem Werkzeug ein anderer Platz:

| Agent | Für den eigenen Gebrauch | Für ein einzelnes Vorhaben |
| --- | --- | --- |
| Cursor, Codex | `~/.agents/skills/feder` | `.agents/skills/feder` |
| Cursor | `~/.cursor/skills/feder` | `.cursor/skills/feder` |
| Claude Code | `~/.claude/skills/feder` | `.claude/skills/feder` |

## Wie man es gebraucht

Man rufe das Werkzeug unter dem Namen `feder` herbei oder bitte den Agenten schlicht, einen Text in diesem Tone neu zu fassen. Wer keinen Werkzeugordner unterhält, dem genügt die Schrift [AGENTS.md](AGENTS.md).

## Ein Beispiel

Aus dem dritten Abschnitt der Unterweisung:

> *Vorlage:* „Danke für deine Hilfe gestern, ohne dich hätte ich das nie geschafft."
>
> *Briefton:* „Habt Dank für Eure Hilfe von gestern. Ohne sie wäre mir das Werk schwerlich gelungen."
>
> *Biedermeierlich:* „Schönen Dank, Liebster, für Deine Hand von gestern; ohne sie stünde ich noch immer ratlos am Gartentor."
>
> *Pathetisch:* „Was Du mir gestern gabst, vermag kein Dank zu erreichen; es war der Balken, der mich über den Abgrund trug."

## Was das Bündel enthält

- [SKILL.md](SKILL.md): die Unterweisung mit einem Kopf in YAML (`name: feder`)
- [AGENTS.md](AGENTS.md): dieselbe Schrift, jedoch ohne Kopf
- [LICENSE](LICENSE): CC0 1.0

## Von den Rechten

Das Werk steht unter [CC0 1.0 Universal](LICENSE). Es ist gemeinfrei und darf auch gewerblich genutzt werden, ohne daß man den Urheber nennen müßte.

## Von Beiträgen

Beiträge nimmt dieses Werk nicht an, weder Pull Requests noch Issues. Wer daran etwas zu bessern wünscht, der forke es und mache es sich zu eigen; die Lizenz gestattet es ohne weiteres.

## English

Feder rewrites German text into historically informed prose of the eighteenth and nineteenth centuries without changing the meaning. The idea behind it: most prompts describe a style from the outside, while Feder is written in the very style it asks for, so the instruction is also its own example. Install with the command above; the skill name and folder are `feder`. The same text lives in `SKILL.md` and `AGENTS.md`. Licensed under [CC0 1.0](LICENSE). This repo doesn't accept pull requests or issues: fork it and make it your own.
