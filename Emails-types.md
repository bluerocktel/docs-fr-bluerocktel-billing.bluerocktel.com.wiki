Les emails types de [BlueRockTEL](https://fr.bluerocktel.com) sont des modèles d'emails que vous pouvez appeler depuis vos installations types. Un cas courant : le fait de renseigner la date de portabilité du dossier envoie automatiquement un email d'information au client.

## Création des emails types et insertion de variables

Pour personnaliser vos emails types, vous pouvez insérer des variables provenant des modèles :   
* Client (customer)
* Dossier de Facturation (customerFile)
* Suivi d'installation (customerFileSetup)

Pour appeler une variable d'un modèle, la syntaxe à utiliser est de type:

> {{ $model->variable }}

Par exemple, pour appeler la variable 'site' du modèle 'customerFile', vous écrirez dans votre email type :  

> {{ $customerFile->site }}

Vous pourrez formater les dates de la façon qui vous convient le mieux, par exemple :

> Nous vous confirmons votre date de portabilité le {{ $customerFileSetup->portabilityDate->format('d/m/Y') }}

ou, si vous voulez indiquer le jour et l'heure :

> Nous vous confirmons votre date de portabilité le {{ $customerFileSetup->portabilityDate->format('d/m/Y') }} à {{ $customerFileSetup->portabilityDate->format('H:i') }}
