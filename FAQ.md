### Wie binde ich mehrere Taster oder BWM ein?
['Datenpunkt zum Taster 1', 'Datenpunkt zum Taster 2']
['Datenpunkt zum BWM 1', 'Datenpunkt zum BWM 2']

### Wie verwende ich mehrere Lichtsensoren in einer Gruppe?
Gar nicht! Ist nicht vorgesehen und würde m.M. auch keinen Sinn ergeben.

### Ich habe einen BWM, welche mir nur die Zeit der letzten Bewegung liefert. Wie binde ich diesen ein?
Beim BWM ist es wichtig, dass er ein True oder False liefert. Als Workaround müsste man separates Script erstellen, welches einen Datenpunkt auf true und false setzt, welchen man wiederum in dieses Script verwenden kann

### Kann ich das Licht auch mit nur einem einzelnen Taster ein- und ausschalten?
Aktuell geht das Leider noch nicht direkt. Abhilfe könnte der Workaround mit Hilfe eines separaten Scripts sein.<br>
Beispiel:<br>

`
// Mit Taster das Licht nach Zeitplan schalten
on({id: 'hm-rpc.1.00171A499D4685.15.PRESS_SHORT', ack: true}, async function (obj) {
  setState("javascript.0.Lichtersteuerung.Schlafzimmer.MotionOnOff", (getState("javascript.0.Lichtersteuerung.Schlafzimmer.MotionOnOff").val ? false : true), true);
});
`

`
// Mit Taster das Licht mit Default Werten schalten
on({id: 'hm-rpc.1.00171A499D4685.15.PRESS_SHORT', ack: true}, async function (obj) {
  if (getState("javascript.0.Lichtersteuerung.Schlafzimmer.GroupInfo.LightState").val) {
    setState("javascript.0.Lichtersteuerung.Schlafzimmer.LightOff", true, true);
  } else {
    setState("javascript.0.Lichtersteuerung.Schlafzimmer.LightOn", true, true);
  }
});
`
