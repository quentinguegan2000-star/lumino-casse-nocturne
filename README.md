# Casse Nocturne — show Lumino synchronisé

Morceau électro-cinématique sombre (ré mineur, 96 BPM, 1:30) et show lumière Philips Hue
générés par analyse audio (librosa) : chaque effet correspond à un élément entendu
(basse, accords, notes mélodiques, grosse caisse, clap, montées, ruptures).

## Contenu

| Fichier | Rôle |
|---|---|
| `Casse_Nocturne.lumino` | projet Lumino (8 pistes : zones 1–7 du ruban, gauche = graves → droite = aigus ; piste 8 = ampoule basse) |
| `Casse_Nocturne.mp3` | le morceau (à placer dans le même dossier que le `.lumino`) |
| `render_sim.png` | simulation du rendu « pistes × temps » (contrôle visuel) |

## Utilisation dans Lumino

1. Placer `Casse_Nocturne.mp3` dans le **même dossier** que `Casse_Nocturne.lumino`.
2. Ouvrir le projet avec **« Ouvrir »**.
3. Si le morceau n'est pas retrouvé, le choisir avec **« Morceau »**.

## Structure musicale et lumière

| Partie | Temps | Lumière |
|---|---|---|
| Intro | 0:00–0:10 | Nappe centrale discrète (Océan), ampoule = battement de cœur |
| Tension | 0:10–0:30 | Accords répartis sur le ruban, scintillements charleston (zones 2 et 6), éclat blanc d'entrée |
| Montée | 0:30–0:40 | Chenillard doré ascendant, culminant sur le drop |
| Drop 1 | 0:40–0:55 | Tout le ruban dans les couleurs d'accords, clap au centre, impacts grosse caisse sur l'ampoule |
| Rupture | 0:55–1:05 | Quasi noir : lueur océan au centre + pouls ampoule |
| Drop 2 | 1:05–1:20 | Dégradés spatiaux dérivants entre accords, arpèges suraigus à droite |
| Outro | 1:20–1:30 | Extinction bord → centre, boom final blanc → noir à 1:26 |

Une couleur fixe par note de la gamme (roue chromatique ancrée : ré = rouge).
Aucun effet Strobe ; flashes ≤ 3,3/s. 584 clips, aucun chevauchement par piste.
