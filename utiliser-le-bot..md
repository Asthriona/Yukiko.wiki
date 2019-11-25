# Utiliser le bot:
Le bot est libre et utilisable pour votre serveur.  
Je demande simplement de laisser la mention qui me cite en developpeur, mais rien ne vous empeche de placer votre nom a coté.  
  
Le bot est écrit en JS avec NodeJS, Discord.js et express.  
il utilise Superagent pour les APIs et MS pour le mute.  
  
## Le déployer:  
pour cela installez nodeJS et utilisez les commandes suivante:
```
apt update && apt upgrade -y #optionel
git clone https://github.com/Asthriona/AsthriModBot.git
cd AsthriModBot
mv botConfig.json.exemple botConfig.json
nano botConfig.json
npm install
node index.js
```
Apres la commande `nano botConfig.json` modifiez le tokken trouvable sur [https://discordapp.com/developers/applications/](Le portaille developeur de Discord) Crée une application cliquez sur bot crez un bot et copiez le tokken. tapez ctrl+x y entré.
Le bot est pret il ne vous reste plus qu'as l'inviter sur votre serveur.
