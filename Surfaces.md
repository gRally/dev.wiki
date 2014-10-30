> Promemoria per la nuova gestione delle superfici.

### Stato attuale:
Attualmente il sistema delle superfici lavora così:
nel file **track.xml** e **layoutX/layout.xml** c'è la sezione `<Materials>` che contiene le specifiche fisiche di ogni materiale:

```xml
  <Materials>
    <material name="ASPHALT" type="ASPHALT" friction="0.9" friction_non_tread="1" rolling="1" drag="0" bump-amplitude="0" bump-wavelength="2" />
    <material name="road_base" type="ASPHALT" friction="0.9" friction_non_tread="1" rolling="1" drag="0" bump-amplitude="0" bump-wavelength="2" />
    <material name="road_center" type="ASPHALT" friction="0.9" friction_non_tread="1" rolling="1" drag="0" bump-amplitude="0" bump-wavelength="2" />
  </Materials>
```

l'associazione è fatta direttamente con il materiale grafico della collisione: nel senso che una determinata faccia ha un materiale *(esempio: road_base)* e quindi quando la ruota passa sopra quella faccia prende i valori scritti nell'xml relativi al materiale **road_base**.

### Stato futuro: