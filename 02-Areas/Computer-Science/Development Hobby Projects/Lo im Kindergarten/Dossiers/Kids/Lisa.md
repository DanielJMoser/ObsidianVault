---
typ: kind
familie: ["[[Angela Schrute]]", "[[Dwight Schrute]]"]
im_spiel: true
---
# Lisa

> Das Mädchen aus Scranton, das jeden Tag als Letzte abgeholt wird und Lo am Abend die längsten Geschichten erzählt.

## Eckdaten

- **Alter:** 5, geboren am 30. April 2021. Vorschuljahr. (Vorschlag)
- **Wohnen:** Altbauwohnung im Saggen.
- **Herkunft:** Scranton, Pennsylvania. Mit einem Jahr nach Innsbruck gekommen.
- **Allergien:** keine.
- **Garderobe (geplant, #171):** Zeichen Schiff, ein gelber Regenmantel mit Kapuze und Kordel (ChairYolk), gelbe Hausschuhe. Haken West 5.
- **Stimme:** Hochdeutsch, deutlich, ein bisschen erwachsen. „Und dann" ist ihr Wort.
  - Das Deutsch steht für das Pennsylvania Dutch, das sie eigentlich spricht. Weder sie noch sonst jemand redet darüber.
  - Mama, Papa und Oma haben bei ihr keinen Artikel.

## Kanon

- Quelle: [[Besetzung]]. Bis Dezember 2026 hieß sie Ida Behrens und kam aus Hamburg.
- Entschieden mit dem Entwickler am 2026-12-26: Sie kommt aus Scranton, ihre Eltern sind [[Angela Schrute]] und [[Dwight Schrute]]. Ihr Faden bleibt gleich.

## Oberfläche

- Wird jeden Tag als Letzte abgeholt, jede Woche von einer anderen jungen Frau.
- Hilft am Ende des Tages ungefragt beim Aufräumen. Weiß, wo alles hingehört.
- Erzählt gern und lang, mit vielen „und dann".

## Entdeckbar

- **Wer heute kommt.** „Diese Woche holt mich die Neue. Die heißt Lucía. Glaub ich." Im Spiel: Fact `die_neue`, über `essen` (#161).
- **Mama und Papa.** „Mama hat fast immer Dienst. Und Papa ist auf dem Feld, bei den Rüben." Im Spiel: Fact `dienst`, über `wochenende` (#161).
- **Das Versprechen.** „Jassis Mama hat gesagt, wir dürfen bald im Council® mitmachen." Siehe [[Der versprochene Sitz]]. Im Spiel: Fact `versprechen`, als Anvertrauen auf `wochenende` (#161).

## Verborgen

⚠ Der eine schwere Faden der Lore. Leise und glaubwürdig gespielt, ohne Drama.

- Daheim fragt sie keiner, wie ihr Tag war. Die Mama fragt das Au-pair. Es fehlt ihr an nichts außer an jemandem, der zuhört.
- Darum erzählt sie es Lo, am Abend, wenn alle anderen weg sind. Hört Lo zu, erzählt sie mehr. Hört Lo nicht zu, wird sie still.
- Am Ende einer Geschichte fragt sie oft etwas, um zu prüfen, ob noch wer zuhört: „Und was glaubst du, was dann passiert ist?"
- Ihre Zeichnungen nimmt sie mit heim. Dort bleiben sie in der Tasche.

## Motive

- **Will:** dass ihr wer zuhört. Dazugehören, wie die Eltern, nur weiß sie das nicht.
- **Fürchtet:** dass heute keiner kommt. Es ist noch nie passiert, aber einmal war die Neue eine halbe Stunde zu spät.
- **Würde nie:** sich beschweren.

## Beziehungen

- [[Angela Schrute]]: Mama. Meistens im Dienst.
- [[Dwight Schrute]]: Papa. Meistens bei den Rüben. Bringt sie am Montag, Mittwoch und Freitag.
- [[Leni]]: auch neu, auch nicht von hier. Das verbindet. Freundinnen, beidseitig (#155).
- [[Leopold]]: redet so, dass sie ihn gut versteht. Hört ihm als Einzige bis zum Ende zu. Freunde, beidseitig (#155). Sie mag ihn, weil er immer etwas Interessantes zu erzählen weiß und ihr alles nett und geduldig erklärt; das kann Lo von ihr erfahren (#155, Q14). Er hält es für Interesse an Geschichte.
- **Die Oma in Scranton:** Lisa faltet Schiffe aus Zeitung und setzt sie in den Inn. Sie sollen bis zur Oma nach Amerika fahren.

## Intrigen

- [[Der versprochene Sitz]]: **Weiß**, dass „wir bald mitmachen dürfen". **Verbirgt** nichts. **Will**, dass die Mama dann öfter da ist. Sie glaubt, das hängt zusammen.
  - Im Spiel (#161): Beides sagt sie erst als Anvertrauen auf `wochenende`, wenn Lo lange zugehört hat. Hannah sagt es früher und als „zurück" (#163).

## Kid-Profile (entschieden, #161)

Gegrillt mit dem Entwickler am 2026-10-20, umgeschrieben am 2026-12-26. Das Profil ist `placeholder: true`; jeder Text ist ein Platzhalter für den Durchgang des Entwicklers. Die Fäden aus *Entdeckbar* kommen über Facts, `reveals` und ein Anvertrauen hinein; *Verborgen* bleibt draußen.

**Der Gedanke dahinter:** *Verborgen* sagt: „Hört Lo zu, erzählt sie mehr. Hört Lo nicht zu, wird sie still." Das tut die Mechanik schon. Talk hebt das Vertrauen, ab `confideThreshold` (12) kommt das Anvertrauen, es verblasst wieder mit dem Vertrauen, und unter `refusalThreshold` (3) kommt die Refusal. Der Faden wird gespielt, ohne dass eine Zeile ihn ausspricht.

- **name:** Lisa
- **summary:** „Lisa erzählt gern und lang, mit vielen ‚und dann'. Sie weiß, wo alles hingehört, und hilft am Ende des Tages ungefragt beim Aufräumen. Abgeholt wird sie als Letzte."
  - Nur Oberfläche. Das Spiel zeigt keine Reihenfolge beim Abholen; ohne den letzten Satz fehlte diese Oberfläche ganz. Die wechselnden jungen Frauen hört Lo erst über `die_neue`.
- **refusal:** „Ich muss los, Lo. Wirklich." Lisa bleibt aber stehen.
- **Facts:**
  - `birthday`: „Hat am 30. April Geburtstag." Wird nicht verraten, wie bei allen; der Tag fällt nach den Lauf.
  - `hafen`: „Hat eine Oma in Scranton. Lisa schickt ihr Papierschiffe über den Inn." Die Id bleibt `hafen`.
  - `die_neue`: „Wird von ‚der Neuen' abgeholt. Jede Woche kommt eine andere."
  - `dienst`: „Sagt fast jeden Tag: ‚Mama hat Dienst. Papa ist bei den Rüben.'"
  - `versprechen`: „Sagt, Jassis Mama hat versprochen, dass Lisas Eltern bald im Council of Parents® mitmachen dürfen."
- **Eigenes Topic:** `hafen`, „Die Papierschiffe", freigeschaltet über `hafen`.
- **Eigene Activity:** `schiffe`, „Papierschiffe falten", freigeschaltet über `hafen` (ein Fact für Topic und Activity, wie Jassis `kochbuch`). Damit gilt das Papierschiff an der Figur (#158).
- **Reaktionen:**

| Topic | Taste | Zeile | reveals |
|---|---|---|---|
| `wetter` | likes | „Als es so geregnet hat, hab ich Oma in Scranton ein Schiff geschickt, aus Zeitung. Und dann hat Papa alle Autos angehalten, damit keins drüberfährt. Und dann ist es in den Gully gefallen. Papa sagt, da geht es auch zum Inn." | `hafen` |
| `tiere` | likes | „Im Garten war ein Regenwurm. Und dann hat Leopold mir erklärt, dass der zehn Herzen hat. Den kann man alles fragen, der erklärt es dann ganz lange." | `leopold`/`erklaert_gern` |
| `essen` | likes | „Nudeln sind lecker! Die kocht bei uns die Neue, die holt mich auch immer ab. Jede Woche kommt eine andere, und dann gibt es wieder Nudeln." | `die_neue` |
| `wochenende` | dislikes | „Am Wochenende hatte Mama Dienst. Papa war bei den Rüben. Ich hab ein Bild gemalt." Mehr sagt Lisa dazu nicht. | `dienst` |
| ↳ Anvertrauen | likes | „Jassis Mama hat gesagt, wir dürfen bald im Council® mitmachen. Die haben ganz oft Sitzung, und dann ist Mama öfter hier. Und dann kann sie mich gleich mitnehmen." | `versprechen` |
| `monster` | indifferent | „Bei uns sind keine. Du, Lo, Mama und Papa dürfen bald im Council® mitmachen! Das hat Jassis Mama versprochen." | `versprechen` |
| `hafen` | likes | „Ich falte Schiffe aus der Zeitung, und dann setzen wir sie in den Inn. Auf einem war das Kreuzworträtsel drauf, das war noch gar nicht fertig. Und dann ist es weggeschwommen. Die fahren alle zu Oma nach Amerika." | — |

  - **Die Ketten:** `wetter` → `hafen` → Topic `hafen` und Activity `schiffe`. `wochenende` → `dienst`; ab `confideThreshold`, wenn Lo `dienst` kennt, das Anvertrauen mit dem Versprechen.
  - **Das Wochenende ist ihr einziges dislikes.** Sie beschwert sich nie (*Motive*). Darum zeigt es sich als Fehlen: Überall erzählt sie mit „und dann", beim Wochenende sagt sie drei kurze Sätze und dann nichts mehr. Unter Vertrauen 12 kostet das Thema Vertrauen; darüber ist es genau das Thema, auf dem sie sich öffnet. Vorbild im Kanon: Miras `essen`.
  - **Das Anvertrauen trägt das Versprechen und die Hoffnung.** Die Hoffnung („dann ist Mama öfter hier") steht in der Intrige unter **Will**, nicht in *Verborgen*. Das Versprechen kommt ohnehin über drei Kinder heraus; Hannah trägt es als gewöhnliches Reveal („zurück", #163), bei Lisa darf es spät kommen. Wer Lisa vernachlässigt, hört es von ihr nie. Gebaut wie Matteos rotes Auto (#162).
  - **`tiere`:** Sie erzählt weiter, was Leopold ihr erklärt hat.
  - **Lucía** passt zu den Au-pairs „aus Spanien, Dänemark, Polen" ([[Angela Schrute]]).
  - Geschmack: drei likes, ein indifferent, ein dislikes (wie Leni), dazu das Anvertrauen likes.
- **Stimme:** Hochdeutsch, „und dann" höchstens zwei- bis dreimal, die Zeilen weit kürzer als Leopolds Haufen. „Und was glaubst du, was dann passiert ist?" bleibt draußen (*Verborgen*).
- **`loo.storm_in.lisa`:** „Oh. Tschüss!" Die Tür geht so schnell zu, wie sie aufgegangen ist. (Platzhalter)
- **restrictions:** keine.
- **Parent-Zeilen:** `angela_schrute`, Sway 0,5, kein Patron, und `dwight_schrute`, ohne Sway. Beide reden Englisch. Siehe [[Angela Schrute]] und [[Dwight Schrute]].
- **likedPlaces:** maltisch, buecherregal, puppenecke, schaukel (#155). Puppenspiel ist Geschichtenerzählen, mit Leni als Partnerin; auf der Schaukel ist sie mit Leni. Der Kaufladen fällt weg: Mit Jassi ist sie nicht befreundet, also käme sie nie ins Restaurant, solange Jassi dort ist.
- **likedKids:** leni, leopold, beide beidseitig (#155).
- **Sitz:** `tisch_09`, gegenüber Leni, neben Leopold (#155).
- **groupActivityDislikes:** keine (#155).
- **Roster:** ab Tag 1.
- **Für den Durchgang des Entwicklers:** Die Zeilen oben sind Entwürfe aus Stapel 11 der Stilproben-Umsetzung (fr-208).

## Figur

Lisa ist im Spiel. Ihr Aussehen steht im Repository, in `docs/research/kinder/Steckbrief_Lisa.md` und in den Specs fr-214 und fr-280.

## Offene Fragen

- Lisas Faden ist zuerst leise. Später kann er lauter werden. Wann und wie, entscheidet die Geschichte.
- **(geteilt, entschieden, #155)** Lisa und Leni als die zwei „Zugereisten": beidseitige Freundinnen, in beiden Dossiers.
- Soll Lo am Abend eine eigene Gelegenheit haben, Lisa zuzuhören, etwa als Abholung, die spät kommt?
