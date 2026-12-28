# Oldhammer · Point Value Calculator

[Français](#français) · Based on [primarchofistanbul’s wh2epvc](https://github.com/primarchofistanbul/wh2epvc).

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

## WFB3 · Comparison / Comparaison

[Points for Creatures, WFB3 via RulesPal](https://www.rulespal.com/warhammer-fantasy-battle-third-edition/rulebook) provides 83 numeric benchmarks. Demonic Servant is omitted because its value is unclear. Compare unequipped costs only. The reference selector never loads a stat line. Human, Elf and Ogre load Zhu profiles and select the corresponding benchmark. Custom uses a human base plus weighted differences, multiplied by a fixed factor (default ×1). Settings last until reload.

Le tableau reprend 83 valeurs numériques de la transcription du livre de règles. La valeur du Demonic Servant est illisible. La sélection change uniquement le coût de référence. Les boutons de profil chargent les caractéristiques de Zhu et sélectionnent le repère WFB3 correspondant. La ligne personnalisée utilise une base humaine et des écarts pondérés, puis un multiplicateur fixe (×1 par défaut). Le rechargement réinitialise ces réglages.
