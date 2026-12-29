# Oldhammer · Point Value Calculator

[Open calculator](https://dreadaxe.github.io/wh2epvc/) · [Benchmark](https://dreadaxe.github.io/wh2epvc/#benchmark) · [Français](#français) · Based on [primarchofistanbul’s wh2epvc](https://github.com/primarchofistanbul/wh2epvc).

Download `index.html` and open it in a browser. The calculator works offline. English is the default. Use the **EN / FR** selector to switch languages without changing stats, equipment or scoring mode. The browser remembers the choice when local storage is available.

Compare [Zhu’s Universal Points System](https://realmofzhu.blogspot.com/2011/11/oldhammer-universal-points-system.html) with the original WFB2 calculator. Both start from a 5-point human and add equipment after multiplying the profile cost. Selecting Human, Elf or Ogre clears equipment. Their unequipped costs are 5, 8 and 38 points respectively.

**Zhu UPS — Blog 2012 · errata Spreadsheet v001.** The calculator and Benchmark provisionally use cell P2 of the `profile value` sheet in `oldhammer-statcalc-v001.ods`. Below 11 the raw cost is unchanged. From 11, round up the raw cost before multiplication. The factor is 1.5 through 15.1 inclusive, then the ceiling of the raw cost divided by ten. P3 instead uses 10 and 16. The source chronology is unconfirmed. Original mode retains the original calculator’s gaps between bands and upward rounding above 10. Both accept zeros and stats over 10. Magic and hero status are excluded.

## Français

Le sélecteur **EN / FR** change la langue sans modifier le profil, l’équipement ni le mode de calcul. L’anglais est la langue par défaut. Le navigateur mémorise le choix si le stockage local est disponible.

Adaptation bilingue de [wh2epvc](https://github.com/primarchofistanbul/wh2epvc) de primarchofistanbul. Télécharger `index.html` et l’ouvrir dans un navigateur. Fonctionne hors ligne.

Le calculateur affiche simultanément le coût selon [Oldhammer: Universal Points System de Zhu](https://realmofzhu.blogspot.com/2011/11/oldhammer-universal-points-system.html) et le barème du calculateur WFB2 d’origine. Sélectionner le mode pour détailler le calcul. Les boutons Humain, Elfe et Ogre réinitialisent aussi l’équipement.

### Calcul

La référence est l’humain à 5 points. Les écarts pondérés des douze caractéristiques donnent le coût brut. **Zhu UPS — Blog 2012 · errata Spreadsheet v001.** Le calculateur et le Benchmark appliquent provisoirement la formule P2 de la feuille `profile value`. La cellule P3 utilise les seuils 10 et 16. La chronologie des sources reste à confirmer.

| Coût brut B | Coût Zhu avant équipement |
| --- | --- |
| B < 11 | B |
| 11 ≤ B ≤ 15,1 | ⌈B⌉ × 1,5 |
| B > 15,1 | ⌈B⌉ × ⌈B / 10⌉ |

Les crochets ⌈ ⌉ indiquent l’arrondi à l’entier supérieur. Le mode WFB2 reproduit les tranches du programme amont, y compris les intervalles non couverts et l’arrondi final au-dessus de 10. Les deux modes acceptent les valeurs nulles et les caractéristiques supérieures à 10.

Les 22 suppléments d’équipement viennent du calculateur WFB2 et s’ajoutent après multiplication. Les statuts héroïques et la magie ne sont pas chiffrés.

| Profil sans équipement | Brut | Zhu |
| --- | ---: | ---: |
| Humain | 5 | 5 |
| Elfe | 8 | 8 |
| Ogre | 18,5 | 38 |

## Benchmark · v0.5

[Open Benchmark](https://dreadaxe.github.io/wh2epvc/#benchmark) · [Oldhammer Rules Index](https://oldhammer-wfb.lovable.app/) · [Source data](https://github.com/Dreadaxe/oldhammer-rules-data)

V2 prices come from [Ravening Hordes](https://www.scribd.com/document/862548473/1987-Ravening-Hordes). Check the Goblin and Zombie fractions against a scan. V3 has separate columns for Points for Creatures and individual bestiary entries. Amber highlights discrepancies. For example, the Ogre costs 40 in the table and 38 in the bestiary. P2 gives 38 on both the V3 profile (Ld 7, raw 19) and the original Zhu preset (Ld 5, raw 18.5). The blog example gives 37 for the latter.

The gap is the bestiary price minus Zhu on the displayed profile, without equipment or upgrades. It does not isolate a rule’s cost. The tool leaves ambiguous inputs unpriced. Expand a row to see source pages, English Special Rules, variable profiles and any additional notes. ★ notes stay in local browser storage. Personal comparison stats reset on reload.

On HTTPS, the calculator checks seven public Markdown files at startup. An incomplete update or network failure leaves the bundled snapshot in place. Local HTML uses the snapshot. Rules text © Games Workshop. Non-commercial use only.

### Comparaison V3

Les deux colonnes V3 distinguent le tableau des coûts et la fiche du bestiaire. Les divergences apparaissent en orange. L’écart correspond au tarif du bestiaire moins le coût Zhu du profil affiché. Il ne chiffre pas à lui seul les règles spéciales. Les profils variables restent sans estimation automatique.

Déplie une ligne puis survole ou touche le bouton du texte anglais pour lire les règles. Les références renvoient à la transcription. Les règles personnelles ★ restent dans le navigateur et les profils de comparaison saisis sont temporaires. En ligne, les données sont vérifiées au chargement. Hors connexion, la version embarquée reste utilisable. Les fractions des gobelins et des zombies en V2 restent à vérifier.
