Pour démarrer plus facilement la base de donnée mongoDB sous Windows :
Installer MongoDB (Téléchargeable ici https://www.mongodb.org/downloads#production)

Créer dans {MongoDB}/server/3.2/bin un dossier data avec à l'intérieur un dossier db et un dossier log
Créer {MongoDB}/server/3.2/bin un fichier mongod.cfg contenant :
    
    systemLog:
        destination: file
        path: {MongoDB}\Server\3.2\bin\data\log\mongod.log
    storage:
        dbPath: {MongoDB}\Server\3.2\bin\data\db

(Remplacez {MongoDB} par votre répertoire d'installation)

Lancer une console en mode administrateur et entrez la commande : `"{MongoDB}\mongod.exe" --config "{MongoDB}\mongod.cfg" --install` 

(Une fois encore remplacez {MongoDB} par votre dossier d'installation)
Le chemin vers le fichier mongod.cfg doit être absolu

Voilà

Sources : https://docs.mongodb.org/manual/tutorial/install-mongodb-on-windows/