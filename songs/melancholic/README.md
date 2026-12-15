# Melancholic

**76 BPM** · lofi · 14 pistas

| Pista | Nombre | Código |
|---|---|---|
| `d1` | Vinyl Crackle (with the gap) | `mask "<t!24 f!8 t!8>" $ s "noise*32" # gain 0.35 # hpf 1800 # lpf 9000 # crush 7 # pan (slow 7 sine)` |
| `d2` | Heartbeat | `s "bd ~ ~ ~" # gain 0.9 # room 0.5 # size 0.6` |
| `d3` | Memory Piano | `slow 4 $ n "<[c5 eb5 g5 ~ bb5 g5 eb5 d5 c5 ~ g4 bb4 c5 eb5 ~ g5 bb5 ~ g5 eb5 c5 ~ bb4 g4 ~ bb4 c5 eb5 g5 ~] [eb5 g5 ~ bb5 c6 ~ bb5 g5 eb5 ~ d5 eb5 ~ g5 bb5 ~ c6 ~ bb5 g5 ~ eb5 d5 c5 ~ bb4 ~] [c5 ~ ~ ~ eb5 ~ g5 ~ bb5 ~ ~ ~ g5 ~ eb5 ~ c5 ~ ~ ~ bb4 ~ c5 ~ d5 eb5 g5 ~ bb5 ~] [g4 bb4 c5 eb5 ~ g5 bb5 c6 ~ bb5 g5 ~ eb5 d5 c5 ~ bb4 g4 ~ ~ bb4 d5 eb5 ~ g5 ~ bb5 ~] [bb5 ~ g5 eb5 ~ c5 ~ bb4 g4 ~ bb4 c5 ~ d5 eb5 g5 ~ ~ g5 bb5 ~ c6 ~ bb5 g5 eb5 d5 ~] [c5 d5 eb5 ~ g5 ~ bb5 ~ c6 ~ bb5 g5 ~ eb5 d5 c5 ~ g4 bb4 c5 d5 eb5 ~ g5 ~ bb5 ~] [~ ~ c5 ~ ~ eb5 ~ g5 bb5 ~ g5 ~ eb5 ~ d5 c5 bb4 ~ ~ bb4 d5 eb5 g5 ~ ~ bb5 g5 ~] [g5 bb5 c6 ~ ~ c6 bb5 ~ g5 ~ eb5 d5 c5 ~ c5 d5 eb5 g5 ~ g5 eb5 d5 c5 ~ bb4 g4 ~ ~] [eb5 ~ g5 bb5 g5 eb5 ~ c5 bb4 g4 bb4 c5 ~ d5 eb5 g5 bb5 ~ g5 ~ eb5 d5 c5 ~ bb4 ~] [c5 ~ g5 ~ bb5 ~ g5 ~ eb5 ~ c5 ~ bb4 ~ g4 ~ c5 ~ eb5 ~ g5 ~ bb5 ~ g5 ~ eb5 ~ c5 ~]>" # s "electric_piano_1_fluid" # gain 0.75 # room 0.6 # size 0.8 # lpf 3200` |
| `d4` | Flute Counter | `slow 2 $ n "~ eb5 ~ g5 ~ bb5 ~ g5 ~ f5 ~ eb5 ~ d5 ~ c5" # s "vsco_flute" # gain 0.7 # room 0.55 # size 0.7` |
| `d5` | Strings Chords | `slow 4 $ n "c'min g'min f'min g'min" # s "vsco_violins_arco" # gain 0.6 # attack 0.3 # room 0.7 # size 0.9 # lpf 3000` |
| `d6` | Vibraphone Sparkle | `slow 2 $ n "g5 ~ ~ c6 ~ eb6 ~ ~ g5 ~ bb5 ~ ~ g5 ~ ~" # s "vibraphone_soft" # gain 0.65 # room 0.4 # delay 0.3 # delaytime 0.375 # delayfeedback 0.3` |
| `d7` | Cello Low | `slow 4 $ n "c4 ~ ~ ~ g3 ~ ~ ~ f3 ~ ~ ~ g3 ~ ~ ~" # s "vsco_cellos_arco" # gain 0.72 # room 0.6 # size 0.8 # lpf 2500` |
| `d8` | Choir Aah | `slow 4 $ n "c4 ~ g4 ~ f4 ~ g4 ~" # s "choir_aahs_fluid" # gain 0.55 # attack 0.5 # release 1.5 # room 0.75 # size 0.95 # lpf 2800` |
| `d9` | Harp Response | `slow 2 $ sometimesBy 0.3 (fast 2) $ n "<[~ ~ c4 ef4 g4 bf4 c5 ~] [~ ~ ~ bf4 ~ g4 ~ ef4] [~ ~ ~ ~ ~ ~ c5 ~] [~ c4 ef4 ~ ~ g4 bf4 ~] [~ ~ bf4 g4 ef4 c4 ~ ~] [~ ~ ~ ~ g4 bf4 ef5 g5] [~ ~ ~ d4 ~ f4 ~ bf4] [~ ef4 ~ ~ g4 ~ bf4 ~]>" # s "vsco_harp" # gain 0.7 # room 0.6 # size 0.85 # lpf 6000 # delay 0.25 # delaytime 0.375 # delayfeedback 0.3` |
| `d10` | d10 | `slow 4 $ n "<c4 g3 f3 g3>" # s "steinway_b" # gain 0.62 # attack 0.05 # release 4 # legato 2 # room 0.75 # size 0.95 # lpf 2600` |
| `d11` | d11 | `slow 2 $ n "c5 ~ eb5 ~ g5 ~ bb5 ~ ~ g5 eb5 ~ c5 ~ d5 ~" # s "salamander_grand" # gain 0.6 # room 0.6 # size 0.8 # lpf 3000` |
| `d12` | d12 | `slow 4 $ n "~ ~ g5 ~ ~ ~ bb5 ~ ~ c6 ~ ~ ~ bb5 g5 ~" # s "electric_piano_1_musyng" # gain 0.55 # room 0.5 # delay 0.25 # delaytime 0.375 # delayfeedback 0.25 # lpf 5000` |
| `d13` | Low Piano Bass | `slow 4 $ n "c3 ~ ~ ~ g2 ~ ~ ~ f2 ~ ~ ~ g2 ~ ~ ~" # s "steinway_b" # gain 0.58 # legato 2 # release 3 # room 0.7 # size 0.9 # lpf 1200` |
| `d14` | d14 | `loopAt 4 $ s "seashore_fluid" # gain 0.45 # lpf 2800 # room 0.6` |

Abre `song.tidal` en tu editor de TidalCycles, o abre la canción desde Tidal Studio (Mis proyectos → GitHub).
