**Il n'est pas nécessaire d'installer le bot pour pouvoir s'en servir, cette page est destinée aux développeurs qui souhaitent avoir une instance du bot pour leurs tests.**

# Dépendances logicielles

## Python3.6

- Installer python3.6 depuis [python.org](https://www.python.org/) ou à l'aide de votre gestionnaire de paquets préféré.

## Pipenv

- Installer pipenv à l'aide de pip ou d'un autre gestionnaire de paquets.

## Git

- Installer git depuis [git-scm.com](https://git-scm.com) ou à l'aide de votre gestionnaire de paquets préféré.

## PostgreSQL

- Installez PostgreSQL depuis [postgresql.org](https://www.postgresql.org/) ou à l'aide de votre gestionnaire de paquets préféré.
- Créez un utilisateur
- Créez une base de données appartenant à l'utilisateur nouvellement créé

# Téléchargement

Exécutez les instructions suivantes:
```sh
git clone https://github.com/LesBidouilles/bot-discord.git
cd bot-discord
pipenv sync --dev
```

# Paramètrage

- Copiez le fichier `env` vers `./.env`
- Complétez les valeurs dans le fichier  `.env` nouvellement créé.

C'est fait ! Le bot est installé sur votre ordinateur.

# Environnement virtuel

Grâce à pipenv, la création de l'environnement virtuel est automatique.  
Pour y lancer une commande, utilisez `pipenv run <commande>`.  
Pour y lancer un shell, utilisez `pipenv shell`.