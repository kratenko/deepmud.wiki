Überlegungen zu Guards, beim Versuch sie umzusetzen:

Setting: zwei Wege als vitems, beide heißen "Weg", mit Adjektiven "breit" und "schmal". Die Beschreibung ist abhängig von der Umgebung (Regen, ja/nein) und vom Betrachter (Magier sehen einen Zauber auf dem Weg)

### Section Guards

    ## Weg 
    Die Hauptstaße verläuft hier von Osten nach Westen. Aus irgendeinem Grund kannst du nicht auf ihr weitergehen. 
    Woran das wohl liegen könnte?

    ## Weg {hier.wetter(regen)}
    Die Hauptstaße verläuft hier von Osten nach Westen. Aus irgendeinem Grund kannst du nicht auf ihr weitergehen. 
    Woran das wohl liegen könnte?
    Der Weg ist allerdings auch so stark durch den Regen aufgeweicht, dass du gar keine große Lust hast, dich 
    durch all den Matsch durchzukämpfen.

    ## Weg {ich.ist(magier)}
    Die Hauptstraße verläuft hier von Osten nach Westen. Als gebildeter Magier erkennst du sofort, dass auf der 
    Straße ein starker Zauber liegt, der verhindert, dass du auf ihr weiter gehst.

    ### Zauber {ich.ist(magier)}
    Ein wirklich mächtiger Zauber liegt auf der Hauptstraße. Du findest zwar keine Hinweise, wo dieser Zauber 
    herkommt, aber du bist dir sicher, dass du ihn nicht wirst brechen können. Über die Straßen kommst du 
    hier wohl nicht weg.

    ## Weg
    Der schmalere Weg verläuft von Nordosten nach Südwesten. Du kannst ihn nicht betreten, wieso bloß?

    ## Weg {ich.ist(magier)}
    Der schmalere Weg verläuft von Nordosten nach Südwesten. Eigentlich liegt nur auf der Hauptstraße ein 
    Schutzzauber, aber der Zauber ist so stark, dass er auch das Betreten des anderen Weges verhindert.

Gut: Der guard am Zauber verhindert, dass irgendein Spieler, der kein Zauberer ist, ihn überhaupt wahrnehmen kann.

Probleme: Wiederholung des normalen Textes für die Regenvariante. Kein Regenzusatz beim Magier - zwei Bedingungen, vier Fälle? Das muss kombinierbar sein. Das spricht doch für eine Art von `if` Einschränkung. Es ist außerdem nicht klar, wo die Alternativen für den ersten Weg aufhören, und wo der zweite Weg beginnt.

### Property Guards

    ## Weg 
    Die Hauptstaße verläuft hier von Osten nach Westen. 
    .add {ich.ist(magier)}
    Als gebildeter Magier erkennst du sofort, dass auf der 
    Straße ein starker Zauber liegt, der verhindert, dass du auf ihr weiter gehst.
    .add {ich.ist(hexe)}
    Deine magischen Fähigkeiten als Hexe lassen dich erahnen, dass Zauberei dafür verantworlich ist, dass du 
    den Weg nicht nutzen kannst.
    .add {else}
    Aus irgendeinem Grund kannst du nicht auf ihr weitergehen. 
    Woran das wohl liegen könnte?
    .add {hier.wetter(regen)}
    Der Weg ist allerdings auch so stark durch den Regen aufgeweicht, dass du gar keine große Lust hast, dich 
    durch all den Matsch durchzukämpfen.

    ### Zauber {ich.ist(magier)}
    Ein wirklich mächtiger Zauber liegt auf der Hauptstraße. Du findest zwar keine Hinweise, wo dieser Zauber 
    herkommt, aber du bist dir sicher, dass du ihn nicht wirst brechen können. Über die Straßen kommst du 
    hier wohl nicht weg.

    ## Weg
    Der schmalere Weg verläuft von Nordosten nach Südwesten. 
    .add {ich.ist(magier)}
    Eigentlich liegt nur auf der Hauptstraße ein 
    Schutzzauber, aber der Zauber ist so stark, dass er auch das Betreten des anderen Weges verhindert.
    .add {else}
    Du kannst ihn nicht betreten, wieso bloß?

Gut: Wiederverwendung von Text, auch bei noch weiteren Unterteilungen.
Probleme: Unschön. Das sind nicht wirklich properties. Der Bezug des else ist auch nicht wirklich klar. Nur auf die Hexe, oder auch auf den Magier? Ich kann mir einfach noch kompliziertere Fallunterscheidungen ausdenken.

### Bedingte Templateausführung

    ## Weg 
    Die Hauptstaße verläuft hier von Osten nach Westen. 
    {if ich.ist(magier)}
    Als gebildeter Magier erkennst du sofort, dass auf der 
    Straße ein starker Zauber liegt, der verhindert, dass du auf ihr weiter gehst.
    {elif ich.ist(hexe)}
    Deine magischen Fähigkeiten als Hexe lassen dich erahnen, dass Zauberei dafür verantworlich ist, dass du 
    den Weg nicht nutzen kannst.
    {else}
    Aus irgendeinem Grund kannst du nicht auf ihr weitergehen. 
    Woran das wohl liegen könnte?
    {endif}

    {if hier.wetter(regen)}
    Der Weg ist allerdings auch so stark durch den Regen aufgeweicht, dass du gar keine große Lust hast, dich 
    durch all den Matsch durchzukämpfen.
    {endif}

    ### Zauber {ich.ist(magier)}
    Ein wirklich mächtiger Zauber liegt auf der Hauptstraße. Du findest zwar keine Hinweise, wo dieser Zauber 
    herkommt, aber du bist dir sicher, dass du ihn nicht wirst brechen können. Über die Straßen kommst du 
    hier wohl nicht weg.

    ## Weg
    Der schmalere Weg verläuft von Nordosten nach Südwesten. 
    {if ich.ist(magier)}
    Eigentlich liegt nur auf der Hauptstraße ein 
    Schutzzauber, aber der Zauber ist so stark, dass er auch das Betreten des anderen Weges verhindert.
    {else}
    Du kannst ihn nicht betreten, wieso bloß?
    {endif}

Gut: flexibel, kann all das, ermöglicht zu steuern, ob vor dem bedingten Text ein Zeilenumbruch kommt, oder nicht.

Probleme: erster Schritt zu einer Programmiersprache. Wollen wir den Weg gehen? DM muss simple bleiben.