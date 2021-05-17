Pour les biens du projet, on a besoin d'une base de données afin de stocker les news récoltées depuis le site de news (https://www.tomshardware.fr)

On a besoin d'une table `T_News`, qui va stocker toutes les informations liées...à la news
Cette même table est relié à deux autres: 
* La première, `T_Category`, a pour but de se remplir avec les différentes catégories des news
* La deuxième, `T_Author`, va juste se remplir avec le nom des auteurs. C'est stocké sur une autre table que la `T_User` si jamais le code est adapté à un site d'actu qui a plusieurs auteurs

Une table `T_User` est présente pour stocker l'ID Telegram de chaque utilisateur, ainsi que les paramètres qu'il pourra changer à l'aide de commande

![MCD_MLD_MPD](https://i.imgur.com/GTLBBYb.png)