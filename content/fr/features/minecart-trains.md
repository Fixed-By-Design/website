---
title: "Trains de wagonnets"
summary: "Attelez vos wagonnets avec des chaînes, accrochez un wagonnet à fourneau : il en tire jusqu’à seize dans les virages et les pentes."
category: minecarts-trains
pillar: transportation
mod: minecarts-overhaul
status: stable
since: "0.5.0-beta"
order: 10
vanilla: "Les wagonnets à fourneau roulent à demi-vitesse, perdent leur poussée, n’acceptent que charbon et charbon de bois, et écartent les autres wagonnets au lieu de les tirer. Personne ne les utilise."
problem: "Les wagonnets déplacent un seul chargement ou un joueur à la fois. Sans attelage, construire des rails pour la logistique n’a guère d’intérêt face à une boîte de Shulker dans un coffre de l’Ender."
solution: "Les wagonnets à fourneau deviennent des locomotives. Ils avancent avec une poussée constante, brûlent n’importe quel combustible, se ravitaillent depuis un wagonnet à coffre ou à entonnoir derrière eux et tirent jusqu’à seize wagonnets attelés par des chaînes, qui suivent exactement les rails. Les bannières distinguent les trains et les rails détecteurs les trient."
tags: [minecarts, trains, furnace-minecart, coupling, transportation]
related: [copper-rails]
wiki: [/wiki/trains]
details:
  - label: "Longueur"
    value: "Une locomotive et jusqu’à seize remorques, selon une règle de jeu"
  - label: "Espacement"
    value: "1,5 bloc"
  - label: "Vitesse de pointe"
    value: "La même quelle que soit la longueur"
  - label: "Réservoir"
    value: "32 000 ticks, environ 26 minutes et 40 secondes"
  - label: "Accélération"
    value: "40 blocs/s en 4 secondes seule, 12 avec 4 wagonnets vides, 20 avec 8"
---

## La locomotive

Le wagonnet à fourneau classique est remplacé partout, y compris dans les mondes existants. Les anciens wagonnets adoptent le nouveau comportement sans migration.

Il ne roule plus à demi-vitesse. Une pente le ralentit en proportion : un train lourd monte moins vite mais ne recule jamais. Les autres wagonnets ne peuvent pas le pousser : un choc arrière ne le fait pas dérailler. Au lieu d’une poussée décroissante, il pousse dans sa direction tant qu’il a du carburant.

**Il brûle de tout.** Tous les combustibles enregistrés fonctionnent : charbon pour 1 600 ticks, bâton de Blaze pour 2 400, seau de lave pour 20 000 avec restitution du seau. Le réservoir contient 32 000 ticks. Un apport qui dépasserait cette limite est refusé pour éviter le gaspillage.

**Les rails de propulsion servent d’interrupteur.** Un rail alimenté allume la locomotive ; un rail non alimenté l’arrête en son centre, à toute vitesse, et l’éteint. Le carburant est conservé dans les deux cas. Une gare peut donc se limiter à un rail non alimenté.

**Sans carburant, elle s’arrête vite.** Une locomotive éteinte multiplie sa vitesse horizontale par 0,75 à chaque tick, contre 0,98 dans le jeu de base. Elle s’arrête en quelques blocs plutôt que de continuer sur une centaine.

## L’attelage

Un clic droit avec une chaîne sur deux wagonnets les attelle. La chaîne pend entre eux ; une hache la coupe et vous la rend. Un wagonnet accepte deux attelages, un train une seule locomotive.

Les wagonnets attelés tiennent ensemble tout seuls. Poussez-en un, les autres suivent : c’est tout ce qu’il faut pour une gare de triage. Une locomotive tire les wagonnets attelés derrière elle et pousse ceux de devant, jusqu’à seize.

Sur un rail d’activation alimenté, une locomotive attelle les wagonnets libres alignés derrière elle. Elle utilise des cordes au lieu de chaînes : elles ne coûtent rien et ne rendent rien.

Chaque remorque suit un wagonnet de sondage invisible placé un espacement derrière le précédent. À chaque tick, elle en reprend la position, l’inclinaison, l’orientation et la vitesse. Le train suit exactement les courbes et les pentes.

La longueur coûte de l’accélération. Un wagonnet vide pèse la moitié d’une locomotive, un coffre plein une fois et demie un vide. Tous les trains atteignent la même vitesse de pointe, les longs y mettent plus de temps.

## Les bannières

Une locomotive arbore la bannière avec laquelle vous faites un clic droit. Un rail détecteur avec une bannière à côté ne réagit qu’aux trains qui portent la même. Cela suffit pour construire un aiguillage qui trie les trains sans poudre de redstone. Les rails classiques gardent leur direction jusqu’au passage du dernier wagonnet.

## Rouler seul

Une locomotive allumée garde chargés les tronçons qui l’entourent, comme une perle de l’Ender lancée. Un train arrêté en gare reste chargé une minute. Une règle de jeu limite le nombre de trains concernés en même temps, huit par défaut.

## Le ravitaillement automatique

Sous 100 ticks de carburant, la locomotive prélève un combustible par tick dans la première remorque si c’est un wagonnet à coffre ou à entonnoir. Les seaux de lave sont remplacés sur place par des seaux vides.

Avec un coffre rempli de charbon derrière elle, une locomotive roule jusqu’à épuisement du stock.

## Quand le train se sépare

Une chaîne étirée au-delà de six blocs casse et tombe au sol. Casser un wagonnet libère les deux côtés et fait tomber ses chaînes. Une corde lâche aussi quand un wagonnet s’immobilise hors des rails.

En cas de déraillement, le wagonnet sorti des rails et ceux qui le suivent passent à une traction alignée sur l’orientation et la vitesse de la locomotive. Le train garde sa formation au lieu de partir dans huit directions.

Les attelages sont sauvegardés avec les wagonnets : trains et rames à l’arrêt survivent au rechargement du monde. Un passage de portail détache volontairement le train et force le chargement des chunks pour ne perdre aucun wagonnet.

## Le wagonnet distributeur

Ce wagonnet possède les neuf emplacements d’un distributeur et tire sur les rails d’activation alimentés, une fois par déclenchement avec huit ticks de délai. Tous les comportements du distributeur classique fonctionnent : projectiles, seaux, TNT, fusées et équipement d’armure.

S’accroupir et faire un clic droit inverse sa direction de tir. L’attelage corrige automatiquement son orientation pour conserver le même sens de tir par rapport au train.
