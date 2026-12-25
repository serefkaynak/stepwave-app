<picture>
  <source media="(prefers-color-scheme: dark)" srcset="stepwave-dark.svg">
  <img src="stepwave.svg" alt="Stepwave" width="440">
</picture>

Stepwave vous dit si quelque chose bouge chez vous en observant à quel point votre signal Wi-Fi fluctue. Ni caméra ni matériel
supplémentaire, un Mac connecté au Wi-Fi suffit. Il se loge dans la barre des menus sous la forme d’une petite maison, et il
peut faire passer le message : par une notification, vers votre téléphone, ou vers Home Assistant.

| | |
| --- | --- |
| **Prix** | Gratuit |
| **Nécessite** | macOS 11 ou version ultérieure et [Node.js](https://nodejs.org/) 18.17 ou version ultérieure. Le téléchargement fait environ 1 Mo |
| **Vérifié par Apple** | Signé avec un Developer ID et notarisé |
| **Demande** | Ni compte ni mot de passe. L’autorisation d’afficher des notifications, une fois que vous activez les messages |
| **Envoie** | Rien, tant que vous ne lui donnez pas une adresse pour les messages ou un broker MQTT. Ni cloud ni télémétrie |
| **Remarque** | Le mouvement. Pas une personne qui reste assise sans bouger, ni qui c’est, ni combien il y en a |
| **N’est pas** | Un système d’alarme, ni un moyen de veiller sur quelqu’un. Voir [Limites](#limites) |

**[Télécharger Stepwave pour Mac](https://github.com/serefkaynak/stepwave-app/releases/latest)** · **[Site web](https://serefkaynak.github.io/stepwave-app/fr/)**

Ce manuel dans d’autres langues : [English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [日本語](README.ja.md)

![La page pendant un mouvement : un titre rouge, la puissance du signal des deux dernières minutes, et une silhouette dans un modèle 3D du logement](panel.png)

*La page pendant un mouvement, ici dans sa version anglaise et avec des données simulées.*

## Installation

1. Téléchargez `Stepwave-<version>-mac.zip` depuis la [dernière version](https://github.com/serefkaynak/stepwave-app/releases/latest).
2. Décompressez-le et déplacez **Stepwave** dans votre dossier Applications.
3. Ouvrez-le. macOS vous demande une fois si vous voulez ouvrir une app téléchargée d’Internet.
4. Stepwave demande d’abord qui d’autre vit avec vous, voir [Les personnes avec qui vous vivez](#les-personnes-avec-qui-vous-vivez).
   Puis il commence à mesurer.

Stepwave nécessite macOS 11 ou version ultérieure et [Node.js](https://nodejs.org/) 18.17 ou version ultérieure. Il vous prévient
s’il ne trouve pas Node.js.

L’app est signée et notarisée : Apple l’a donc vérifiée à la recherche de logiciels malveillants connus. Il n’y a pas de
téléchargement pour Windows ni pour Linux.

Jusqu’ici, l’app a été essayée sur un seul MacBook avec puce Apple et macOS 27. La partie destinée aux Mac Intel est compilée
avec le reste mais n’a jamais été exécutée, et personne n’a encore écouté les consignes vocales du test dans la fenêtre de
l’app. Si quelque chose ne fonctionne pas sur votre Mac, merci d’[ouvrir un ticket](https://github.com/serefkaynak/stepwave-app/issues)
et de dire ce qui s’est passé.

## Utilisation

1. **Posez le Mac à un endroit fixe,** sur une table et non sur vos genoux. Le trajet que vous parcourez devrait passer entre
   lui et le routeur. Le Mac doit être connecté au Wi-Fi, même si vous passez par un câble pour Internet.
2. **Allez et venez pendant 10 secondes.** La page affiche « Mouvement » si le signal vous voit. Cela fonctionne quelques
   secondes après le démarrage. Si rien ne se passe, déplacez le Mac ou connectez-vous à l’autre bande du routeur.
3. **Lancez le test (3 minutes)** pour savoir combien de fois Stepwave voit juste. Des consignes vocales vous disent quand
   rester immobile et quand marcher. Si la marche ne se voit que faiblement, le test abaisse aussi le seuil. Une phase qui perd
   trop de signal est répétée.
4. **Lancez l’enregistrement du logement vide (30 minutes)** en partant. Si le logement vide provoque des fausses alertes, le
   seuil monte.

## L’app

<img src="icon.svg" alt="L’icône de l’app : une maison avec un signal à l’intérieur" width="96">

Ouvrez-la comme n’importe quel autre programme. Stepwave apparaît dans le Dock, affiche la page dans une fenêtre à lui, et
place une petite maison dans la barre des menus.

- **L’icône bouge quand quelque chose bouge.** Pendant un mouvement, le signal dans la maison devient rouge et grandit, dans le
  Dock et dans la barre des menus. La maison est estompée tant que Stepwave ne peut rien dire, par exemple pendant un test.
- **Un point bleu indique qu’il mesure.** Tant que des mesures arrivent, le point dans la maison de la barre des menus est bleu
  et pulse. Quand aucune n’est arrivée depuis 3 secondes, par exemple parce que le Wi-Fi est désactivé, le point est sans
  couleur et reste immobile.
- **Un clic sur la maison ouvre un panneau** avec ce qui se passe en ce moment et les réglages dont vous vous servez le plus :
  la fenêtre peut donc rester fermée.
- **Il peut envoyer des messages** quand quelque chose bouge, voir [Messages](#messages). Il n’en envoie aucun tant que vous
  n’avez pas choisi un moment.
- **Fermer la fenêtre ne l’arrête pas.** Stepwave continue de mesurer. L’icône du Dock disparaît et la maison dans la barre des
  menus reste. Pour retrouver la fenêtre, ouvrez de nouveau l’app ou cliquez sur **Ouvrir Stepwave** dans le panneau.
- **Pour l’arrêter,** appuyez sur ⌘Q ou cliquez sur **Quitter** dans le panneau.

Si le Mac est réglé pour réduire les animations (**Réglages Système › Accessibilité › Animations**), les icônes restent
immobiles et montrent à la place le signal entier, ou le point bleu plein.

### Le panneau

<img src="menu-panel.png" alt="Le panneau sous la maison dans la barre des menus : Aucun mouvement, le signal des deux dernières minutes, les derniers mouvements et les réglages" width="300">

| Dans le panneau | Ce que cela fait |
| --- | --- |
| Le titre et les deux tracés | « Mouvement » ou « Aucun mouvement » et depuis quand, avec la puissance du signal et l’activité des deux dernières minutes |
| **Derniers mouvements** | Les trois derniers mouvements, avec leur pièce une fois les pièces connues |
| **Source du signal** | Passe d’une source à l’autre, parmi celles décrites plus bas |
| **Sensibilité** | Le même curseur que sur la page |
| **Me prévenir en cas de mouvement** | Jamais, toujours, ou entre les deux heures réglées dans la fenêtre. Affiché dès que les messages ont une destination |
| **Enregistrer le logement vide (30 min)** | Lancez-le en partant. Pendant qu’il tourne, **Arrêter l’enregistrement** prend sa place |
| **Annuler le test**, **Annuler le tour des pièces** | Affichés à la place tant que l’un des deux est en cours. Les deux se lancent dans la fenêtre, car ils ont besoin de ses consignes vocales |
| **Ouvrir avec la session** | Lance Stepwave chaque fois que vous ouvrez une session sur le Mac, sans la fenêtre |
| **Ouvrir Stepwave** | Affiche la fenêtre avec la page entière |
| **Quitter** | Arrête la mesure et retire la maison |

Le panneau se ferme d’un clic n’importe où ailleurs ou d’un nouveau clic sur la maison. Un clic droit sur la maison ouvre un
court menu avec **Ouvrir Stepwave** et **Quitter Stepwave**. Le panneau est clair ou sombre, comme le reste du Mac.

Pas encore essayé : la touche Échap pour fermer le panneau, le panneau sur un deuxième écran, et la fermeture puis la
réouverture de session après **Ouvrir avec la session**.

## Messages

Sous **Réglages** dans la fenêtre, **Messages** décide quand Stepwave vous prévient de lui-même. Il ne dit rien tant que vous
n’avez pas choisi un moment.

| Réglage | Ce que cela fait |
| --- | --- |
| **Me prévenir en cas de mouvement** | **Jamais**, **Toujours** (activez-le en partant et désactivez-le à votre retour), ou **Chaque jour entre** deux heures, 23:00 et 07:00 si vous ne les changez pas. Le panneau a le même réglage |
| **Seulement les mouvements qui durent** | Laisse de côté les mouvements qui se terminent en moins de 5, 10 ou 20 secondes. Un animal de compagnie qui passe est souvent reparti plus vite qu’une personne. Stepwave ne sait pas distinguer l’un de l’autre : cela écarte seulement ce qui est court, qui que ce soit. Le message arrive alors plus tard d’autant |
| **Au plus un message toutes les** | 1 à 60 minutes, 10 si vous ne changez rien. Les mouvements survenus entre-temps figurent quand même dans l’historique |
| **Me prévenir quand rien n’a bougé depuis** | Un message après 4, 8, 12 ou 18 heures sans mouvement, à toute heure du jour. Seul le temps pendant lequel Stepwave mesurait compte : pas celui où le Mac était en veille ou le Wi-Fi désactivé |
| **Notifications sur cet ordinateur** | Une notification de macOS pour chaque message. macOS demande une fois si Stepwave peut en afficher. Si vous avez refusé, autorisez-les sous **Réglages Système › Notifications › Stepwave** |
| **Et à cette adresse** | Chaque message part aussi vers cette adresse web, par POST, voir plus bas. Désactivé tant qu’elle est vide |
| **Envoyer un message de test** | En envoie un tout de suite, pour vérifier qu’il arrive. La ligne en dessous dit comment cela s’est passé |

Un message dit « Mouvement à la maison » et depuis quand, ou « Aucun mouvement depuis 8 heures » et quand a eu lieu le dernier
mouvement. Avec un signal simulé, il commence par « Simulation ».

Le message d’absence de mouvement ne peut pas remplacer le fait de veiller sur quelqu’un. Stepwave ne remarque pas une personne
assise ou allongée sans bouger : « aucun mouvement » ne veut donc jamais dire « personne n’est là » ni « quelque chose ne va
pas », et un message qui n’arrive pas ne veut jamais dire que tout va bien.

### Vers votre téléphone, par une adresse web

Stepwave n’a ni serveur ni app pour le téléphone. Pour atteindre votre téléphone, il remet chaque message à une adresse que
vous choisissez, et un service de votre choix prend le relais. Le message quitte votre Mac à ce moment-là, et ne va qu’à cette
adresse.

| Service | Adresse | Envoyé |
| --- | --- | --- |
| [ntfy](https://ntfy.sh/) | `https://ntfy.sh/<a topic name that is hard to guess>` | en texte brut |
| Un bot Telegram | `https://api.telegram.org/bot<token>/sendMessage?chat_id=<chat>&text={text}` | l’un ou l’autre |
| Home Assistant, déclencheur webhook | `http://<home assistant>:8123/api/webhook/<webhook id>` | en JSON |

Pour ntfy, la partie entre chevrons est un nom de sujet (topic) difficile à deviner, que vous choisissez.

Stepwave place le message là où l’adresse contient `{text}`. En texte brut, le corps de la requête est la même phrase. En
JSON, il ressemble à ceci, ici avec les textes de la version anglaise :

```json
{
  "app": "Stepwave",
  "event": "motion",
  "title": "Motion at home",
  "text": "Motion at home. Since 23:41.",
  "detail": "Since 23:41.",
  "at": "2026-12-25T20:41:07.000Z"
}
```

`event` vaut `motion`, `quiet` ou `test`. Si des pièces sont configurées et que le tour des pièces a réussi, `room` donne le
nom de la plus probable.

Toute personne qui connaît l’adresse peut lire les messages ou en envoyer elle-même : traitez-la donc comme un mot de passe.
Elle est conservée dans `preferences.json`, voir [Vos données](#vos-données).

Essayé jusqu’ici : l’envoi en JSON, en texte brut et avec `{text}` vers un récepteur sur le même Mac. Pas encore essayé : ntfy,
Telegram et Home Assistant eux-mêmes, ni si la notification de macOS apparaît vraiment.

### Home Assistant, par MQTT

Sous **Réglages › Home Assistant**, saisissez l’adresse du broker MQTT qu’utilise Home Assistant, par exemple
`mqtt://192.168.1.10`, ou `mqtts://` pour un broker qui parle TLS, avec le nom d’utilisateur et le mot de passe s’il les
demande. Stepwave apparaît alors de lui-même dans Home Assistant, sous la forme d’un appareil nommé **Stepwave** avec un seul
capteur de mouvement.

| Topic | Ce qu’il dit |
| --- | --- |
| `stepwave/<id>/motion` | `ON` pendant un mouvement, `OFF` sinon |
| `stepwave/<id>/available` | `online` tant que Stepwave mesure. `offline` tant qu’il ne peut rien dire (aucune mesure, un test en cours) ou qu’il ne tourne pas, pour qu’une automatisation ne prenne pas le silence pour du calme |
| `homeassistant/binary_sensor/stepwave_<id>/motion/config` | Ce dont Home Assistant a besoin pour configurer le capteur de lui-même |

`<id>` est créé une fois pour votre exemplaire de Stepwave. **Réglages** affiche les deux topics, si bien que tout autre
programme qui parle MQTT peut aussi les utiliser. Les trois sont conservés par le broker, pour que celui qui se connecte plus
tard apprenne l’état actuel.

La ligne sous le formulaire dit si le broker a accepté la connexion et, sinon, pourquoi. Si elle est perdue, Stepwave réessaie
de lui-même. Le mot de passe est conservé dans `preferences.json`, lisible uniquement par votre compte utilisateur, et n’est
plus jamais affiché.

Essayé jusqu’ici : avec un broker Mosquitto sur le même Mac, avec et sans mot de passe. Pas essayé : Home Assistant lui-même,
ni un broker avec TLS.

## Langue

Stepwave parle anglais, turc, allemand, français et japonais. Il suit la langue de votre Mac. Pour en choisir une autre :

- **Réglages › Langue** dans la fenêtre change la page, le panneau, les messages et la voix du test.
- Les menus de l’app elle-même suivent macOS : **Réglages Système › Général › Langue et région › Applications** définit une
  langue pour Stepwave seul.

Les traductions ont été faites par une machine et n’ont pas encore été vérifiées par des locuteurs natifs. Si quelque chose
sonne faux, merci d’[ouvrir un ticket](https://github.com/serefkaynak/stepwave-app/issues). Les consignes vocales utilisent la
voix dont macOS dispose pour cette langue. Pas encore essayé : les consignes dans une autre langue que l’anglais.

## Sources du signal

Vous choisissez la source sous **Réglages** dans la fenêtre, ou dans le panneau. Chaque source garde son propre test, ses
réglages et son historique.

| Source | Mesure avec | Essayé jusqu’ici |
| --- | --- | --- |
| **Mac, sans quitter le Wi-Fi** | La connexion Wi-Fi du Mac. Le Wi-Fi continue de fonctionner | À la maison, sur un MacBook |
| **AP Cisco**, expérimental | Un point d’accès Cisco en mode sniffer, voir plus bas | Seulement avec un substitut du point d’accès |
| **Mac, mode écoute**, expérimental | Ne fonctionne pas encore depuis l’app : macOS demande un mot de passe pour lequel l’app n’a pas de champ | |

Les sources expérimentales sont masquées tant que vous ne cochez pas **Afficher les sources expérimentales** sous
**Réglages**. Elles écoutent tous les appareils du canal Wi-Fi, y compris ceux d’autres personnes, et elles ont été bien moins
essayées. Ne les utilisez que sur votre propre réseau, et prévenez les personnes dont les appareils s’y trouvent. Écouter un
réseau qui n’est pas le vôtre est contraire à la loi dans de nombreux pays.

## Les pièces en 3D, avec un point d’accès Cisco

**Expérimental.** La pièce où a lieu le mouvement n’a été vérifiée jusqu’ici que dans une simulation. Prenez-la comme une
supposition.

La connexion du Mac lui-même est un seul signal : celui entre le Mac et le routeur. Un point d’accès en mode sniffer mesure
chaque paquet entendu sur le canal. Chaque appareil qui reste en place (routeur, téléviseur, caméra, imprimante) devient un
lien distinct, qui surveille le trajet entre lui et le point d’accès. Les téléphones, les montres et les ordinateurs portables
utilisent des adresses aléatoires et sont laissés de côté. Pris ensemble, ces liens montrent dans quelle pièce a lieu le
mouvement.

Un tel point d’accès entend les paquets de tous ceux qui sont sur ce canal, y compris ceux des voisins et des invités. Stepwave
ne lit que la puissance de chaque paquet et ne regarde jamais à l’intérieur, mais cela ne vaut pas autorisation : ne l’utilisez
que sur votre propre réseau.

Cela fonctionne avec des points d’accès tels que le C9130AX derrière un WLC Catalyst 9800 ou AireOS. **Un WLC intégré (EWC) ne
fonctionne pas.** Si le WLC tourne à l’intérieur d’un point d’accès (sa page indique « Embedded Wireless Controller »), Cisco
ne prend pas en charge le mode sniffer. **Utilisez un point d’accès de réserve,** car personne ne peut se connecter à un point
d’accès en mode sniffer.

1. **Placez le point d’accès** loin du routeur, de façon que vos trajets passent entre les deux.
2. **Activez le mode sniffer sur le WLC.** Utilisez le canal de votre routeur et l’adresse IP du Mac sur lequel tourne
   Stepwave. La page affiche cette adresse. Le WLC doit pouvoir la joindre.

   Catalyst 9800 (le point d’accès se reconnecte quelques minutes après le changement de mode) :

   ```
   ap name <AP> mode sniffer
   ap name <AP> dot11 5ghz slot 1 sniff <channel> <IP address of the Mac>
   ```

   AireOS (pour 2,4 GHz, écrivez `802.11b` au lieu de `802.11a`) :

   ```
   config ap mode sniffer <AP>
   config ap sniff 802.11a enable <channel> <IP address of the Mac> <AP>
   ```

3. **Choisissez AP Cisco comme source du signal.** Dès que des paquets arrivent, la liste « Appareils entendus » se remplit.
4. **Disposez les pièces.** Nommez jusqu’à 6 pièces et faites-les glisser à leur place. Le plan ne sert qu’à l’image.
5. **Faites le tour des pièces (environ 5 minutes).** Des consignes vocales vous envoient de pièce en pièce, plusieurs fois de
   suite. Chaque visite est ensuite jugée par un modèle qui ne l’a pas vue. Une silhouette n’apparaît que s’il choisit la bonne
   pièce bien plus souvent que ne le ferait le hasard.

Dès lors, la silhouette se tient dans la pièce la plus probable, les sols montrent la probabilité de chaque pièce, et la liste
des mouvements indique la pièce. Bon à savoir :

- **La silhouette n’est pas une image de vous.** Ses pas sont décoratifs. La puissance du signal ne montre ni l’endroit exact
  ni la posture.
- Quand plusieurs personnes bougent, elle montre l’endroit le plus actif. Un changement de pièce apparaît au bout d’environ
  5 secondes.
- Il faut des appareils qui restent en place dans des pièces différentes : téléviseurs, enceintes, prises connectées, caméras.
  Quatre ou plus, c’est un bon début.
- Refaites le tour des pièces après avoir déplacé le point d’accès, un gros meuble ou l’un de ces appareils.
- Jusqu’ici, cela n’a été vérifié que sur des logements simulés, avec des murs et des réflexions, pas dans un vrai. Le résultat
  de votre propre tour est le chiffre qui compte.

Quand vous avez terminé, remettez le point d’accès en mode `local` (`ap name <AP> mode local` ou
`config ap mode local <AP>`).

Si aucun paquet n’arrive : le port UDP 5000 est-il ouvert du WLC vers le Mac, le pare-feu bloque-t-il node, un autre programme
utilise-t-il ce port ?

## Comment il décide

Le signal est lu 10 fois par seconde. Toutes les demi-secondes, Stepwave mesure de combien il a fluctué pendant les 8 dernières
secondes, en dB. Les mesures sont d’abord moyennées sur une demi-seconde, car les cartes oscillent entre deux valeurs voisines
même quand rien ne bouge.

Cette fluctuation est comparée au niveau de repos : le dixième le plus calme des 30 dernières minutes. 1× correspond au repos.
À 3×, la page signale un mouvement (2× avec un point d’accès), et après 10 secondes de calme le mouvement se termine. Le niveau
de repos est appris pendant que Stepwave tourne. C’est pourquoi il n’a pas besoin de test, s’accommode de quelqu’un qui bouge
dès le départ, et s’adapte quand le Mac ou un appareil est déplacé.

Avec un point d’accès, cela se fait pour chaque appareil séparément. Une personne n’est qu’à un endroit à la fois : le score
combine donc les 3 liens les plus actifs.

Le test ne désactive rien. Il compare 4 phases immobiles à 4 phases de marche, et juge chaque paire de phases avec un seuil
choisi sans cette paire. Une phase perturbée ne le fausse pas.

## Limites

- Il détecte le mouvement, pas la présence. Une personne qui reste assise sans bouger ou qui dort est invisible.
- Il ne peut dire ni combien de personnes il y a ni qui elles sont, et il ne distingue pas une personne d’un animal de
  compagnie.
- Des mouvements lui échappent. Ce qui se passe à l’écart de la ligne entre le Mac et le routeur est ce qui modifie le moins le
  signal, et ce qui passe inaperçu en premier.
- Des animaux de compagnie, des ventilateurs et des rideaux peuvent provoquer des fausses alertes. La personne assise devant le
  Mac aussi : c’est le mouvement tout près de lui qui compte le plus. Stepwave fonctionne le mieux sur un Mac qui reste au même
  endroit et que personne n’utilise.
- Les murs ne l’arrêtent pas. Un mouvement dans la pièce voisine ou chez les voisins peut apparaître. Baissez la sensibilité si
  c’est le cas.
- Les seuils habituels reposent pour l’instant sur peu de données : 3× sur des enregistrements dans un seul logement et un seul
  bureau, 2× sur des logements simulés.
- macOS indique grossièrement le signal de la connexion, par pas de 1 dB, et certaines cartes l’actualisent rarement. Sur
  certains Mac, cela ne fonctionne pas du tout. Le test sert à le savoir.
- Ce n’est pas un système d’alarme, et il ne veille sur personne. Ne comptez pas sur lui pour surprendre un cambrioleur ni pour
  veiller sur une personne qui a besoin de soins.
- Il ne mesure que tant que le Mac n’est pas en veille et qu’il est connecté au Wi-Fi.

## Les personnes avec qui vous vivez

Stepwave dit quelque chose de toutes les personnes de la maison : quand elles se lèvent, quand elles sont sorties, quand elles
rentrent. Avant son premier démarrage, il demande donc qui d’autre vit avec vous.

- **Prévenez-les avant de l’activer,** ainsi que toute personne qui reste un certain temps. Il existe une [note à leur intention](https://serefkaynak.github.io/stepwave-app/fr/note.html)
  qui dit ce que Stepwave fait et ce qu’il ne peut pas faire. **Réglages** contient la même note, à copier.
- **Ne l’utilisez pas pour surveiller quelqu’un qui n’est pas au courant.** Dans de nombreux pays, c’est contraire à la loi, et
  ce n’est pas à cela que sert Stepwave.
- La maison dans la barre des menus est là pour elles aussi. Stepwave n’a aucun réglage qui la masque.
- La liste des mouvements peut être effacée, mais pas sans laisser de trace : la page indique alors quand cela a été fait.

## Vos données

Tout reste sur votre Mac, dans `~/Library/Application Support/Stepwave`, et la page ne s’ouvre que sur ce Mac. Il n’y a ni
compte, ni cloud, ni télémétrie : Stepwave n’a aucun serveur à qui envoyer quoi que ce soit.

Rien ne quitte le Mac tant que vous ne l’avez pas relié vous-même, voir [Messages](#messages) : chaque message vers l’adresse
web que vous avez donnée, et l’état du capteur de mouvement vers votre broker MQTT. Les deux sont vides tant que vous ne les
renseignez pas.

`preferences.json`, dans ce dossier, contient ce que vous avez choisi pour toute l’app : votre réponse au sujet des personnes
avec qui vous vivez, quand envoyer des messages, l’adresse web, ainsi que l’adresse, le nom d’utilisateur et le mot de passe du
broker. Seul votre compte utilisateur peut le lire.

Chaque source y a son propre dossier :

| Fichier | Contenu |
| --- | --- |
| `settings.json` | Résultat du test, niveau de repos, sensibilité, vos pièces et leurs motifs |
| `events.jsonl` | Début, fin, pic et pièce la plus probable de chaque mouvement |
| `trace/` | Résumés par tranches de 10 secondes pour le tracé des 24 heures |
| `tests/` | Mesures brutes des tests et des tours des pièces. Les fichiers qui commencent par `failed` montrent pourquoi l’un d’eux n’a pas pu se terminer |
| `key.txt` | Clé aléatoire qui masque les adresses des appareils |

Avec un point d’accès, Stepwave ne regarde jamais à l’intérieur des paquets. Les adresses des appareils et les noms des réseaux
n’apparaissent que sur la page. Les fichiers contiennent des identifiants brouillés avec la clé.

Ce que l’app a à signaler pendant qu’elle tourne va dans `~/Library/Logs/Stepwave.log`.

## Désinstallation

1. Désactivez **Ouvrir avec la session** dans le panneau, si vous l’aviez activé. Cela supprime
   `~/Library/LaunchAgents/io.github.serefkaynak.stepwave.plist`.
2. Quittez Stepwave et déplacez-le du dossier Applications vers la corbeille.
3. Supprimez `~/Library/Application Support/Stepwave` et `~/Library/Logs/Stepwave.log`.

## À propos

L’utilisation de Stepwave est gratuite. L’app contient sa licence et les licences des logiciels qu’elle embarque : faites un
clic droit sur Stepwave dans Applications, choisissez **Afficher le contenu du paquet** et regardez dans `Contents/Resources`.

Le logo est dessiné avec [Anybody](https://github.com/Etcetera-Type-Co/Anybody), une police qui va de l’étroit et gras au large
et fin. C’est ainsi qu’un pas se transforme en onde. La page et le site web sont composés en Atkinson Hyperlegible Next.
