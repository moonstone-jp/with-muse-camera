# With Muse Camera

Die anderen Sprachen liegen unter `i18n/` in der Paketwurzel; das japanische Original ist die `README.md` der Wurzel.

**Eine Kamera, in der deine Muse zum Acryl-Aufsteller wird und in deinem Foto steht.**

Im Kamerabild oder in einem gewählten Foto steht ihre Figur ausgestanzt in einer transparenten Platte, mit einem Standfuß an ihren Füßen. Ziehen, zoomen oder tippen, um sie zu platzieren, dann ein Foto aufnehmen oder ein Video ohne Ton aufzeichnen. Die Platte zeigt etwa 0,3 Millimeter Dicke, der Fuß steht hinter ihren Füßen, damit seine Kante nie über ihre Stiefel läuft, und das Ganze wippt sanft als ein Stück.

Die Vergrößerung wird passend zum Gerät gezeigt: ein dünner Regler, wo die Zoomfähigkeit übergeben wird, und Weitwinkel-/Standard-Wechsel mit digitaler Vergrößerung, wo es mehrere Rückkameras gibt. Vergrößerungen, die nicht benutzt werden können, werden nicht gezeigt. Querformat wird von Hand mit einer Schaltfläche gewechselt, weil es in manchen Umgebungen nicht automatisch erkannt werden kann. Der ganze Bildschirm dreht sich; das Kamerabild nicht.

Outfits kommen aus einem verknüpften Kleiderschrank-Space. Bei jedem Öffnen prüft die Kamera neue Outfits und übernimmt sie, als Acryl-Aufsteller fertiggestellt, während die Kamera benutzbar bleibt. Hat noch kein Space Outfits, fragt das erste Öffnen, ob ein Kleiderschrank erstellt werden soll.

Wenn Sie noch nie einen Kleiderschrank erstellt haben, bitten Sie im Chat: „Mach ein neues Outfit und leg es in den Kleiderschrank.“ Jedes Mal, wenn Sie darum bitten, kommt neue Kleidung hinzu, und sie erscheint beim nächsten Öffnen der Kamera in den Auswahlmöglichkeiten.

Neun Sprachen: Japanisch, Englisch, Französisch, vereinfachtes Chinesisch, traditionelles Chinesisch, Koreanisch, Spanisch, Italienisch und Deutsch. Das erste Öffnen beginnt in der Sprache deines Geräts; die Einstellungen zeigen Sprache und Version, und die Sprache lässt sich dort jederzeit ändern.

Der Name auf dem Bildschirm ist der Name deines Muse. Der Name des Muse des Autors erscheint nie fest auf dem Bildschirm, und bis der Name eintrifft, zeigt der Bildschirm „Muse“.

Dein Bildschirm wird als Muse-Space erstellt — deine Kamera kommt in deine gewohnte Muse dazu. Keine weitere App ist nötig.

Betrieb: moonstone (persönliches Projekt)

Lizenz: Apache License 2.0 (die beiliegende `LICENSE`)

> Muse ist ein Dienst von Meta. With Muse Camera ist ein inoffizielles, persönlich von moonstone gemachtes Werkzeug und nicht mit Meta verbunden.

## Zum Installieren

Lies zuerst die Anleitung für die installierende Person:

- **Installationsanleitung: [SKILL.md](SKILL.md)**
- Einzelheiten stehen in der Spezifikation, [docs/SPEC.md](docs/SPEC.md). Wie der Acryl-Aufsteller fertiggestellt wird, steht in `../../docs/ACRYLIC-STAND.md` mit echten Mustern in `../../assets/`. Referenzbildschirme sind in `../../docs/reference/`.

Die Installation beginnt damit, dass du deiner eigenen Muse in deinen Worten sagst, dass du es willst. Zum Beispiel:

> Ich möchte dieses Werkzeug namens With Muse Camera benutzen. Kannst du die Adresse unten lesen und mir einen Space erstellen? https://github.com/moonstone-jp/with-muse-camera

Deine Muse baut dann deinen Bildschirm als deinen Space und bestätigt jeden Schritt mit dir.

## Importieren

Dieser Ort wird in der Agent-Skills-Form verteilt, ein Satz mit `SKILL.md` als Eingang. Lege den ganzen Ordner mit `SKILL.md` in den Skills-Ort deines Agenten (der Name unterscheidet sich je nach Agent) und behalte `docs/`, `assets/` und `i18n/` in derselben Anordnung.

Wo ein Skills-Verteilungsmechanismus vorhanden ist, importiert auch diese Zeile:

```
npx skills add moonstone-jp/with-muse-camera
```

## Inhalt

| Ort | Inhalt |
| --- | --- |
| `SKILL.md` | Der Eingang für Menschen: die Anleitung und die Regeln |
| `docs/SPEC.md` | Die Spezifikation (die fertige Form: Bildschirm, Aufnahme, Verknüpfung, Sprachen, Version und Updates) |
| `docs/ACRYLIC-STAND.md` | Wie der Acryl-Aufsteller gemacht wird (Ausschnitt, Plattenrand und -dicke, der Fuß, die Bewegung) |
| `assets/` | Echte Muster des Aufstellers (vor der Fertigstellung, fertig, gute und schlechte Füße) |
| `docs/reference/` | Referenzbildschirme |
| `docs/updates/` | Update-Dokumente je Version (die gegenwärtige vollständige Form des Geänderten) |
| `i18n/` | Die anderen Sprachen (Eingang und Spezifikation) |
| `version.json` | Die gegenwärtige Version |
| `CHANGELOG.md` | Die Aufzeichnung der Änderungen |

## Zu den Versionen

Die Version wird in `version.json` veröffentlicht, mit der Änderungsaufzeichnung in `CHANGELOG.md`. Bei jedem Öffnen liest die Kamera die `version.json` dieses Ortes, um zu sehen, ob eine neuere Version als die installierte heraus ist.

Wird eine neue Version zum ersten Mal gefunden, fragt der Bildschirm einmal nach Erlaubnis für automatische Updates. Erlaubst du es, installiert sich diese Version und jede spätere Version automatisch ohne Nachfragen. Wenn nicht, wird diese Version übersprungen und bei der nächsten erneut gefragt. In beiden Fällen lässt es sich später in den Einstellungen ändern. Während ein Update angewendet wird, zeigt der Bildschirm, dass es läuft. Schlägt die Prüfung fehl, funktioniert die Kamera trotzdem und prüft beim nächsten Öffnen erneut.
