# Oldhammer · Calculateur de points

Adaptation française de [wh2epvc](https://github.com/primarchofistanbul/wh2epvc) de primarchofistanbul. Télécharger `index.html` et l’ouvrir dans un navigateur. Fonctionne hors ligne.

Le calculateur affiche simultanément le coût selon [Oldhammer: Universal Points System de Zhu](https://realmofzhu.blogspot.com/2011/11/oldhammer-universal-points-system.html) et le barème du calculateur WFB2 d’origine. Sélectionner le mode pour détailler le calcul. Les boutons Humain, Elfe et Ogre réinitialisent aussi l’équipement.

## Calcul

La référence est l’humain à 5 points. Les écarts pondérés des douze caractéristiques donnent le coût brut. Le mode Zhu conserve les fractions et applique le facteur d’Ugezod sans plafond.

| Coût brut B | Facteur |
| --- | --- |
| B ≤ 10 | 1 |
| 10 < B ≤ 15 | 1,5 |
| B > 15 | B / 10 arrondi à l’entier supérieur |

Les intervalles fractionnaires entre les seuils entiers sont une convention de cette adaptation. Le mode WFB2 reproduit les tranches du programme amont, y compris les intervalles non couverts et l’arrondi final au-dessus de 10. Les deux modes acceptent les valeurs nulles et les caractéristiques supérieures à 10.

Les 22 suppléments d’équipement viennent du calculateur WFB2 et s’ajoutent après multiplication. Les statuts héroïques et la magie ne sont pas chiffrés.

| Profil sans équipement | Brut | Zhu |
| --- | ---: | ---: |
| Humain | 5 | 5 |
| Elfe | 8 | 8 |
| Ogre | 18,5 | 37 |
