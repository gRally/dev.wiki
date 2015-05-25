Pagina guida per l'editing del tracciato dopo averlo esportato.

L'export genera 2 files per ogni layout e 2 per il main : 
- layout**0**.unity3d
- layout**0**.unity3d,manifest
- layout**_N_**.unity3d
- layout**_N_**.unity3d,manifest
- main.unity3d
- main.unity3d,manifest

più 2 files : 
- **_nome_cartella_export_**.unity3d
- **_nome_cartella_export_**.unity3d.manifest

**Metodo 1** <br>
Dopo aver esportato il track in una cartella di lavoro (_es. Baitoni_Bondone_temp_), copiare i files nella cartella con il nome della versione (_Baitoni_Bondone_Tmp-0.1.11_) presente in \data\Tracks

**Metodo 2** <br>
Dopo aver esportato il track nella cartella con il nome della versione (_skid_pad_test-0.0.0_) presente in \data\Tracks, rinominare i 2 files **_nome_cartella_export_** rimuovendo la versione.

esempio : export di un tracciato con 4 layouts nella cartella \data\Tracks\skid_pad_test-0.0.0
- layout0.unity3d
- layout0.unity3d.manifest
- layout1.unity3d
- layout1.unity3d.manifest
- layout2.unity3d
- layout2.unity3d.manifest
- layout3.unity3d
- layout3.unity3d.manifest
- skid_pad_test**-0.0.0**
- skid_pad_test**-0.0.0**.manifest

rinominare : 
- **skid_pad_test-0.0.0** in **skid_pad_test**
- **skid_pad_test-0.0.0.manifest** in **skid_pad_test.manifest**

***

Note : 
oltre i files generati dall'export, nella cartella del tracciato deve essere presente il file **track.xml**