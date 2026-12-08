L'interface web et l'API utilisent des URLs absolues en dur : l'application doit être installée à la racine de son domaine (chemin `/`).

L'application n'a pas de connexion propre : l'accès est contrôlé par la permission YunoHost sur l'URL de l'app (par défaut, tous les utilisateurs YunoHost). Toute personne autorisée via le SSO peut créer des jobs d'extraction et télécharger les résultats — accordez l'accès avec prudence.

Les options d'extraction (langue, zoom, profondeur) se règlent par job dans l'interface web ou l'API, pas dans les paramètres de l'app.

Les journaux sont dans `/var/log/$app/$app.log`. La base de données des jobs et les résultats CSV se trouvent dans `/home/yunohost.app/$app/webdata/`.

Si les jobs échouent avec des erreurs de navigateur, la build Chromium peut être réinstallée :

```bash
sudo -u $app env PLAYWRIGHT_INSTALL_ONLY=1 \
  PLAYWRIGHT_BROWSERS_PATH=/home/yunohost.app/$app/browsers \
  /var/www/$app/gmaps
```
