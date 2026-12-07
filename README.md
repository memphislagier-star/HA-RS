# ha-rs — application iOS

Application iPhone / iPad qui affiche l'interface de **ha-rs** (serveur domotique sur Raspberry Pi).

## Installer avec FlareStore (ou tout store au format AltStore)
Ajoute cette source dans le store :

```
https://raw.githubusercontent.com/memphislagier-star/HA-RS/main/source.json
```

Lien direct (à ouvrir dans Safari sur l'appareil) : `flarestore://addRepo=https://raw.githubusercontent.com/memphislagier-star/HA-RS/main/source.json`

L'`.ipa` publiée n'est **pas signée** : le store la signe avec ton compte Apple.

## Premier lancement
- L'app cherche le serveur sur `RaspB.local`, `192.168.1.22`, puis via Tailscale (`100.78.162.30`, `raspb`).
- Saisis ton jeton d'accès ha-rs une seule fois ; la session est mémorisée dans le Trousseau.
- Hors du domicile : active Tailscale sur l'appareil.

## Mises à jour
Chaque nouvelle version est publiée comme *release* avec son `.ipa`, et `source.json` est mis à jour.
