---
title: "Battement d’ailes"
summary: "Les élytres planent partout. Dans l’End, d’où elles viennent, elles peuvent aussi battre des ailes."
category: elytra
pillar: exploration-navigation
mod: exploration-reloaded
status: stable
since: "0.5.0-beta"
featured: true
order: 5
vanilla: "Le vol en élytres finit par se résumer aux fusées. Avec une ferme à poudre à canon, il suffit de maintenir le clic droit pour aller tout droit, à vitesse constante, indéfiniment."
problem: "Les fusées effacent la préparation des itinéraires. Relief, distance et autres moyens de transport perdent leur intérêt dès que les élytres sortent."
solution: "Les fusées ne donnent aucune poussée. Dans l’Overworld et le Nether, les élytres sont de vrais planeurs. Dans l’End, appuyez sur Espace en vol pour battre des ailes, gagner environ deux blocs, puis redescendre en planant."
tags: [elytra, flight, end, wingbeat, cloudskipper]
related: [map-book]
wiki: [/wiki/elytra-flight]
decisions: [/design/why-elytra-beat-their-wings-in-the-end, /design/why-rockets-no-longer-power-elytra]
credits:
  - name: Aileron
    author: ryanhcode et Violunae
    url: https://github.com/LodestarMC/Aileron
    license: LGPL-3.0-only
    note: Effleure-nuages vient d’Aileron, tout comme le vol par feux de camp que ce système remplace.
  - name: Eleron
    author: sindercube
    url: https://codeberg.org/sindercube/eleron
    license: LGPL-3.0-only
    note: La réécriture Fabric d’Aileron, base de la première version.
details:
  - label: "Où"
    value: "Dans l’End seulement. Ailleurs, les ailes frémissent sans vous porter"
  - label: "Rythme"
    value: "Un battement toutes les 1,2 seconde"
  - label: "Portance"
    value: "Environ 2 blocs par battement, regard à l’horizontale"
  - label: "Vol à plat"
    value: "Environ 18 blocs par seconde en battant en rythme"
  - label: "Fusées"
    value: "Aucune poussée, dans aucune dimension : une simple traînée de fumée"
---

## Ce qui change

Les élytres planent. Dans l’Overworld et le Nether, elles ne font rien d’autre : l’altitude vient d’une montagne, d’une tour ou d’une falaise. Une fusée allumée en vol laisse cinq secondes de fumée de signal et ne pousse rien.

Dans l’End, les élytres sont chez elles. Appuyez sur **Espace** en plein vol et les ailes battent : elles se lèvent, s’abaissent en vous soulevant, puis reviennent en place pendant que vous redescendez en planant.

## Pourquoi seulement dans l’End

Là-bas, des îles entières flottent au-dessus du vide. Quelque chose les retient, et les élytres viennent du même endroit : leurs ailes savent s’y appuyer.

Le jeu le montre plutôt que de l’expliquer :

- Dans l’End, chaque battement soulève des particules violettes sous les ailes.
- Ailleurs, les ailes ne font que frémir. Elles essaient, mais l’air ne leur offre aucun appui.
- Le progrès **Ciel natal**, placé après celui des élytres, indique où aller.

## Voler en rythme

Un battement donne une courte poussée, puis les ailes récupèrent pendant 1,2 seconde. Battez régulièrement pour rester en l’air. Arrêtez-vous et vous planez vers le bas, comme partout.

Monter coûte de la vitesse. Avec le regard légèrement vers le bas, vous avancez à environ 20 blocs par seconde. À 20 degrés vers le haut, vous montez bien, mais ralentissez à 8 environ. Trop raide, et vous décrochez.

Les ailes donnent le tempo : dès qu’elles ont repris leur position de vol plané, vous pouvez battre à nouveau. Un point à l’écran dit la même chose, en première et en troisième personne, et les autres joueurs voient vos ailes bouger.

## Effleure-nuages

**Effleure-nuages I à III (Cloudskipper)** compense une partie de la traînée au-dessus de Y=100, avec un maximum vers Y=230. Il fonctionne dans toutes les dimensions et allonge les longs vols planés.

Cheminée (Smokestack), l’autre enchantement d’élytres, disparaît avec les feux de camp dont il dépendait. Les mondes existants se nettoient seuls : l’équipement perd seulement Cheminée, et un livre qui ne contenait rien d’autre redevient un livre ordinaire.

::tip
**X** replie immédiatement les ailes en vol. Les deux touches se changent dans les commandes.
::

## Règle de jeu

| Règle | Par défaut | Effet |
| :-- | :-- | :-- |
| `firework_boosts_flight` | false | Passer à true rétablit la propulsion par fusées |
