Variables :
1. "Money" : Variable qui va indiquer au joueur l'argent qu'il possède
2. "AddedMoney" : Variable qui va incrémenter la variable "Money" passé un certain délais
3. "MaxMoney" : Variable qui va définir l'argent que le joueur peut avoir au maximum
4. "GenerationTime" : Délai d'incrémentation de la variable "Money"

Valeurs par défaut :
À définir

Méthodes :
1. GenerateMoney : 
- Description : Méthode s'occupant de l'incrémentation de la variable "Money", elle contient une boucle qui va vérifier qu'il y a une partie en cours à chaque itération
- Paramètre : "int delay" | Délai de l'incrémentation de "Money"

Résultat :
- Si "true" : La variable "Money" est incrémenter et la boucle recommence
- Si "false" : La variable "Money" n'est pas incrémenter et la boucle de recommence pas