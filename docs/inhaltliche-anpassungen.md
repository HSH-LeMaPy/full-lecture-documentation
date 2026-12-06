# Inhaltliche Anpassungen

Sie haben nun verschiedene Dokumente, welche Sie über die Website erreichen können. Bevor wir dazu kommen wie Sie weitere Dokumente hinzufügen, behandeln wir wie Sie vorliegende inhaltlich anpassen können. Alles hier behandelte findet nun vollständig im *Material*-Ordner statt.

## Beispiele

In den Dateien *Material/Inhalte/1I_Einfuehrung.qmd*, *Material/Begleitdokumente/1B_Einfuehrung.qmd*, *Material/Uebungen/Aufgabenblaetter/1A_content.qmd* und *Material/Cheatsheet/Cheatsheet.qmd* finden Sie bereits alle grundlegenden Beispielstrukturen dazu wie Sie Ihre .qmd-Dateien inhaltlich füllen können.

## Änderungen prüfen

Wenn Sie Änderungen vorgenommen haben, brauchen Sie nicht jedes mal die gesamte website neu zu rendern. Geben Sie nach quarto render einfach noch den Pfad zur Datei an. Dadurch wird dann nur diese gerendert.

Wenn Sie ein Aufgabenblatt rendern möchten, achten Sie darauf nicht eine content-Datei oder eine Einzelaufgabe zu rendern, sondern eine Strukturdatei, wie *Material/Uebungen/Aufgabenblaetter_Strukturen/1A.qmd* oder für die Lösung *Material/Uebungen/Aufgabenblaetter_Strukturen/1A_sol.qmd*.

Beachten Sie außerdem das rendering immer aus dem Ursprungsverzeichnis heraus auszuführen (also dort wo die .git liegt) und nicht in den Unterverzeichnissen zu rendern.

## Auslagern

Bestimmte Inhalte sollten nicht in die .qmd-Dateien selbst geschrieben, sondern ausgelagert werden.

Bilder sollen in den Bilderordner *Material/Bilder* und auf sie soll mit folgender Syntax gezeigt werden:

```markdown
![](Pfad/Bilder/bild.png){width=300}
```

Code soll in den Code-Ordner *Material/Code* und auf diesen soll mit folgender Syntax gezeigt werden, am Beispiel von Pythoncode:

Wenn der Code ausgeführt angezeigt werden soll:

``````markdown
```{python}
#| echo: false
{{< include "Pfad/Code/code.py" >}}
```
``````

Wenn der Code selbst angezeigt werden soll:

``````markdown
```{.python}
{{< include "Pfad/Code/code.py" >}}
```
``````

Am besten werden für eine bessere Übersichtlichkeit sowohl im Bilder- als auch ganz besonders im Code-Order thematisch geordnete Unterordner verwendet. Standardmäßig ist das beispielsweise der *Beispiel*-Ordner *Material/Code/Beispielcode*.

## Folien

Die Folien werden aus den Inhaltskapiteln gerendert. Standardmäßig ist dabei jede Überschrift, welche mit zwei Rauten beginnt, ein Folienumbruch. Wie viele Rauten einer Überschrift zu einem Folienumbruch führen, kann man in *_quarto-folien.yml* ändern:

![folien_slide_level](../images/folien_slide_level.png)

Folienumbrüche können auch manuell mit folgender Syntax induziert werden:

```markdown
::: {.content-visible when-profile="folien"}
***
:::
```

Denken Sie daran bei Anpassungen der Inhaltskapitel auch immer die Auswirkung auf die Folien mitzuprüfen.

## Navigation

[Vorseite](./quarto-dateien.md) / [Nachseite]()
