## Anmeldung zu einem Event

Die Anmeldung passiert nicht direkt für ein Event, sondern für einen Slot, welcher
durch die Slotnummer ausgezeichnet ist. Die Slotnummer eines Slot ist nach dem '#' in der
Slotliste angegeben.

Zum Anmelden wird dann der Befehl ```!slot [Slotnummer]``` benötigt. Es kann sich mit ```!unslot``` aus dem Event wieder
abgemeldet werden.

**Hinweis:** Nutzer, welche in der Reserve angemeldet sind, werden automatisch nachgezogen, sollte ein anderer Slot frei werden.

## Slots tauschen

Ist man bereits an einem Event angemeldet, ist es möglich mit einem anderen Nutzer den Slot zu tauschen.
Dazu **müssen** sich beide Nutzer außerhalb der Reserve befinden.
Eine Tausch-Anfrage wird mit ```!swap [Nutzername]``` erstellt und dan an den Nutzer verschickt. Dieser
kann dann über die Anfrage entscheiden.


## Benachrichtigungs - System
_Neu in Version 4.0.0_

Standartmäßig erhalten alle Teilnehmer eines Events 24h vor Eventstart eine Erinnerung.
Dies lässt sich mit ``` !toggleReminder ``` für das spezifische Event umstellen. 

Um dies für alle Events zu ändern muss ``` !toggleReminderGlobal ``` verwendet werden.

Der Zeitpunkt der Erinnerung lässt sich pro Event mit ``` !changeTime [h] ``` einstellen, wobei
*h* die Stunden vor Eventstart bezeichnen (ganzzahlig).
