Guida per la creazione di un Mod.

> :warning: Al momento per mod si intende la creazione di una vettura o di un tracciato.

### Installazione del programma per creare i mods
1. Scaricare il programma **[gModsCreator v1.0.5513.21781](bin\gModsCreator.rar)**.
2. Scompattarlo in qualsiasi cartella.
![](img\gModsCreator.png)


### Creazione di un mod:
1. Aprire il programma **gModsCreator**.
2. Cliccare su  `File->New Package` e selezionare il file dove salvare le impostazioni *(Non deve essere nella cartella del mod)*.
3. Selezionare la cartella dove è presente la versione del mod.
4. Compilare i dati inseriti in automatico, come la descrizione, l'autore e soprattutto il percorso web dove saranno presenti i files per il download e soprattutto gli aggiornamenti: nel caso di server **FTP** mettere il percorso della root dove poi ci saranno i packages, nel caso di **Dropbox** mettere il percorso di una sottocartella **Public**: esempio : https://dl.dropboxusercontent.com/u/205697/Baitoni_Bondone
5. Cliccare su `File->Create  Package` che crea il file `.nupkg` dentro la cartella `Packages`.
6. Cliccare su `File->Publish` per pubblicare sotto la cartella `Releases\Nome del mod` il file **Setup.exe** per installare il mod e i files `.nupkg` e il file `RELEASES` da mettere poi nella cartella remota.
7. Una volta pubblicato il programma incrementa la release e salva il progetto.

### Aggiornamento di un mod:
1. Aprire il programma **gModsCreator**.
2. Cliccare su `File->Open Package` e selezionare il file .nuspec da aprire.
3. Insieme all'apertura il programma provvede in automatico ad aggiornare l'elenco dei files presenti nella cartella selezionata durante la creazione del  mod.
4. Cliccare su `File->Create  Package` che crea il nuovo file `.nupkg` dentro la cartella `Packages`.
5. Cliccare su `File->Publish` per pubblicare sotto la cartella `Releases\Nome del mod` il file **Setup.exe** per installare il mod e i files `.nupkg` e il file `RELEASES` da mettere poi nella cartella remota.
6. Per gli aggiornamenti è sufficiente caricare sul server remoto il file `RELEASES` e tutti i files `-delta.nupkg`
7. Una volta pubblicato il programma incrementa la release e salva il progetto.