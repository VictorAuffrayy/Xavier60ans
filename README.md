# ❄️ Le Grand Quiz des 60 ans de Xavier

Quiz interactif façon plateau TV, ambiance Grand Nord.

- **La TV** (un ordinateur branché dessus) affiche les questions, les réponses et le classement.
- **Les invités** scannent le QR code et répondent sur leur téléphone. Chacun joue pour soi, sans chrono.
- **Xavier** scanne son propre QR code : son téléphone devient la télécommande. Il lance les questions (elles s'enchaînent dans l'ordre, manche après manche), révèle les bonnes réponses, choisit ses réponses préférées aux questions ouvertes et peut contester (+1 / −1 point).

Tout tient dans un seul fichier : `index.html`.

## Mettre en ligne (Netlify, comme le quiz du judo)

1. Sur Netlify : **Add new site → Import an existing project → GitHub → Xavier60ans**.
2. Pas de commande de build, dossier de publication : `/` (la racine).
3. Le site est en ligne : ouvre son adresse sur l'ordinateur branché à la TV.

## Le soir de la fête

1. Sur l'ordinateur de la TV, ouvre le site puis clique sur **Lancer la soirée**.
2. Les invités scannent le grand QR code et tapent leur prénom.
3. Xavier scanne le petit QR code « Télécommande de Xavier ».
4. Xavier appuie sur **C'est parti !** : la TV affiche « Vous êtes prêts pour voyager avec Patrick ? », « C'est parti ! », un décompte 3, 2, 1, puis la première question.
5. Après chaque révélation, **Question suivante**. Les questions s'enchaînent dans l'ordre de l'éditeur, puis le podium arrive à la fin.
6. Le podium se dévoile petit à petit : à chaque appui, Xavier révèle la 3e place, puis la 2e, puis la 1re (avec roulement de tambour), et enfin le classement complet.

En secours, le bouton **🎮 Piloter ici** de l'ordinateur ouvre la même télécommande sur l'écran de l'ordinateur.
Si la page de la TV se recharge par erreur, **Reprendre la partie** garde les scores, et les invités se reconnectent tout seuls.

## Types de questions

| Type | Les invités | Xavier |
|---|---|---|
| Choix multiples (2 à 5 réponses) | touchent une réponse | touche la ou les bonnes réponses, puis « Révéler » |
| Vrai / Faux | touchent Vrai ou Faux | révèle la bonne |
| Réponse libre | écrivent ce qu'ils veulent | choisit ses coups de cœur (+1 point chacun) |
| Nombre à deviner | tapent un nombre | tape la vraie valeur (ou elle est déjà enregistrée) : le plus proche gagne |

On peut changer de réponse tant que Xavier n'a pas révélé.

## Modifier les questions

Accueil → **✏️ Modifier les questions**. Tout est enregistré dans le navigateur de l'ordinateur, photos comprises.
Pour jouer sur un autre ordinateur : **Exporter** ici, puis **Importer** là-bas.

L'ordre des manches et des questions dans l'éditeur (flèches ↑ ↓) est l'ordre du jeu. Les manches vides sont sautées.
Les manches bonus « Vrai ou faux express », « Photo mystère », « Qui a dit ça ? » et « Le Grand Nord en chiffres » sont vides au départ, à remplir dans l'éditeur.

## Tester avant la fête

Accueil → **🧪 Tester sur cet ordi** : les boutons « Ouvrir un invité » et « Ouvrir la télécommande » ouvrent des onglets qui jouent entre eux sans internet. À faire depuis le site en ligne (pas en double-cliquant sur le fichier).

## Chrono (facultatif)

Dans **✏️ Modifier les questions**, chaque question a un champ « ⏱️ Temps pour répondre » (vide = pas de chrono). En haut de l'éditeur, « Appliquer à tout » met le même temps à toutes les questions.
Quand le temps est écoulé, les téléphones se bloquent. C'est toujours Xavier qui choisit la bonne réponse, la révèle, puis passe à la question suivante.

## Musique

Un seul morceau, « Happy Birthday » instrumental (`music/happy-birthday.mp3`), joue en boucle sur la TV. Il baisse tout seul pendant le décompte, les questions et le roulement de tambour.
En bas à gauche de la TV : **🔉 −** pour baisser le volume, **🔊 +** pour le monter, et le bouton du milieu (**🎵 60 %**) pour stopper ou réactiver la musique. Les mêmes boutons sont sur la télécommande de Xavier. Le volume choisi est retenu.
Si le navigateur bloque le son au démarrage, un clic n'importe où sur la TV lance la musique.
