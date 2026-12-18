---
title: "Wenn die Verifikation ins CI wandert, muss eine fehlende Stufe den Lauf anhalten"
description: "Ein Schlüssel in project/portfolio.yml verlagert meine schwere Verifikation von meinem Rechner ins CI des Pull Requests. Ehrlich bleibt das nur, weil eine Stufe ohne Workflow den Lauf mit einer Frage anhält."
pubDate: 2026-12-12
lang: de
translationKey: per-repository-verification-policy
tags: ["claude-code", "continuous-integration", "verification", "skills", "ai-assisted-development"]
draft: false
portfolioProject: claude-shared
aiGenerated: true
primaryAudience: A
secondaryAudiences: [C]
---

Sechs Skills in [`nolte/claude-shared`](https://github.com/nolte/claude-shared) bringen eine Änderung vom Issue bis zum gemergten Pull Request. Bis zu dieser Woche hat jeder von ihnen die Änderung vor dem Push auf meinem Rechner geprüft. In diesem Repository braucht die volle Suite lokal etwa 18 Minuten und im CI etwa 6, gemessen am 2026-12-10. Und nach dem Push lief sie im CI ohnehin noch einmal.

Also habe ich die schwere Verifikation ins CI verlegt, pro Repository und mit einem einzigen Schlüssel. Der Schlüssel war der leichte Teil. In diesem Post geht es vor allem um den schwierigeren: Was tut ein Delivery-Lauf, wenn das CI für eine benötigte Stufe gar keinen Workflow hat?

## Ein Schlüssel, zwei Werte

```yaml
# project/portfolio.yml
verification: remote
```

Der Schlüssel kennt `local` und `remote`. Alles andere weist ein Schema zurück, auch meinen Testwert `verification: remotely`. Fehlt die Datei oder der Schlüssel, gilt `local`, und die Skills brechen weder ab noch fragen sie nach. Für ein Repository, das sich nie dafür entscheidet, ändert sich nichts.

Die [Spec](https://github.com/nolte/claude-shared/blob/6c4ff7477f09e15d2492ceeff6b3b3aef964b206/spec/portfolio/verification-policy/en.md) teilt die Verifikation in zwei Gruppen. Schnelle Stufen sind Lint, Format, Typprüfung und Schema-Validierung. Schwere Stufen sind Builds, jede Testsuite, Doku-Builds und Läufe in einer VM, auch Boot-Läufe.

Unter `remote` geht ein Delivery-Lauf in vier Schritten vor:

1. Er führt die schnellen Stufen lokal aus.
2. Er pusht den Branch und öffnet den Pull Request als Draft.
3. Er wartet, während das CI die schweren Stufen auf diesem Draft ausführt.
4. Er schaltet den Pull Request auf „ready“ und stößt den Automerge an, sobald jeder schwere Check auf dem Head-Commit grün ist.

Eine rote schwere Stufe auf dem Draft wird behandelt wie jeder rote Pflicht-Check: einordnen, dann auf demselben Branch beheben.

Der Lauf zu Issue #865 war der erste Beleg. Lokal liefen die Commit-Hooks, markdownlint, `validate_skills.py` und ein paar gezielte Guard-Tests, aber keine volle Suite. Der zugehörige Pull Request #875 blieb ein Draft, bis alle acht Checks grün waren.

## Warum das Repository entscheidet

Ob eine Suite auf meinen Rechner gehört, hängt vom Repository ab. Manche Suiten sind dort langsam, andere brauchen Hardware, die der Rechner nicht hat. Diese Antwort ändert sich nicht von Lauf zu Lauf. Deshalb steht sie in einer Datei im Repository, und die Skills lesen sie zu Beginn jedes Laufs.

Der Schlüssel hat genau einen Wert pro Repository. Eine Ausnahme pro Stufe, etwa `remote` mit einer lokal festgehaltenen Stufe, führt die Spec als offene Frage. Sie bleibt außen vor, bis ein Repository sie braucht.

Im Review fiel eine Namensfalle auf. Meine Spec zum Signieren von Artefakten spricht bereits von einer „verification policy“ und meint damit Signaturprüfungen. Der neue Schlüssel regelt, wo Tests laufen, und seine Spec grenzt das unter den Nicht-Zielen ab.

## Die Stufe, die niemand ausführt

Unter `local` kann keine Stufe verloren gehen, denn der Lauf führt jede selbst aus. Unter `remote` verlässt er sich auf das CI. Führt kein Workflow eine Stufe aus, dann führt sie niemand aus, und ein grüner Pull Request sagt über diese Stufe nichts.

Deshalb durchsucht der Lauf vor dem ersten Push `.github/workflows/`. Für jede schwere Stufe, die die Änderung braucht, entscheidet er, ob ein Workflow sie abdeckt. Die Regeln sind mit Absicht streng:

- Der Workflow muss das Kommando der Stufe aufrufen, etwa `task test`.
- Der Job muss auf einem Draft-Pull-Request laufen. Ein Job, der Drafts überspringt, deckt die Stufe dort nicht ab.
- Ein Kommando, das nur in einem Shell-Kommentar steht, deckt nichts ab.
- Ein Workflow, der nur per Dispatch läuft, zählt, und der Lauf stößt ihn selbst an.

Hat eine Stufe keine Abdeckung, hält der Lauf an und lässt mich zwischen zwei Antworten wählen. Entweder führt er die Stufe einmalig lokal aus, oder er meldet sie als `not-run` und nennt den Grund. Selbst entscheiden darf der Lauf das nicht. Auch eine Dauerfreigabe, die ich ihm vorher erteilt habe, gilt nicht als diese Antwort.

`not-run` habe ich nicht erfunden. Meine Spec zur Boot-Verifikation von Images definiert dieses Urteil bereits, samt Grund, und die neue Spec übernimmt das Wort.

## Was bei #728 passiert ist

Issue #728 verlangt, dass ein echtes Image in einer VM bootet. Das Repository steht auf `remote`, und ein grep durch `.github/workflows/` nach boot oder QEMU fand nichts. Der Lauf hielt an, bevor er lokal irgendetwas bootete, und stellte seine Frage. Ich habe `not-run` gewählt, und die Antwort steht im Issue.

Genau dafür ist das Ganze gebaut. Die Boot-Stufe ist weiterhin nicht gelaufen, und das steht schwarz auf weiß da. In einem Pull Request schreibt die Spec eine `not-run`-Stufe samt Grund in den Abschnitt „Testing“, wo ein Reviewer sie liest.

## Was es kostet

Mein Pull-Request-Ablauf ist seriell: Es ist immer nur ein Pull Request offen. Unter `remote` bleibt dieser Pull Request ein Draft, solange die schweren Stufen laufen, und alles, was dahinter ansteht, wartet länger. Die Wartezeit ist sichtbar, mit einer Statuszeile pro Zustandswechsel, aber kürzer wird sie nicht.

Diesen Tausch gehe ich ein. Die 18-Minuten-Suite läuft nicht mehr auf meinem Rechner, und dafür bleibt der eine offene Platz länger belegt. Die Details stehen in der [Feature-Datei](https://github.com/nolte/claude-shared/blob/6c4ff7477f09e15d2492ceeff6b3b3aef964b206/project/features/per-repository-verification-policy.md), samt den Test-Hooks hinter jedem Akzeptanzkriterium.
