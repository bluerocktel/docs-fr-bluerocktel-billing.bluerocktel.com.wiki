Les emails types de [BlueRockTEL](https://fr.bluerocktel.com) sont des modèles d'emails que vous pouvez appeler depuis vos installations types. Un cas courant : le fait de renseigner la date de portabilité du dossier envoie automatiquement un email d'information au client.

Pour personnaliser vos emails types, vous pouvez utiliser des variables provenant des modèles :   
* Client (customer)
* Dossier de Facturation (customerFile)
* Suivi d'installation (customerFileSetup)

Pour appeler une variable d'un modèle, la syntaxe à utiliser est de type:

> {{ $model->variable }}