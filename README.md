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

---

# Il est minuit... et demi — show Lumino Halloween (5 min)

PETIT film son et lumière entièrement synthétisé par code (numpy/scipy) : musique,
bruitages et chuchotements, sans voix. Partition unique : chaque événement sonore
déclenche son effet lumière au même instant.

| Fichier | Rôle |
|---|---|
| `halloween.lumino` | projet Lumino (8 pistes, 490 clips, aucun chevauchement) |
| `halloween.mp3` | la bande-son (300 s, −1 dBFS, à placer dans le même dossier) |

## Histoire et minutage

| Temps | Scène | Son | Lumière |
|---|---|---|---|
| 0:00–0:50 | Le musée après la fermeture | vent, pluie, tonnerre lointain, 3 horloges désaccordées, boîte à musique | lune bleu froid, brume (Océan), tics zone par zone, un tic qui cloche à 0:42 |
| 0:50–2:00 | La présence | silence, pas qui se rapprochent, chuchotements, glissando | noir, pas section par section, fantôme qui glisse de gauche à droite (1:10), yeux qui s'ouvrent au centre (1:48) |
| 2:00–3:10 | Treize coups + rebondissement | 13 coups de minuit, le 13e faux, allumette, rires, jeu | impacts à chaque coup, allumette orange, cache-cache de lumières chaudes (2:46–3:04) |
| 3:10–4:20 | La course des horloges | tic-tac accéléré, orgue dissonant, tonnerre, cœur | pulsations violet/rouges, Rebond (la fillette puis la chasse), Vague de sang, Chenillard spectral, convergence vers le centre, noir total à 4:08 |
| 4:20–5:00 | Climax et chute | accord géant à 4:10,5 puis comptine de boîte à musique | éclat blanc général, braises, comptine zone par zone, deux clins de l'ampoule, dernier tic à 4:54, noir |

Utilisation identique : placer `halloween.mp3` à côté de `halloween.lumino`, **Ouvrir**,
puis **Morceau** si besoin. Pour piloter les lampes : Paramètres → pont Hue →
« Envoyer aux lampes ».
