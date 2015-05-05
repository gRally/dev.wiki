:gb: Mod creation guide.

> :warning: For the time being, with "mod" we refer to the creation of a car or of a special stage.

### Mod creator software setup
1. Download the software **[gModsCreator v1.0.5557.17395](bin/gModsCreator_1.0.5557.17395.rar)**.
2. Unpack it in a folder you have chosen.
![](img/gModsCreator.png)

### Create a mod:
1. Start the software **gModsCreator**.
2. Click on `File->New Package` and select the files where you're going to save all the settings *(Please note that this has not to be inside the mod folder)*.
3. Select the folder where the mod has been created.
4. Fill the data automatically inserted such as description, author and the web address where the files will be uploaded also in case of updates. In case of **FTP** server, insert the root path where you're going to upload the packages; in case you're storing the package in **Dropbox** use the path of a **Public** subfolder: example : https://dl.dropboxusercontent.com/u/205697/Baitoni_Bondone
5. Click on `File->Create  Package` in order to create the `.nupkg` file inside the `Packages` folder.
6. Click on `File->Publish` to publish under `Releases\mod name` folder the file **Setup.exe** that will be used to install the mod and the `.nupkg` files, as well as the `RELEASES` file that you will have to insert in the remote folder.
7. Once you've published the mod, the software automatically increase the release number and save the project.

### Update a mod:
1. Open the **gModsCreator** software.
2. Click on `File->Open Package` and select the .nuspec file to open.
3. The software opens the mod and, automatically, updates the list of the existing files inside the mod folder.
4. Click on `File->Create  Package` to create the new `.nupkg` file inside the `Packages` folder.
5. Click on `File->Publish` to publish, in the `Releases\mod name` folder, the **Setup.exe** file that will be used to install the mod, as well as the `.nupkg` files and the `RELEASES` file that you will have to copy in the remote folder.
6. To make the updates available for the public, you have only to upload on the remote server the `RELEASES` and  `-delta.nupkg` files.
7. Once published, the software automatically increase the release number and save the project.
8. **DO NOT DELETE** any file inside the 'Releases\mod name` folder because each file is needed for the following versions, in order to create the files that are including the differences compared to the previous versions.

---

:it: Guida per la creazione di un Mod.

> :warning: Al momento per mod si intende la creazione di una vettura o di un tracciato.

### Installazione del programma per creare i mods
1. Scaricare il programma **[gModsCreator v1.0.5557.17395](bin/gModsCreator_1.0.5557.17395.rar)**.
2. Scompattarlo in qualsiasi cartella.
![](img/gModsCreator.png)

### :warning: Nota per DropBox
Per usare dropbox bisogna lavorare sulla cartella `Public`.
Per recuperare l'indirizzo è sufficiente fare così:
1. Aprire la cartella `Public` di DropBox.
2. Creare una sottocartella col nome del mod *(o anche un percorso, tipo `gRallyMods\SpecialStage01`)* esempio `SpecialStage01`.
3. All'interno di questa cartella creare un nuovo file di testo `Nuovo documento di testo.txt`.
4. Terminato il caricamento del file, tasto dx sul file e cliccare su `Copia link pubblico`.
5. Il link copiato sarà così: https://dl.dropboxusercontent.com/u/205697/SpecialStage01/Nuovo%20documento%20di%20testo.txt, per avere il percorso web da inserire nel programma rimuovere il nome del file, quindi si avrà https://dl.dropboxusercontent.com/u/205697/SpecialStage01

### Creazione di un mod:
1. Aprire il programma **gModsCreator**.
2. Cliccare su  `File->New Package` e selezionare il file dove salvare le impostazioni *(Non deve essere nella cartella del mod)*.
3. Selezionare la cartella dove è presente la versione del mod.
4. Compilare i dati inseriti in automatico, come la descrizione, l'autore e soprattutto il percorso web dove saranno presenti i files per il download e soprattutto gli aggiornamenti: nel caso di server **FTP** mettere il percorso della root dove poi ci saranno i packages, nel caso di **Dropbox** mettere il percorso di una sottocartella **Public**: esempio : https://dl.dropboxusercontent.com/u/205697/Baitoni_Bondone
5. :warning: **Il percorso URL deve essere corretto e presente con la creazione del mod, perchè viene salvato quando si installa il mod**
6. Cliccare su `File->Create  Package` che crea il file `.nupkg` dentro la cartella `Packages`.
7. Cliccare su `File->Publish` per pubblicare sotto la cartella `Releases\Nome del mod` il file **Setup.exe** per installare il mod e i files `.nupkg` e il file `RELEASES` da mettere poi nella cartella remota.
8. Una volta pubblicato il programma incrementa la release e salva il progetto.
9. NON CANCELLARE nessun file all'interno della cartella `Releases\Nome del mod` perchè serve per le versioni successive a creare i file contenenti le differenze rispetto alle versioni precedenti.

### Aggiornamento di un mod:
1. Aprire il programma **gModsCreator**.
2. Cliccare su `File->Open Package` e selezionare il file .nuspec da aprire.
3. Insieme all'apertura il programma provvede in automatico ad aggiornare l'elenco dei files presenti nella cartella selezionata durante la creazione del  mod.
4. Cliccare su `File->Create  Package` che crea il nuovo file `.nupkg` dentro la cartella `Packages`.
5. Cliccare su `File->Publish` per pubblicare sotto la cartella `Releases\Nome del mod` il file **Setup.exe** per installare il mod e i files `.nupkg` e il file `RELEASES` da mettere poi nella cartella remota.
6. Per gli aggiornamenti è sufficiente caricare sul server remoto il file `RELEASES` e tutti i files `-delta.nupkg`
7. Una volta pubblicato il programma incrementa la release e salva il progetto.

### Contenuto della cartella Releases\Nome del mod
Dentro questa cartella ci sono diversi files, vediamo nel dettaglio un esempio:
#### Nome_del_mod-X.X.X-full.nupkg
Questi files sono i packages contenenti gli aggiornamenti completi, il sistema dovrebbe capire se conviene effettuare un aggiornamento completo oppure uno o più parziali.
#### Nome_del_mod-X.X.X-delta.nupkg
Questi files sono i packages contenenti gli aggiornamenti parziali, il sistema dovrebbe capire se conviene effettuare un aggiornamento completo oppure uno o più parziali.
#### RELEASES
Questo file contiene le informazioni per il programma client sugli aggiornamenti rilasciati *(per intenderci, quando il programma fa il check se c'è un aggiornamento nuovo, controlla questo file e legge al suo interno quali aggiornamenti ci sono)*
#### Setup.exe
Questo è il file da distribuire per installare il mod.
Ad ogni aggiornamento questo file viene ricreato, sarebbe opportuno tenerlo aggiornato, in modo che l'utente che scarica l'ultimo `Setup.exe` ha già tutti gli aggiornamenti installati, se non si mantiene aggiornato, dopo l'installazione deve scaricarsi e installarsi tutti gli aggiornamenti.
