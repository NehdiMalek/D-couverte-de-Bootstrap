# Réponses – TP Bootstrap « Fiche patient »

**Nom, prénom :**

## Étape 1

1. Pourquoi faut-il copier le code d'intégration depuis la documentation officielle plutôt que depuis un forum ou un ancien TP ?

   _Votre réponse :_
   Parce que la documentation officielle fournit un code fiable et à jour, compatible avec la version de Bootstrap utilisée. Un forum ou un ancien TP peut contenir un code obsolète ou incorrect.

2. À quoi sert l'attribut `integrity=` ? Et `crossorigin="anonymous"` ?

   _Votre réponse :_
   L'attribut integrity permet de vérifier que le fichier téléchargé n'a pas été modifié. crossorigin="anonymous" permet de charger la ressource depuis un autre domaine sans envoyer d'informations d'identification.


## Étape 3

3. Que se passe-t-il quand la fenêtre devient plus étroite que 768 px ? Quelle classe provoque ce comportement ?

   _Votre réponse :_
   Les deux cartes qui étaient côte à côte s'affichent l'une sous l'autre pour s'adapter à la petite largeur de l'écran. La classe col-md-6 provoque ce comportement.

## Étape 4

4. À quoi sert la classe `table-responsive` ? Comment le vérifiez-vous dans le navigateur ?

   _Votre réponse :_
   Elle permet au tableau de défiler horizontalement lorsque l'écran est trop étroit. On peut le vérifier en réduisant la largeur de la fenêtre du navigateur.

## Étape 5

5. Pourquoi chaque `<label>` possède-t-il un attribut `for` qui correspond à l'`id` d'un champ ?

   _Votre réponse :_
   Cela permet d'associer le label à son champ de saisie. Quand on clique sur le label, le curseur se place directement dans le champ correspondant. Cela améliore aussi l'accessibilité du formulaire.

## Bilan

6. Citez deux avantages et une limite de Bootstrap par rapport à du CSS écrit à la main.

   _Votre réponse :_
Deux avantages :
-Bootstrap permet de créer rapidement des interfaces responsives grâce à ses classes prédéfinies.
-Il fournit des composants et des styles prêts à utiliser, ce qui fait gagner du temps.

Une limite :
-Les sites peuvent avoir une apparence similaire et la personnalisation peut être moins libre qu'avec du CSS écrit à la main.

