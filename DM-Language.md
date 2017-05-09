DM ist die Deep Mud Beschreibungssprache zum Erzeugen von Objekten. Die Syntax ist an Markdown angelegt und für die Bedürfnisse eine Raum- und Gegenstandsbeschreibungssprache angepasst. Es handelt sich um einen sehr frühen Entwurf, alles ist noch in der Entwicklung und kann geändert werden. Das DM-Format ist auf Englisch definiert, daher werden hier in der deutschsprachigen Beschreibung die englischen Begriffe mitverwendet. Eine formale Spezifikation wäre am Ende des Designprozesses wünschenswert.

DM-Dokumente werden in einen Baum geparsed, der dann vom Deep Mud Driver genutzt wird, um Räume, Items und Monster zu definieren, indem die Werte aus den Dokumentknoten zum Setzen von Objekteigenschaften verwendet werden.

Das DM steht für "Deep Mud"; wenn dir das lieber ist, kannst du es auch als "Descriptive Mud" auslegen - oder, falls du auf PnP stehst, auch gerne als "Dungeon Master". Dass dm die gleichen Buchstaben hat wie die Abkürzung für Markdown, nur vertauscht, muss Zufall sein.

# Struktur
## Textabsätze
DM-Dokumente bestehen hauptsächlich aus Text, der in Absätzen (paragraphs) angeordnet ist. Aufeinanderfolgende Textzeilen gehören zu einem Absatz. Leerzeilen (Zeilen nur aus Whitespaces) beenden einen Absatz; mehrere Leerzeilen hintereinander zählen wie eine einzelne.
    
    Text in einem Absatz. Der Absatz wird fortgesetzt, bis eine Leerzeile kommt.
    Der gleiche Absatz; der Zeilenumbruch hat die selbe Auswirkung wie ein Leerzeichen.
    
    Zweiter Absatz, nach einer Leerzeile.


    Dritter Absatz, mehrere Leerzeilen zählen wie eine einzelne.

## Whitespaces
Innerhalb von Text werden Whitespaces jeglicher Art und Wiederholung zu einem Leerzeichen zusammengefasst (Leerzeilen sind hiervon nicht betroffen). Whitespaces vor oder hinter Texten werden ignoriert.

    Dies sind zwei   vollkommen identische Absätze.

    Die sind
    zwei vollkommen                          identische
      Absätze.

## Sektionen
Ein DM-Dokument ist in Sektionen (sections) unterteilt. Eine Sektion wird mit einer Zeile eingeleitet, die mit einer oder mehreren Rauten `#` beginnt (mit optionalen whitespaces davor). Die Anzahl der `#` gibt die Ebene (level) einer Section an. Der Text der in der selben Zeile auf die `#` folgt ist der Titel (Title) der Section (optional von Whitespaces abgetrennt). Der (optionale) Inhalt einer Section sind die darin enthaltenen Paragraphs.
Sections verschiedener Levels werden in einem Baum zusammengefasst, der tiefere Ebenen unterhalb von höheren anordnet. Sections können beliebig tief verschachtelt werden. Es ist möglich, Zwischenebenen auszulassen (also z.B. eine Section level 4 direkt unterhalb einer Section level 2 zu haben).

    # Section 1, title
    Erster Paragraph der ersten Section.
    Immer noch erster Paragraph, solange bis eine Leerzeile kommt
    
    Gleiche Section, zweiter Paragraph.
    
    ## Subsection 1 unter Section 1, title
    Paragraph in Subsection.

    ### Subsubsection 1 unter Subsection 1 unter Section 1, title

    ## Subsection 2 unter Section 1, title
    Paragraph in Subsection.

## Eigenschaften
Unterhalb von Sections können zusätzlich Eigenschaften (Properties) definiert werden. Eine Property wird durch eine Zeile mit einem oder mehreren Punkten `.` eingeleitet, direkt gefolgt von einem Keyword. Properties funktionieren bezüglich Strukturierung und Verschachtelung wie Sections, beziehen sich aber immer auf die Section in der sie enthalten sind. Jede Section kann Properties verschiedener Ebenen (Levels) haben. Properties können Paragraphs enthalten, genau wie Sections.

    # Section
    Paragraph der Section.

    .keyword Titel der Property, level 1
    Textinhalt der Property.

    Zweiter Paragraph, auch Inhalt der Property.

    ..keyword Titel der Property, level 2
    
    ## Section level 2
    .keyword Titel der Property, level 1
    Dies ist eine Property der Section level 2
    Es ist okay und gewünscht, in einer tieferen Section wieder mit Properties level 1 zu beginnen.

## Spezielle Sections
Einige Sections eines DM-Dokuments sind besonders ausgezeichnet. 
### Main Section
Die erste explizit geschriebene Section Level 1 ist die `Main Section` eines Dokumentes und trägt die Nummer 1. Es ist möglich, ein Dokument ohne Main Section zu erstellen, indem man keine Section level 1 erzeugt. 
### Head Section
Jedes Dokument enthält eine implizite Section, genannt `Head Section`, die alles enthält, was vor der Main Section steht. Diese Section hat die Nummer 0; beginnt das Dokument mit einer section Level 1, so ist die Head Section leer, aber sie existiert immer. Die Head Section kann Paragraphs und Properties enthalten; es ist auch möglich Subsections in der Head Section zu haben, wenn man Sections tieferer Level vor der ersten Section level 1 hat.

    Paragraph in der Head Section.

    Weiterer Paragraph in der Head Section.

    .keyword Property title
    Paragraph in einer Property in der Head Section

    # Main Section
    Erster Paragraph in der Main Section.