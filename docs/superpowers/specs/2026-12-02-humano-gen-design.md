# Humano-GEN — Document de conception

- **Statut** : Draft — à valider par l'équipe
- **Date** : 2026-12-02
- **Branche** : `ali/conception`
- **Portée** : conception uniquement (pas de plan d'implémentation)

## 1. Intention et pourquoi

Transformer une **description texte** en **personnage 3D bipède** (monstre ou PNJ), **texturé, animé et optimisé**, directement intégrable dans un moteur de jeu. Objectif : des PNJ/monstres **uniques générés pour chaque partie**, avec une **démo jouable sous Godot**, le tout **100 % local**.

Le « pourquoi » : aujourd'hui, produire un personnage 3D prêt pour le jeu demande des heures d'artiste. On veut une chaîne locale qui produit un asset **réellement généré** (pas assemblé), **prêt à l'emploi** (riggé + animé), en ~30-45 min par personnage.

## 2. Objectifs

- Entrée : un prompt texte (+ seed) décrivant un bipède.
- Sortie : un `.glb` (glTF 2.0) **skinné**, avec clips **Idle** et **Walk**, matériau PBR unique et texture atlas optimisée.
- **Drop-in** : s'importe dans **Godot** sans retouche (critère dur) ; Unity/Unreal visés via la conformité glTF standard (non validés dans le PoC).
- **100 % local** : tous les poids auto-hébergés, aucune API externe sur les données.
- Démo Godot : pool de monstres pré-générés + génération à la demande en tâche de fond.

## 3. Non-objectifs

- Réalité augmentée (abandonnée).
- Génération temps réel (l'ordre de grandeur reste la dizaine de minutes par personnage).
- Humanoïdes photoréalistes / visages AAA.
- Interface web complète (la démo est Godot + orchestrateur CLI).
- Support natif des quadrupèdes (cible = bipède).
- Support garanti des morphologies très exotiques (bras multiples, proportions non humanoïdes).

## 4. Anti-objectifs (échec même si « ça marche »)

- Un asset pré-fait réassemblé au lieu d'être généré par la chaîne.
- Un GLB statique ou non animé (non conforme à « prêt à l'emploi »).
- Une dépendance à un service propriétaire externe.
- Un résultat qui ne s'importe pas proprement dans Godot.

## 5. Contraintes

- **Matériel** : station RTX 4090 **24 Go** + **128 Go** RAM + 2 To NVMe, Ubuntu 24.04, driver NVIDIA, CUDA 12.x, PyTorch.
- **Séquentiel obligatoire** : chaque étape sature la VRAM → orchestrateur avec chargement/déchargement de modèles.
- **Licences** : Qwen-Image-2.1 est sous *Qwen Research License* (pas Apache) — à vérifier pour un usage produit ; prévoir une variante de remplacement si besoin.
- **Poses caméra** : Pixal3D multi-vues exige des poses exactes (`transforms.json`).

## 6. Décisions arrêtées

| Sujet | Décision |
|---|---|
| Rig | Template bipède (Rigify) + fitting guidé par SAM 3 ; **fallback UniRig** pour morphologies exotiques |
| Démo | **Pool pré-généré** + file de génération en tâche de fond |
| Station | **RTX 4090 24 Go + 128 Go RAM + 2 To NVMe** ; upgrade 48 Go seulement si la Phase 0 échoue |
| Détourage | **RGBA natif** de Qwen-Image-2.1 (SAM 3 réservé aux parties/tracking) |
| Orchestration | Orchestrateur **Python** unique (queue + model manager), étapes séquentielles |
| Export | glTF 2.0 binaire (`.glb`), squelette + skin + clips |

## 6bis. Périmètre retenu (à confirmer par l'équipe)

- **Morphologies** : exigence dure = **bipède humanoïde standard**. Les chaînes secondaires (queue, ailes) sont un **best-effort** via le fallback UniRig ; les bras supplémentaires et proportions très non humaines ne sont pas garantis.
- **Moteurs** : **Godot = critère dur** (démo + acceptance). Unity/Unreal visés via la conformité glTF standard, **non validés** dans le PoC.
- **Démo jouable** : personnage contrôlé — spawn dans une arène, `Idle` par défaut, locomotion joueur (WASD) avec clips **in-place** + caméra ; root motion optionnel.

## 7. Architecture — pipeline

| Étape | Opération | Modèle / outil | Sortie |
|---|---|---|---|
| A | 3 images de face RGBA, meilleure choisie | Qwen-Image-2.1 (INT8) + Qwen3-VL | image RGBA retenue |
| B | Turntable vidéo à **orbite 360° contrôlée** (caméra tous les 90°) | Wan 2.2 (5B / 14B FP8) + LoRA orbite | vidéo orbitale |
| C | Extraction 4 vues 0/90/180/270 + poses | code | 4 vues RGBA + `transforms.json` |
| D | Reconstruction 3D (forme + texture PBR) | Pixal3D multi-vues (`--low_vram`) | GLB statique PBR |
| E | Segmentation membres + objets tenus | Qwen3-VL + SAM 3 (texte + tracking) | masques de parties |
| F | Auto-rig + skinning | Rigify template bipède + fitting ; fallback UniRig | squelette + poids |
| G | Marche de profil → motion (Walk) | Wan + SAM 3 tracking → R-DMesh | séquence 4D / motion |
| H | Idle procédural + retarget/bake Idle & Walk | Blender + code | clips d'animation |
| I | Optimisation (decimate, LOD, atlas, 1 matériau) | code + Blender | GLB optimisé |
| J | Démo Godot | Godot 4 | scène jouable |

**Idle** : animation procédurale courte (respiration/léger balancement) bakée sur le rig — choix par défaut du builder ; une variante générée pourra être ajoutée ensuite.

**Contrat de sortie (glTF)** : binaire `.glb`, Y-up, mètres, forward −Z ; un mesh skinné principal ; un matériau PBR + atlas (≤ 4096 px) ; squelette en convention humanoïde (pour retarget) ; clips `Idle` et `Walk` bouclés, **in-place** (locomotion pilotée par le code moteur, root motion optionnel), échantillonnés à 30 fps ; LOD0 cible ~15-40k tris (valeurs ajustables par le builder), LOD1/LOD2 optionnels.

**Temps cible** : ~30-45 min par personnage sur 24 Go, avec swap de modèles.

## 8. Composants logiciels

- **Orchestrateur** : file de jobs, model manager (load/unload), reprise sur erreur, journalisation.
- **Modules d'étape** A→I : un module par étape, interfaces de fichiers (images, vidéos, `transforms.json`, GLB, masques).
- **Optimiseur / exporteur** : décimation, LOD, atlas, validation glTF.
- **Démo Godot** : saisie de prompt, pool pré-généré, file de génération, scène jouable.
- **Stockage** : répertoire par personnage (prompt, seed, intermédiaires, `.glb` final).

## 8bis. Contrat d'intégration démo ↔ orchestrateur

- **Même machine** : Godot et l'orchestrateur tournent sur la station GPU.
- **File locale** : un service (socket TCP/HTTP local ou file-surveillance) expose `submit(prompt)`, `status(job_id)`, `get_asset(job_id)`.
- **États** : `queued` → `running` (étape courante + progression) → `done` | `failed`.
- **Temps long** : la démo ne bloque pas ; elle affiche la progression et charge le `.glb` à `done`.
- **Échec** : message d'erreur + relance possible ; les intermédiaires sont conservés pour debug.

## 9. Milestones et critères de validation

| Phase | Contenu | Critère de sortie |
|---|---|---|
| **0 — Bench** (1-2 sem) | Installation ; **figer dépôts/versions exacts de chaque modèle + fallback documenté** ; benchmark VRAM/temps sur 3 prompts | Rapport chiffré ; go/no-go 24 Go |
| **1 — Chaîne statique** | Orchestrateur + A→D | GLB texturé s'ouvre dans Godot/Blender, dos cohérent |
| **2 — SAM 3** | Étape E | Masques propres sur ≥ 5 personnages |
| **3 — Rig + anim** | F→H | GLB skinné, Idle+Walk jouent dans Godot sans distorsion |
| **4 — Optimisation** | I | Polycount cible, 1 matériau, import sans warning |
| **5 — Démo Godot** | J + UI + pool + file | Démo jouable de bout en bout |
| **6 — Polish** | Benchmarks qualité, docs, licences | Rapport final |

## 9bis. Harnais de validation

- **Jeu fixe** : N ≥ 10 prompts + seeds documentés (bipèdes variés), rejoués à chaque phase.
- **Rubrique** (0-2 par critère) : import Godot sans warning ; clips Idle/Walk fonctionnels ; polycount et 1 matériau ; cohérence des vues (dont le dos) ; absence de distorsion ; qualité texture.
- **Gates** : un critère bloquant non satisfait = phase non validée ; le jeu de prompts et la rubrique évoluent en Phase 6.

## 10. Risques et mitigations

| Risque | Mitigation |
|---|---|
| Auto-rig sur monstres stylisés | Rig template prioritaire ; UniRig en secours ; gate de validation en Phase 3 |
| Retarget 2D→3D de la marche | R-DMesh + SAM 3 tracking ; text-to-motion en secours |
| Poses caméra Pixal3D inexactes | Turntable à orbite LoRA contrôlée → `transforms.json` exact |
| Mix « argile forme / couleur texture » | Expérimenter le conditionnement Pixal3D par étage (shape sur clay, tex sur couleur) |
| VRAM 24 Go insuffisante | Quantization (INT8/FP8/GGUF) + swap ; bench Phase 0 tranche |
| Licences | Vérification Phase 6 ; variante Apache de remplacement |
| Fidélité export glTF (skin/clips) | Validation Godot+Blender à chaque phase |

## 11. Laissé au builder (à trancher pendant l'implémentation)

- Algorithme exact de fitting du squelette template (heuristique géométrique vs apprise) et convention de nommage des os.
- Stratégie précise de retarget R-DMesh → rig (bake direct vs retarget sur clips).
- Paramètres Pixal3D : résolution, `--low_vram`, mix clay/couleur.
- Cibles finales : polycount/LOD, taille d'atlas, fps et durées Idle/Walk.
- Politique de licences et modèle de remplacement si nécessaire.

## 12. Critères d'acceptation

Générer N ≥ 10 monstres uniques, chacun produisant un `.glb` qui :

1. s'importe dans Godot sans warning ;
2. possède un squelette et les clips Idle + Walk fonctionnels ;
3. respecte le budget de polycount et un matériau unique ;
4. provient réellement de la chaîne texte→3D (aucun asset pré-fait).
