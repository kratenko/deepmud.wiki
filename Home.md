Ich eröffne das Wiki nun mal als Diskussionsplattform...

# Erste Notizen

## Markdown Beschreibung
MD ist von Ansatz gut; die Beschreibung der Details (vitems) als Sections/Subsections/etc. funktioniert auch ganz gut. Aber es fehlt Ausdrucksstärke für die verschiedenen Eigenschaften, e.g. Sinne (siehe `am_hang/gipfel.md`, dort einfach mal mit % gelistet). Unser erster Ansatz, subsections für allsowas zu nehmen ist unübersichtlich... ich find's auch verwirrend. Auch adjektive und IDs/alias muss einfach zugänglich sein. Schreit für mich nach Syntaxerweiterung.

## Markdown parsen
Meine ersten Versuche zum Auswerten mit MD-Frameworks waren auch nicht sehr erfolgreich (hab mich nur in python-libs umgeschaut). Der AST, der von manchen verfügbar gemacht wird (z.B. in CommonMark), war auch nicht so richtig hilfreich. Der Text ist noch nicht zuende geparsed (blanks sind noch nicht ausgewertet), aber der Baum ist immer noch ziemlich kompliziert. Und viel von dem Kram brauchen wir auch einfach nicht, denke ich.

## MD Fazit?
Ich tendiere immer noch zu einer eigenen Sprache an MD orientiert. Die Vorteile von 'nem fertigen Parser überzeugen mich nach wie vor nicht, gegenüber den Problemen, die man dadurch hat.

## Technik webservice
> Der Webserviceansatz klappt bei mir im Kopf noch nicht so recht. Ein großer Anteil im MUD ist push vom Server. Das passt zu Webservices nicht so recht, wie ich sie kenne...

Ungefaehr so:

               .--> [text formatter] -->    TCP[telnet] -->  [telnet/MUD client]
    [driver] --+
               '--> [HTML formatter] --> TCP[websocket] --> [browser] --> [JS MUD client]

wobei der `HTML formatter` die Aufgabe hat, die Ausgabe in einer schoenen Art und Weise zu interpretieren, oder zumindest so, dass alle Informationen die der JS MUD client braucht enthalten sind. Beispielsweise annotation der Textsegmente (item, kampfnachricht, "bewegung nach osten", kartenausgabe, ...).

## Sprache
Deutsch vs. Englisch für Code. Wenn wir deutsche Sprache haben, haben wir auf jeden Fall einen Bruch. Mein eigentlicher Grundsatz beim coden ist ja, alles auf Englisch, um die wenigste Inkonsistenz zu haben, aber hier würde ich davon abweichen, weil ein MUD einfach so sehr auf die Sprache bezogen ist, dass man dort mehr Inkonsistenz hätte...