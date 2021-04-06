# Node
Om te beginnen met git en github heb je node.js nodig op je pc. Dit kun je installeren door deze code in de terminal te plaatsen.
`curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.37.2/install.sh | bash`

Als deze installeren klaar is kun je dit controlleren door deze code in je terminal te typen.
`nvm --version`

Daarna installeer je NVM door deze code
`nvm install stable`

# Git
Om git te kunnen gebruiken op mac heb je homebrew nodig, deze kun je installeren door de onderstaande code in je terminal te plakken
`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

Daarna deze code
`install Git`

Vervolgens deze code
`brew install git`

Na die installatie krijg je nog een stukje feedback en kun je een account linken. Hiervoor heb je een Github account nodig die geactiveerd is. Wanneer je dat gedaan heb kun je het github account linken aan git via de terminal. Dat doe je door de onderstaande code uit te voeren
`git config --global user.name "gebruikernaam van github"`
`git config --global user.email "email van github"`

Dan ben je klaar om te werken met Git!

# Werken met Git
## Repo aanmaken
Via de terminal kun je een repo aan maken. Hieronder staan de stappen voor het aanmaken van een repo.

Stap 1: een plek kiezen voor je repo
`cd /folderlocation/`

Stap 2: repo aanmaken
`Npm init -y`

Stap 3: het installeren van je packages
`Npm install node_modules`

nu heb je een repo

## Server opstarten

Stap 1: een plek kiezen van je repo
`cd <plek waar jij het project hebt opgeslagen> `

Stap 2: packages installeren 
`npm install`

Stap 3: server starten
`npm start`

Stap 4: in de browser navigeren naar de localhost
http://localhost:3000

## Comitten naar je repo op github
Stap 1: Sluit de terminal 
`cntr c`

Stap 2: checken wat er aangepast is
`git status`

Stap 3: toevoegen
`Git add .`

Stap 4: comitten met commetaar
`git commit -m ‘commetaar’`

Stap 5: pushen naar de repo
`Git push`

Stap 6: Wachtwoord invullen (alleen de eerste keer)

![img comitten](https://github.com/M4TThys123/Blok-Tech/blob/main/public/images/Schermafbeelding%202021-04-06%20om%2012.54.20.png)

zo kun je succesvoll pushen naar GitHub!









