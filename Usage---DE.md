## Eventerstellung
### Channel

- Channelname: [Datum]-[Bezeichner] (z.B 2019-10-15-arma3)
- Die erste Nachricht im Channel muss vom Eventersteller sein!

### Slotliste
- Beginnt mit "Slotliste"
- Jeder Slot nimmt eine Zeile ein
- Ein Slot ist aufgebaut aus #[Nummer] [Beschreibung] -
- Das "-" am Ende ist wichtig
- Zwischen den Slots kann ebenfalls noch Text - wie Gruppennamen - stehen

#### Beispiel
```
Slotliste

#01 CO - 
#02 XO - 

Hammer Squad
#03 Squadleader -
#04 Fireteamlead -
```

### Abschließend

Zum Initialisieren des Bots !create ausführen.


## Managment
### Aufbau einer Slotliste aus der Sicht des Bots
<img src="https://github.com/GermanHydrogen/Registration-Bot/blob/master/Bsp.png" width="650" >

Der Bot sieht die Slotliste als Liste von Gruppen mit den Eigenschaften:

- Überschrift
- Leerzeilen vor der Gruppe
- Slots

Hierbei sind Überschriften optional, wie in Gruppe 1 im Bsp. <br>
Freitext wird als Gruppe ohne Slots interpretiert, dieser kann jedoch nicht nachträglich hinzugefügt werden.

### Slotliste bearbeiten
#### Gruppen

Befehl | Argument | Beschreibung
--- | --- | ---
!addgroup | [first slot] [last slot] [Name] | Fügt eine Gruppe mit Slots hinzu
!delgroup | [name] | Löscht den angegebenen Slot

**Anmerkung zu Add**: Man kann die Reserveslots ignorieren; der Bot verschiebt diese gegebenenfalls.<br>
**Anmerkung zu Delete**: Statt dem Namen, kann auch der Index der Gruppe verwendet werden (Der Bot beginnt bei 0 zu zählen!)


-------

##### Slots

Befehl | Argument | Beschreibung
--- | --- | ---
!addslot | [Nummer] [Gruppe] [Beschreibung] | Fügt eine Slot zu einer Gruppe hinzu
!delslot | [Nummer] | Löscht den angegebenen Slot
!editslot | [Nummer] [Beschreibung] | Ändert die Beschreibung des Slots

**Anmerkung zu Add**: Statt dem Namen, kann auch der Index der Gruppe verwendet werden (Der Bot beginnt bei 0 zu zählen!)



-------

##### Nutzer

Befehl | Argument | Beschreibung
--- | --- | ---
!forceslot |[Slot] [Name] | Trägt einen Nutzer in den Slot ein
!forceunslot | [Name] | Trägt den Nutzer aus


### Automatismen
Sind alle Plätze des Events belegt, legt der Bot automatisch 10% Reserveslots an. Werden dann wieder Plätze frei, rückt der Bot, in die Reserve eingetragene Nutzer nach.
