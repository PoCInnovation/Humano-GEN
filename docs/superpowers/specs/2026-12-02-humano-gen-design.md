# Humano-GEN — Document de conception

- **Statut** : Draft v2 — à valider par l'équipe
- **Date** : 2026-12-02
- **Branche** : `ali/conception`
- **Note** : la v2 intègre les leçons de la référence [`IAPipeline3DLOCALV3`](https://github.com/divisio74/IAPipeline3DLOCALV3) — pipeline complète **déjà validée sur une RTX 3080 10 Go, ~40 min/monstre**. Les points encore ouverts sont marqués **[à confirmer]**.
- **Portée** : conception uniquement (pas de plan d'implémentation).

## 0. Ce qui change par rapport à la v1

La référence prouve des choix différents de nos suppositions initiales :

| Sujet | v1 (supposé) | v2 (aligné sur la référence validée) |
|---|---|---|
| Animation | Squelette + auto-rig (Rigify/UniRig) | **Sans squelette** : déformation de sommets (R-DMesh) → **morph targets glTF** ; le rig a été essayé puis écarté |
| Matériel | RTX 4090 24 Go + 128 Go RAM | **Plancher réel 10 Go / 32 Go RAM** (RTX 3080) ; 24 Go = confort |
| SAM 3 | Pièce centrale du détourage/segmentation | **Non utilisé** : détourage par **BiRefNet**, membres par le **directeur VLM** |
| Vidéo | Optionnel | **Élément central** de la cohérence multi-vues (Wan 2.2 + LoRA orbite) |
| 3D | Pixal3D direct | **Argile A2** (ControlNet Canny) **puis** Pixal3D multi-vues à caméras connues |
| Sortie | GLB riggé idle+walk | **GLB morph targets**, marche en boucle **in-place** (~16k tris) + JSON vitesse |

## 1. Intention et pourquoi

Transformer une **description texte** en **monstre 3D texturé et animé**, **prêt pour un moteur de jeu**, sans intervention humaine, sur **une seule carte graphique grand public**. Objectif : des monstres/PNJ **uniques générés pour chaque partie**, avec une **démo jouable sous Godot**, le tout **100 % local**.

Pourquoi : produire un personnage de jeu demande des heures d'artiste ; on veut une chaîne locale qui livre un asset **réellement généré**, en ~40 min.

## 2. Objectifs (POC)

- **Entrée** : une fiche JSON (`id`, `concept` en phrases complètes, `desc_courte` avec le **nombre de chaque partie en toutes lettres**) + graines.
- **Sortie** : `<id>_marche.glb` (morph targets) avec l'animation `marche` **en boucle et in-place**, ~16 000 triangles, couleur + normal map 2048 px ; plus `<id>_marche.json` (durée du cycle, vitesse, direction) — **le jeu déplace le monstre à cette vitesse**.
- **Drop-in Godot 4.6** : importer le `.glb`, jouer `marche` en boucle.
- **100 % local**, une carte grand public, un seul calcul GPU à la fois.
- **Démo Godot** : pool pré-généré + génération en tâche de fond.

## 3. Non-objectifs (POC)

- Réalité augmentée (abandonnée).
- Génération temps réel (~40 min par monstre).
- **Autres animations que la marche** (idle, attaque, mort) → **roadmap**.
- **Rig/squelette** pour le POC → **roadmap** (test MoCapAnything V2 en cours dans la référence).
- Support garanti des **morphologies non-bipèdes très complexes** (membres hors du commun) : best-effort, limite connue.
- Support garanti Unity/Unreal (POC = Godot 4.6).

## 4. Anti-objectifs (échec même si « ça marche »)

- Un asset pré-fait réassemblé au lieu d'être généré par la chaîne.
- Un GLB non animé.
- Une dépendance à un service propriétaire externe.
- Un résultat qui ne s'importe pas proprement dans Godot.

## 5. Contraintes

- **Matériel plancher prouvé** : RTX 3080 **10 Go** + **32 Go** RAM + ~120 Go de disque, ~40 min/monstre. **Recommandé** : 24 Go + 128 Go pour la marge (le débordement en VRAM partagée ralentit jusqu'à ×7).
- **Un seul calcul GPU à la fois** ; ne **jamais** lancer une scène 3D (Godot/Blender interactif) pendant une fabrication.
- **Environnements Python isolés** par modèle (versions de torch différentes).
- **RAM** : le serveur ComfyUI monte à ~24 Go pendant le chargement de Wan 14B.
- **Licences** des modèles tiers : à vérifier avant distribution (Qwen-Image-2.1 = *Qwen Research License*, etc.).
- Référence tournée sous **Windows + Git Bash** ; à adapter pour Linux.

## 6. Décisions arrêtées (alignées sur la référence)

| Sujet | Décision |
|---|---|
| Entrée | **Fiche JSON** : la qualité dépend surtout d'elle (phrases complètes, nombres en toutes lettres) |
| Concepts | **Qwen-Image-2.1** (GGUF Q8) ; juge **Qwen3-VL-4B** (vérifie nombres, cadrage, pose ; ex æquo → silhouette la plus écartée) |
| Vidéo de tour | **Wan 2.2 I2V A14B Q4_K_M** + LoRA **Lightx2v 4 pas** + LoRA **orbite** (déclencheur « orbit 360 ») |
| Vues 3D | **4 vues** choisies (VLM + flux optique + profils interpolés), **caméras connues** (azimut 0/90/180/270) |
| Argile | **ControlNet Canny SDXL**, gris recalé dans [55, 215] — rend le relief lisible |
| 3D | **Pixal3D multi-vues** (forme depuis argiles) **puis texture** depuis les vues couleur |
| Détourage | **BiRefNet** (GPU/CPU). **SAM 3 non requis** (optionnel) |
| Directeur | **Qwen3-VL-4B** → rapport membres/objets/articulations ; **« le modèle 3D fait foi »** (il décrit, il ne corrige pas) |
| Animation | LLM (allure adaptée au corps) → vidéo Wan de profil → masques BiRefNet → **R-DMesh bf16** (déformation de sommets, **sans squelette**) → boucle |
| Export | glTF **morph targets** (une cible/image), marche **in-place**, ~16k tris, couleur + normal 2048, + JSON vitesse |
| Orchestration | **Fiche JSON + chaîne de scripts** avec **reprise automatique** ; venvs isolés |
| Station | Plancher **10 Go** prouvé ; **24 Go recommandé** |

**Pose de référence obligatoire** (dans le `concept`) : membres **séparés du corps par un vide visible** (A-pose, pattes en étoile), une seule créature, fond gris uni sans sol ni ombre — sinon la 3D soude les bras au tronc et l'animation crée des « membranes ».

## 7. Architecture — pipeline

| Étape | Opération | Modèle / outil | Sortie |
|---|---|---|---|
| A | 3 concepts de face (3 graines) | Qwen-Image-2.1 | `cand_*.png` |
| B | Choix du concept | Qwen3-VL-4B | `choix.json` |
| C | Vidéo de tour 360° | Wan 2.2 14B + Lightx2v + LoRA orbite | vidéo orbitale |
| D | Choix des 4 vues + argiles | VLM + flux optique ; ControlNet Canny SDXL | 4 vues argile + couleur + caméras |
| E | Forme 3D + texture | Pixal3D multi-vues | `tex_p3d.glb`, `geo_16k.glb` |
| F | Directeur : membres/objets/articulations | Qwen3-VL-4B | `directeur2/rapport.txt` |
| G | Marche : allure → vidéo profil → masques → R-DMesh | LLM + Wan + BiRefNet + R-DMesh | `rdmesh_marche_trajs.npz` |
| H | Boucle + vitesse | code (numpy) | `*_boucle.npz` + JSON |
| I | Export moteur (morph targets + cuisson) | Blender 5.1 | `final/<id>_marche.glb` |
| J | Démo Godot | Godot 4.6 | scène jouable |

**Durées mesurées** (RTX 3080, ~40 min) : concepts 4 min · choix 1 min · tour 4 min · vues 40 s · argiles+Pixal3D 16 min · directeur 3 min · marche 8 min · boucle+export 1 min.

## 8. Conventions à respecter

- **Repère glTF** : Y vers le haut, **avant = +Z**, **gauche = +X**. Blender importe en Z-up : glTF (x, y, z) → Blender (x, −z, y).
- **Azimut caméra** : 0 = face, 90 = profil gauche, 180 = dos, 270 = profil droit.
- **R-DMesh** : maillage ≤ 8 192 sommets (`geo_16k` = 16k faces ≈ 7 500 verts) ; vidéo sur **fond noir**, 65 premières images, recadrée **256×256**, interpolée **16 → 32 img/s** ; **maillage pivoté** face caméra ; `bf16`, `--num_hops 5 --alpha_hops 0.7 --num_traj 4096 --guidance_scale 1.5` ; créature sombre éclaircie au gamma.
- **In-place** : l'avancée est retirée de l'animation ; la vitesse est donnée au jeu via le JSON.

## 9. Rôles (architecture cognitive)

- **Cerveau** (LLM) : écrit la fiche, les consignes (allure de marche adaptée au corps).
- **Yeux** (VLM Qwen3-VL-4B) : choisit concepts/vues, rédige le rapport des membres.
- **Mains** (code) : rendus, mesures, géométrie, assemblage, export.
- **Mémoire** (fiche + rapport) : suit le monstre d'étape en étape.
- **Principe** : le modèle 3D fait foi ; on évite les boucles « générer → contrôler → régénérer » coûteuses.

## 10. Contrat de sortie (POC)

- `.glb` glTF avec **morph targets** (une cible par image) et animation `marche` **en boucle, in-place**.
- ~16 000 triangles, texture couleur + normal map 2048 px cuites.
- `.json` compagnon : `duree_s`, `vitesse_unites_par_s`, `direction_xy`.
- Import direct dans **Godot 4.6** ; le jeu déplace le perso à la vitesse du JSON.

## 11. Milestones et critères de validation

| Phase | Contenu | Critère de sortie |
|---|---|---|
| **0 — Bench** | Installation (venvs isolés), téléchargement modèles, benchmark VRAM/temps sur 3 fiches | Rapport chiffré ; go/no-go matériel |
| **1 — Chaîne statique** | A→E : concepts → tour → vues → argiles → Pixal3D | GLB texturé cohérent (dont le dos) |
| **2 — Directeur** | F : rapport membres/objets | Rapport exploitable sur ≥ 5 monstres |
| **3 — Marche** | G→H : allure → vidéo → R-DMesh → boucle | GIF/marche lisible et bouclée |
| **4 — Export** | I : morph targets + cuisson | `.glb` joue `marche` dans Godot 4.6 |
| **5 — Démo Godot** | J + pool + file de fond | Démo jouable de bout en bout |
| **6 — Polish** | Benchmarks qualité, docs, licences | Rapport final |

## 12. Risques et mitigations (issus de la référence)

| Risque | Mitigation |
|---|---|
| Créatures non-bipèdes à membres hors du commun (point faible de l'animation) | Limiter la complexité à Slenderman/araignée ; profil + `geo_16k` pivoté ; éviter les corps trop fournis |
| Parties cachées qui disparaissent de profil (Wan) | Contrôles automatiques + re-graine ; verdict humain sur le GIF |
| Débordement VRAM partagée (×7 plus lent) | Un seul calcul GPU ; fermer scènes 3D/overlays ; 24 Go recommandé |
| Concepts au mauvais nombre de parties | `desc_courte` avec nombres en toutes lettres ; juge VLM ; autres graines |
| Jonction de boucle visible | Découpe au creux de ressemblance ; écart de 2-6 % réparti |
| Texture sombre/incorrecte | Neutraliser le métallique ; vérifier l'alignement de cuisson ; relancer |
| Rig/squelette non disponible (POC) | Assumé : morph targets pour le POC ; squelette = roadmap (MoCapAnything V2) |
| Licences | Vérification en Phase 6 ; variantes de remplacement |

## 13. Laissé au builder

- Figer les **versions/commits** exacts des modèles et dépôts tiers (+ patchs R-DMesh) en Phase 0.
- Adapter la chaîne **Windows/Git Bash → Linux** (Blender 5.1, ffmpeg, chemins absolus).
- Réglages Pixal3D (résolution, `--low_vram`, étapes) : ne pas réduire pour gagner du temps (le détail se perd).
- Contrat exact de la démo Godot : version moteur, mode de locomotion, format d'échange avec l'orchestrateur.
- Politique de licences et modèles de remplacement.

## 14. Critères d'acceptation

Générer N ≥ 10 monstres uniques, chacun produisant un `.glb` qui :

1. s'importe dans **Godot 4.6** sans warning ;
2. joue l'animation `marche` **en boucle, in-place** ;
3. respecte le budget (~16k tris, une texture couleur + normal 2048) ;
4. provient réellement de la chaîne texte→3D (aucun asset pré-fait) ;
5. garde toutes ses parties pendant toute la marche (vérifié au GIF, verdict humain).

## 15. Référence et essais écartés

**Référence** : `IAPipeline3DLOCALV3` (RTX 3080 10 Go, ~40 min/monstre), validée sur humanoïde, araignée, loup, limace, Godzilla, objet tenu ; export testé dans Godot 4.6.

**Essais écartés à ne pas refaire sans raison nouvelle** :
- Générer chaque vue séparément (vues contradictoires) ;
- TRELLIS.2 multi-vues ;
- Hunyuan3D (licence, moins de détail) ;
- Rig + animation de squelette classique (Puppeteer, MoCapAnything, UniMate) — **au profit de R-DMesh par sommets** (le squelette reste une piste roadmap) ;
- Marche filmée de face (pas timides) ;
- Orbite caméra pendant l'action (R-DMesh déforme au-delà de 90°) ;
- Moins d'étapes de calcul pour gagner du temps (perte de détail pour 2-3 min).

**Rôles des modèles** : LLM (cerveau) · Qwen3-VL-4B (yeux) · code (mains) · fiche/rapport (mémoire).
