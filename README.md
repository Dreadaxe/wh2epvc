# Oldhammer · Point Value Calculator

[Open calculator](https://dreadaxe.github.io/wh2epvc/) · [Benchmark](https://dreadaxe.github.io/wh2epvc/#benchmark) · [Français](#français) · Based on [primarchofistanbul’s wh2epvc](https://github.com/primarchofistanbul/wh2epvc).

Download `index.html` and open it in a browser. The calculator works offline. English is the default. Use the **EN / FR** selector to switch languages without changing stats, equipment or scoring mode. The browser remembers the choice when local storage is available.

Compare [Zhu’s Universal Points System](https://realmofzhu.blogspot.com/2011/11/oldhammer-universal-points-system.html) with the original WFB2 calculator. Both start from a 5-point human and add equipment after multiplying the profile cost. Selecting Human, Elf or Ogre clears equipment. Their unequipped costs are 5, 8 and 37 points respectively.

For fractional profile costs, this adaptation applies ×1 up to 10, ×1.5 above 10 through 15, then multiplies by the profile cost divided by 10 rounded up to the next integer. The product stays unrounded. Original mode retains the original calculator’s gaps between bands and upward rounding above 10. Both accept zeros and stats over 10. Magic and hero status are excluded.

## Français

Le sélecteur **EN / FR** change la langue sans modifier le profil, l’équipement ni le mode de calcul. L’anglais est la langue par défaut. Le navigateur mémorise le choix si le stockage local est disponible.

Adaptation bilingue de [wh2epvc](https://github.com/primarchofistanbul/wh2epvc) de primarchofistanbul. Télécharger `index.html` et l’ouvrir dans un navigateur. Fonctionne hors ligne.

Le calculateur affiche simultanément le coût selon [Oldhammer: Universal Points System de Zhu](https://realmofzhu.blogspot.com/2011/11/oldhammer-universal-points-system.html) et le barème du calculateur WFB2 d’origine. Sélectionner le mode pour détailler le calcul. Les boutons Humain, Elfe et Ogre réinitialisent aussi l’équipement.

### Calcul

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

## Benchmark · v0.4

[Open Benchmark](https://dreadaxe.github.io/wh2epvc/#benchmark) · [Oldhammer Rules Index](https://oldhammer-wfb.lovable.app/) · [Source data](https://github.com/Dreadaxe/oldhammer-rules-data)

V2 prices come from [Ravening Hordes](https://www.scribd.com/document/862548473/1987-Ravening-Hordes). Check the Goblin and Zombie fractions against a scan. V3 has separate columns for Points for Creatures and individual bestiary entries. Amber highlights discrepancies. For example, the Ogre costs 40 in the table and 38 in the bestiary. Zhu gives 38 on the V3 profile (Ld 7) and 37 on the original Zhu preset (Ld 5).

The gap is the bestiary price minus Zhu on the displayed profile, without equipment or upgrades. It does not isolate a rule’s cost. The tool leaves ambiguous inputs unpriced. Expand a row to see source pages, English Special Rules, variable profiles and any additional notes. ★ notes stay in local browser storage. Personal comparison stats reset on reload.

On HTTPS, the calculator checks seven public Markdown files at startup. An incomplete update or network failure leaves the bundled snapshot in place. Local HTML uses the snapshot. Rules text © Games Workshop. Non-commercial use only.

### Comparaison V3

Les deux colonnes V3 distinguent le tableau des coûts et la fiche du bestiaire. Les divergences apparaissent en orange. L’écart correspond au tarif du bestiaire moins le coût Zhu du profil affiché. Il ne chiffre pas à lui seul les règles spéciales. Les profils variables restent sans estimation automatique.

Déplie une ligne puis survole ou touche le bouton du texte anglais pour lire les règles. Les références renvoient à la transcription. Les règles personnelles ★ restent dans le navigateur et les profils de comparaison saisis sont temporaires. En ligne, les données sont vérifiées au chargement. Hors connexion, la version embarquée reste utilisable. Les fractions des gobelins et des zombies en V2 restent à vérifier.
