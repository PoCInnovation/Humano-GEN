# Humano-GEN — Plan d'implémentation (chaîne « monstres », d'après Pierre)

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Objectif :** de la fiche JSON au monstre `.glb` animé (marche en boucle, in-place) prêt pour Godot 4.6, 100 % local, avec reprise automatique.

**Architecture :** chaîne séquentielle à artefacts (chaque étape écrit un fichier, le chaînage saute les étapes déjà faites) : concepts → choix → tour vidéo → vues/argiles → Pixal3D → directeur → marche R-DMesh → boucle → export glTF morph targets → démo Godot. Un seul calcul GPU à la fois.

**Stack :** Python (venvs isolés), Qwen-Image-2.1 (GGUF Q8), Qwen3-VL-4B, Wan 2.2 I2V A14B Q4_K_M + LoRA Lightx2v + LoRA orbite (via serveur ComfyUI local), SDXL + ControlNet Canny, BiRefNet, Pixal3D multi-vues, R-DMesh (bf16, patché), Blender 5.x headless, ffmpeg, Godot 4.6.

**Spec :** `docs/superpowers/specs/2026-12-02-humano-gen-design.md` (le plan argumente depuis la spec ; les exécutants lisent les deux).

## Mapping notes de Pierre → tâches

| Étape de Pierre | Tâche(s) |
|---|---|
| 1. 3 images de face, meilleure choisie | 5, 6 |
| 2. Vidéo de tour | 7 |
| 3-4. Choix des 4 vues, redessin argile | 8, 9 |
| 5. Forme 3D + texture | 10 |
| 6. Directeur (membres, objets) | 11 |
| 7-8. Marche de profil, déformation sans squelette | 12, 13 |
| 9. Boucle, textures recopiées, export | 13, 14 |
| (transversal) | 1-4 (socle + install), 15 (orchestrateur), 16 (démo Godot), 17 (harnais) |

## Global Constraints

- 100 % local ; **un seul calcul GPU à la fois** ; aucune scène 3D ouverte pendant une fabrication.
- Matériel : plancher RTX 3080 **10 Go** / 32 Go RAM ; recommandé 24 Go / 128 Go. Ubuntu 24.04.
- Repère glTF : **Y-up, avant = +Z, gauche = +X** ; azimuts **0 = face, 90 = profil gauche, 180 = dos, 270 = profil droit** ; glTF (x,y,z) → Blender (x,−z,y).
- R-DMesh : maillage **≤ 8 192 sommets** (`geo_16k` = 16 000 faces) ; vidéo **fond noir**, **65** premières images, recadrée **256×256**, interpolée **16 → 32 img/s** ; **maillage pivoté** face caméra ; `bf16` ; `--num_hops 5 --alpha_hops 0.7 --num_traj 4096 --guidance_scale 1.5`.
- Argiles : gris recalé dans **[55, 215]**.
- Vues : **4 vues**, FOV **20°** (`0.3490658503988659` rad), distance `1.1 × 0.5 / tan(fov/2)`, convention `transforms.json` NeRF/Blender (Z-up monde, caméra −Z, +Y up), frame 0 = face canonique.
- Sortie : `final/<id>_marche.glb` (morph targets une par image, anim `marche` boucle **in-place**, ~16 000 triangles, couleur + normal 2048 px) + `final/<id>_marche.json` (`duree_s`, `vitesse_unites_par_s`, `direction_xy`, `ecart_avant_correction` < ~0.06).
- Fiche : `concept` en **phrases complètes** + cadrage imposé (vue de face stricte, membres séparés, une seule créature, fond gris uni sans ombre) ; `desc_courte` avec **nombres en toutes lettres**.
- Graines concepts par défaut : **31337, 31474, 31611**.
- **Ne pas réduire les réglages de qualité** (étapes Pixal3D/Qwen-Image/R-DMesh) pour gagner du temps.
- Journaux : une ligne par étape avec l'heure ; les intermédiaires sont conservés pour debug.
- Licences modèles : vérifier avant toute distribution (Qwen-Image-2.1 = Qwen Research License).

## Review Focus

1. **Fiche malformée** (nombre en chiffres, cadrage absent) → le validateur rejette avant tout calcul → test_fiche.
2. **Tour sans vue de dos** (Wan n'a pas bouclé) → détection + régénération automatique → test_tour.
3. **GPU déjà occupé** (autre calcul/scène 3D) → l'orchestrateur vérifie `nvidia-smi` avant de lancer, échec explicite sinon → test_etat.
4. **Jonction de boucle visible** → écart réparti sur le cycle, seuil ~0.06 de la taille du monstre → test_boucle.
5. **Texture cuite sombre / mal alignée** → contrôle `alignement médiane < 0.01` avant export final → étape 14 + test_export_meta.

---

### Task 1: Squelette du repo + schéma de fiche (TDD)

**Files:**
- Create: `pipeline/__init__.py`, `pipeline/fiche.py`, `bench/fiches/v3_gobelin.json`, `tests/test_fiche.py`

**Interfaces:**
- Produces: `charge_fiche(chemin: Path) -> Fiche` (dataclass : `id`, `concept`, `desc_courte`) ; `valide_fiche(f: Fiche) -> list[str]` (erreurs, vide = OK) ; `NOMBRES_LETTRES` regex détection `one|two|three|four|five|six|seven|eight|nine` dans `desc_courte`.

- [ ] **Step 1 : test défaillant** — `tests/test_fiche.py::test_rejette_fiche_invalide` (id ≠ nom de fichier, `concept` manquant, `desc_courte` sans nombre en lettres → 3 erreurs) et `test_accepte_fiche_exemple` (`v3_gobelin.json` → 0 erreur).
- [ ] **Step 2 : lancer** `pytest tests/test_fiche.py -v` → FAIL (module absent).
- [ ] **Step 3 : implémenter** `pipeline/fiche.py` : charger le JSON, vérifier id == nom de fichier, champs non vides, au moins un nombre en toutes lettres dans `desc_courte`.
- [ ] **Step 4 : lancer** `pytest tests/test_fiche.py -v` → PASS.
- [ ] **Step 5 : Commit** — `git add pipeline tests bench/fiches && git commit -m "feat: fiche schema + validateur"`.

### Task 2: Artefacts, garde GPU et journal (TDD)

**Files:**
- Create: `pipeline/etat.py`, `bench/fabrique_monstre.sh` (ébauche), `tests/test_etat.py`

**Interfaces:**
- Produces: `artefact_existe(job_dir: Path, etape: str) -> bool` (table nom d'étape → chemin d'artefact) ; `assert_gpu_libre(seuil_mo=2000) -> None` (lève `GpuOccupe` si `nvidia-smi` > seuil) ; `journal(job: Path).etape(nom: str, statut: str)` (ligne horodatée `bench/out/_fabrique_<id>.log`).

- [ ] **Step 1 : test défaillant** — `test_artefact_skip` (artefact présent → True), `test_gpu_occupe` (sortie `nvidia-smi` moquée à 5000 Mo → `GpuOccupe`), `test_journal_ligne_horodatee`.
- [ ] **Step 2 : lancer** → FAIL.
- [ ] **Step 3 : implémenter** (`subprocess.run` moqué dans les tests ; vraie commande en prod).
- [ ] **Step 4 : lancer** → PASS.
- [ ] **Step 5 : Commit** — `feat: etat/artefacts + garde GPU + journal`.

### Task 3: Installation (venvs isolés + modèles)

**Files:**
- Create: `install/install.sh`, `install/modeles.txt` (manifeste), `install/verifie_install.py`, `patches/` (report du `R-DMesh.patch`, sans les parties Windows-only)

**Interfaces:**
- Produces : venvs `.venv` (SDXL/rembg/outils, torch 2.5.1), `.venv-trellis2` (Qwen3-VL, BiRefNet GPU, CuMesh, torch 2.7.0), `.venv-pixal3d` (Pixal3D + client ComfyUI, torch 2.10.0, Python 3.13), `.venv-unimate` (R-DMesh, torch 2.5.1) ; `third_party/ComfyUI/`, `third_party/R-DMesh/` (patché), `models/` (poids).

- [ ] **Step 1 : écrire** `install.sh` (créer les 4 venvs + `pip install -r requirements/<venv>.txt` + cloner/patcher `third_party`) et `modeles.txt` (chaque modèle : URL HF, destination, taille attendue — Qwen-Image-2.1 GGUF Q8 + encodeur int8 ; Wan I2V A14B Q4_K_M high/low + TI2V 5B Q8 ; LoRA Lightx2v 4 pas high/low ; LoRA orbite `ostris/wan22_i2v_14b_orbit_shot_lora` ; umt5-xxl Q8 ; VAE Wan 2.1/2.2 ; Pixal3D `ckpts/*_mv` ; DINOv3 ViT-L/16 ; TRELLIS.2 shape encoder ; MoGe-2 ViT-L ; SDXL base + ControlNet Canny SDXL ; Qwen3-VL-4B-Instruct ; BiRefNet DIS5K ; R-DMesh ckpts). Téléchargements avec `HF_HUB_DISABLE_XET=1`.
- [ ] **Step 2 : lancer** `bash install/install.sh` sur la station → exit 0.
- [ ] **Step 3 : lancer** `python install/verifie_install.py` → exit 0 : chaque fichier de `modeles.txt` présent, taille conforme, `third_party/R-DMesh` patché (`git apply --check` inversé OK), 4 venvs importent torch.
- [ ] **Step 4 : Commit** — `build: install venvs + manifeste modèles + patchs`.

### Task 4: Smoke test Phase 0 (bench de chargement)

**Files:**
- Create: `install/smoke_modeles.py`, `bench/rapport_phase0.md`

- [ ] **Step 1 : écrire** `smoke_modeles.py` : charge chaque pile une fois (Qwen-Image → 1 image 512 px ; ComfyUI+Wan 14B → 1 clip 3 s 480p ; SDXL+ControlNet → 1 argile ; Pixal3D → 1 GLB sur vue d'exemple du repo ; Qwen3-VL → 1 réponse ; BiRefNet → 1 masque ; R-DMesh → 1 mini-run sur données du repo), relève VRAM pic (`torch.cuda.max_memory_reserved`) et durée.
- [ ] **Step 2 : lancer** `python install/smoke_modeles.py` → exit 0 ; vérifier aucun OOM.
- [ ] **Step 3 : rapport** `bench/rapport_phase0.md` : tableau VRAM/durée par pile + go/no-go (10 Go : débordements attendus sur Godzilla-like → documentés ; 24 Go : tout doit tenir).
- [ ] **Step 4 : Commit** — `bench: rapport phase 0`.

### Task 5: Concepts (Qwen-Image-2.1, étape 1 de Pierre)

**Files:**
- Create: `pipeline/concepts.py`, `tests/test_concepts.py`
- Test d'intégration (GPU) noté dans le fichier, pas dans pytest CI.

**Interfaces:**
- Consumes: `Fiche` (Task 1).
- Produces: `prompt_concept(f: Fiche) -> str` (concept + phrases de cadrage **verbatim** : « Rig-ready pose: every limb clearly separated from the body and from the others, with a visible gap... Plain uniform light grey studio background, no floor, no ground, no pedestal, no cast shadow, soft even studio lighting. ») ; `genere_concepts(f: Fiche, graines=(31337, 31474, 31611), sortie: Path) -> list[Path]` (3 `cand_<graine>.png` RGBA).

- [ ] **Step 1 : test défaillant** — `test_prompt_contient_cadrage` (les phrases clés exactes présentes) ; `test_trois_graines` (avec générateur moqué → 3 fichiers nommés `cand_31337.png` etc.).
- [ ] **Step 2 : FAIL → Step 3 : implémenter** (diffusers, GGUF Q8 + encodeur int8, fond transparent natif) **→ Step 4 : PASS.**
- [ ] **Step 5 : intégration GPU** — `python -m pipeline.concepts v3_gobelin` → 3 `cand_*.png` RGBA dans `bench/inputs/q21_v3_gobelin_nat/` (~4 min).
- [ ] **Step 6 : Commit** — `feat: étape concepts`.

### Task 6: Choix du concept (juge VLM, étape 1 de Pierre)

**Files:**
- Create: `pipeline/choix.py`, `tests/test_choix.py`

**Interfaces:**
- Consumes: `Fiche`, candidats (Task 5) ; VLM Qwen3-VL-4B (prompt système du juge : compter les parties, vérifier cadrage/pose).
- Produces: `choisis_concept(candidats: list[Path], f: Fiche, vlm) -> Choix(chemin: Path, nombres: dict[str, tuple[int, int]])` (ex æquo → candidat à la **silhouette la plus écartée** = plus grand rapport bbox/masque) ; sortie `choix.json` (avec champ `nombres` [compté, attendu]).

- [ ] **Step 1 : test défaillant** — `test_rejette_compte_faux` (VLM moqué : 6 pattes attendues, candidat A en compte 4, candidat B en compte 6 → B retenu) ; `test_exaequo_silhouette` (comptes identiques → bbox la plus large gagne).
- [ ] **Step 2 : FAIL → Step 3 : implémenter → Step 4 : PASS.**
- [ ] **Step 5 : intégration GPU** — `python -m pipeline.choix v3_gobelin` → `choix.json` avec `nombres` justes (~1 min).
- [ ] **Step 6 : Commit** — `feat: juge de concepts`.

### Task 7: Vidéo de tour (étape 2 de Pierre)

**Files:**
- Create: `pipeline/tour.py`, `tests/test_tour.py`

**Interfaces:**
- Consumes: concept retenu (Task 6) ; serveur ComfyUI local (Wan 2.2 I2V A14B Q4_K_M + LoRA Lightx2v 4 pas + LoRA orbite, déclencheur « orbit 360 » ; umt5-xxl Q8 ; VAE Wan 2.1).
- Produces: `genere_tour(image: Path, sortie: Path) -> Path` (clip orbital ~5 s) ; `extrait_frames(video: Path, pas=1) -> list[Path]` ; `a_vue_deos(frames, vlm) -> bool` ; réessaie avec une nouvelle graine si pas de dos (max 2), sinon `EchecTour`.

- [ ] **Step 1 : test défaillant** — `test_echec_si_pas_de_dos` (VLM moqué ne voit jamais de dos sur frames synthétiques → `EchecTour` après 2 régénérations).
- [ ] **Step 2 : FAIL → Step 3 : implémenter (client API ComfyUI, workflow JSON versionné) → Step 4 : PASS.**
- [ ] **Step 5 : intégration GPU** — `python -m pipeline.tour v3_gobelin` → vidéo + `frame_XXXX.png` ; le dos est visible (~4 min).
- [ ] **Step 6 : Commit** — `feat: vidéo de tour + contrôle du dos`.

### Task 8: Choix des 4 vues + `transforms.json` (étapes 3 de Pierre)

**Files:**
- Create: `pipeline/vues.py`, `tests/test_vues.py`

**Interfaces:**
- Consumes: frames du tour (Task 7).
- Produces: `choisis_vues(frames, vlm) -> list[Vue]` (face/profil gauche/dos/profil droit ; VLM sur 1 frame sur 2 + flux optique ; profils interpolés si doute) ; `construit_transforms(vues: list[Vue]) -> dict` (FOV 20°, distance `1.1×0.5/tan(fov/2)`, azimuts 0/90/180/270, frame 0 = face canonique, convention NeRF/Blender) ; écrit `views/<id>/{view00..03}.png` + `transforms.json`.

- [ ] **Step 1 : test défaillant** — `test_transforms_exact` (matrices attendues pour azimuts 0/90/180/270 : valeurs numériques exactes, caméra à `(0,-d,0)` pour frame 0) ; `test_quatre_vues` ; `test_vue0_face_canonique`.
- [ ] **Step 2 : FAIL → Step 3 : implémenter → Step 4 : PASS.**
- [ ] **Step 5 : intégration GPU** — `python -m pipeline.vues v3_gobelin` → 4 vues RGBA + `transforms.json` (~40 s).
- [ ] **Step 6 : Commit** — `feat: choix des vues + transforms.json`.

### Task 9: Argiles A2 (étape 4 de Pierre)

**Files:**
- Create: `pipeline/argile.py`, `tests/test_argile.py`

**Interfaces:**
- Consumes: 4 vues couleur (Task 8).
- Produces: `argile(vue: Path, sortie: Path) -> Path` (SDXL + ControlNet Canny, **gris recalé [55, 215]**, `views_argile/<id>/`) ; `verifie_gris(img) -> bool` (min ≥ 55, max ≤ 215, pic d'histogramme non écrasé).

- [ ] **Step 1 : test défaillant** — `test_gris_dans_plage` (image synthétique hors plage → False ; image recalée → True).
- [ ] **Step 2 : FAIL → Step 3 : implémenter (rembg/birefnet-dis pour le fond, canny + ControlNet, recalage) → Step 4 : PASS.**
- [ ] **Step 5 : intégration GPU** — `python -m pipeline.argile v3_gobelin` → 4 argiles ; `verifie_gris` True sur les 4.
- [ ] **Step 6 : Commit** — `feat: argiles A2`.

### Task 10: Pixal3D 3D + texture + simplification (étape 5 de Pierre)

**Files:**
- Create: `pipeline/reconstruis.py`, `tests/test_reconstruis.py`

**Interfaces:**
- Consumes: argiles + vues couleur + `transforms.json` (Tasks 8-9) ; Pixal3D `inference_mv.py` (`--low_vram`, poids `*_mv`), TRELLIS.2 shape encoder (texture sur maillage existant), CuMesh (`t2_simplify`).
- Produces: `fabrique_modele(id) -> tuple[Path, Path]` → `tex_p3d.glb` (texturé complet) et `geo_16k.glb` (**≤ 8 192 sommets**, 16 000 faces) ; `budget_faces(cible_sommets=8192) -> int` (faces cibles pour le simplify).

- [ ] **Step 1 : test défaillant** — `test_budget_faces` (8192 sommets → ~16 000 faces, formule exacte) ; `test_glb_conventions` (sur un GLB témoin : Y-up, avant +Z — bbox/parsing via trimesh).
- [ ] **Step 2 : FAIL → Step 3 : implémenter → Step 4 : PASS.**
- [ ] **Step 5 : intégration GPU** — `python -m pipeline.reconstruis v3_gobelin` → `tex_p3d.glb` + `geo_16k.glb` ; vérifier : sommets `geo_16k` ≤ 8192, ~16k faces, le dos est cohérent (rendu Blender headless → PNG à l'œil) (~16 min).
- [ ] **Step 6 : Commit** — `feat: Pixal3D multi-vues + simplify`.

### Task 11: Directeur (étape 6 de Pierre)

**Files:**
- Create: `pipeline/directeur.py`, `blender/bl_directeur.py` (rendus 4 vues à caméras connues), `tests/test_directeur.py`

**Interfaces:**
- Consumes: `tex_p3d.glb` (Task 10) ; VLM Qwen3-VL-4B.
- Produces: `rapport_directeur(id, vlm) -> Rapport(membres: list[Membre(nom, count)], objets: list[str], articulations: list[str])` → `directeur2/rapport.json|txt` ; `region3d(vue: int, bbox2d: tuple[float, float, float, float], camera: np.ndarray) -> np.ndarray` (« sculpture par cadres » : bbox 2D + matrice caméra → région 3D). **Le rapport décrit, il ne corrige jamais.**

- [ ] **Step 1 : test défaillant** — `test_region3d_synthese` (bbox + caméra canonique → région 3D exacte, valeurs numériques) ; `test_rapport_rejete_modele_fantome` (VLM moqué : membres déclarés ≠ visibles → le format de rapport reste descriptif, aucun champ « correction »).
- [ ] **Step 2 : FAIL → Step 3 : implémenter → Step 4 : PASS.**
- [ ] **Step 5 : intégration GPU** — `python -m pipeline.directeur v3_gobelin` → rapport dont les comptes correspondent à la fiche (~3 min).
- [ ] **Step 6 : Commit** — `feat: directeur + sculpture par cadres`.

### Task 12: Marche (étapes 7-8 de Pierre)

**Files:**
- Create: `pipeline/marche.py`, `blender/bl_depart_marche.py`, `tests/test_marche.py`

**Interfaces:**
- Consumes: `Rapport` (Task 11), `geo_16k.glb` (Task 10) ; LLM (allure avec **nombres exacts** de chaque partie), Wan (vidéo profil caméra fixe), BiRefNet GPU (masques), R-DMesh (patché, bf16).
- Produces: `allure_marche(rapport, llm) -> str` ; `prepare_rdmesh(video) -> Path` (fond noir, 65 premières images, carré 256×256 centré avec bandes noires, **16→32 img/s** via ffmpeg minterpolate) ; `controles(video, masques) -> ControleResult(pas_visibles: bool, dans_cadre: bool, face_cam: bool)` (2 graines, meilleure gardée) ; `pivoter_maillage(geo_16k, azimut) -> Path` (`geo_16k_profil.glb`) ; `rdmesh(mesh: Path, video: Path) -> Path` (`rdmesh_marche_trajs.npz`, réglages Global Constraints).

- [ ] **Step 1 : test défaillant** — `test_controles_rejettent_pas_invisibles` (frames synthétiques sans oscillation de bbox des membres → `pas_visibles=False`) ; `test_prepare_65_images_32fps` (mock ffmpeg → 65 images, métadonnées 32 fps).
- [ ] **Step 2 : FAIL → Step 3 : implémenter → Step 4 : PASS.**
- [ ] **Step 5 : intégration GPU** — `python -m pipeline.marche v3_gobelin` → `controle.json` OK, `rdmesh_marche_trajs.npz` + GIF ; **contrôle humain obligatoire sur le GIF** (toutes les parties restent visibles) (~8 min).
- [ ] **Step 6 : Commit** — `feat: marche pilotée par vidéo + R-DMesh`.

### Task 13: Boucle de marche (étape 9 de Pierre)

**Files:**
- Create: `pipeline/boucle.py`, `tests/test_boucle.py`

**Interfaces:**
- Consumes: `rdmesh_marche_trajs.npz` (Task 12).
- Produces: `boucle(trajs: np.ndarray) -> BoucleResult(trajs_boucle: np.ndarray, duree_s: float, vitesse_unites_par_s: float, direction_xy: tuple[float, float], ecart_avant_correction: float)` → `rdmesh_marche_boucle.npz|json`. Algo : avancée globale retirée (moyenne des trajectoires) ; cycle découpé au **creux de ressemblance** (frame i vs frame 0) ; **écart de jonction réparti** sur tout le cycle.

- [ ] **Step 1 : tests défaillants (numpy pur, sans GPU)** — `test_avancee_retiree` (trajs avec dérive linéaire → vitesse > 0 et trajs_boucle sans dérive) ; `test_jonction_repartie` (cycle synthétique avec écart 5 % → réparti, `ecart_avant_correction` rapporté) ; `test_decoupe_au_creux` (sinusoïde → coupure à l'argmin de distance à frame 0) ; `test_vitesse_coherente` (vitesse == dérive retirée / durée).
- [ ] **Step 2 : FAIL → Step 3 : implémenter (aucun corps du plan : l'algo ci-dessus détermine tout) → Step 4 : PASS.**
- [ ] **Step 5 : intégration** — `python -m pipeline.boucle v3_gobelin` → `ecart_avant_correction` < 0.06, `duree_s` 1.5-1.9 s attendu.
- [ ] **Step 6 : Commit** — `feat: boucle de marche in-place`.

### Task 14: Export moteur (étape 9 de Pierre)

**Files:**
- Create: `blender/bl_export_anim_glb.py`, `pipeline/export_meta.py`, `tests/test_export_meta.py`

**Interfaces:**
- Consumes: `tex_p3d.glb` + `BoucleResult` (Tasks 10, 13) ; Blender 5.x headless.
- Produces: `exporte(id) -> (final/<id>_marche.glb, final/<id>_marche.json)` — morph targets **une par image**, anim nommée `marche` boucle, monstre de face **posé au sol**, **cuisson** couleur + normal 2048 px depuis le modèle texturé complet (contrôle `alignement médiane < 0.01`, métallique neutralisé) ; meta JSON : `duree_s`, `vitesse_unites_par_s`, `direction_xy`.

- [ ] **Step 1 : test défaillant** — `test_meta_json` (champs exacts depuis un `BoucleResult` témoin) ; `test_anim_nomme_marche` (sur un GLB témoin généré, l'animation s'appelle `marche`, boucle, in-place : position racine constante).
- [ ] **Step 2 : FAIL → Step 3 : implémenter (Blender headless, chemins absolus) → Step 4 : PASS.**
- [ ] **Step 5 : intégration** — `python -m pipeline.export_meta v3_gobelin` → `final/v3_gobelin_marche.glb|json` ; vérifier : `gltf_validator` exit 0, ~16k tris, textures 2048, import Blender headless sans erreur (~1 min).
- [ ] **Step 6 : Commit** — `feat: export glb morph targets + cuisson`.

### Task 15: Orchestrateur complet avec reprise

**Files:**
- Modify: `bench/fabrique_monstre.sh` (ébauche Task 2), `pipeline/etat.py`
- Create: `pipeline/__main__.py`

**Interfaces:**
- Consumes: toutes les étapes (Tasks 5-14), `etat.py` (Task 2).
- Produces: `python -m pipeline <id>` (ou `bash bench/fabrique_monstre.sh <id>`) : enchaîne A→I, **saute toute étape dont l'artefact existe** (supprimer l'artefact = refaire l'étape), `assert_gpu_libre` avant chaque étape GPU, une ligne horizontale par étape avec heure, `ECHEC <étape> <raison>` + exit 1.

- [ ] **Step 1 : test défaillant** — `test_ordre_des_etapes` (liste attendue exacte) ; `test_skip_artefacts` (tous artefacts présents → aucune étape GPU appelée, mocks) ; `test_echec_explicite` (une étape lève → exit 1 avec message `ECHEC`).
- [ ] **Step 2 : FAIL → Step 3 : implémenter → Step 4 : PASS.**
- [ ] **Step 5 : intégration complète** — `python -m pipeline v3_gobelin` de zéro (~40 min) → `MONSTRE TERMINÉ` ; relancer immédiatement → toutes les étapes sautées (< 5 s), journal le prouve.
- [ ] **Step 6 : Commit** — `feat: orchestrateur avec reprise automatique`.

### Task 16: Démo Godot 4.6

**Files:**
- Create: `demo_godot/project.godot`, `demo_godot/scenes/arene.tscn`, `demo_godot/scripts/chargeur.gd`, `demo_godot/scripts/monstre.gd`, `demo_godot/scripts/file_generation.gd`, `demo_godot/tests/test_chargeur.gd`

**Interfaces:**
- Consumes: `final/<id>_marche.glb|json` (pool : tous les `<id>` générés) ; l'orchestrateur (Task 15) en sous-processus.
- Produces: scène arène : pool chargé au démarrage (spawn, `Idle` par défaut = `marche` figée ou micro-balancement, WASD = locomotion **à la vitesse du JSON**, `marche` jouée en boucle in-place, caméra suivi) ; bouton « générer un nouveau monstre » → lance l'orchestrateur en tâche de fond, affiche l'étape courante (parse du journal), ajoute le monstre à `done`, message d'erreur + relance à `failed`.

- [ ] **Step 1 : test défaillant (GDScript)** — `test_chargeur.gd` : parse d'un `<id>_marche.json` témoin → vitesse/direction exactes ; GLB témoin → animation `marche` existe et boucle.
- [ ] **Step 2 : FAIL → Step 3 : implémenter → Step 4 : `godot --headless --path demo_godot --script tests/test_chargeur.gd` → PASS.**
- [ ] **Step 5 : vérification d'import** — `godot --headless --path demo_godot --import` → exit 0, aucun warning d'import sur les GLB du pool.
- [ ] **Step 6 : checklist manuelle** (portée au verdict humain) : spawn, déplacement WASD fluide, `marche` boucle sans glissement au sol, file de fond visible.
- [ ] **Step 7 : Commit** — `feat: démo Godot (pool + file de génération)`.

### Task 17: Harnais de validation + acceptance

**Files:**
- Create: `bench/valide.py`, `bench/fiches/` (≥ 10 fiches documentées + graines : humanoïdes, araignée, loup, limace, perso avec objet tenu, 2-3 fiches limites), `bench/rapport_final.md`

**Interfaces:**
- Consumes: orchestrateur (Task 15), GLB/JSON finaux, GIFs.
- Produces: `valide.py` : lance le batch N ≥ 10, vérifie par monstre — import Godot headless sans warning ; ~16k tris (± tolérance) ; 1 matériau + 2 textures 2048 ; anim `marche` boucle in-place ; `ecart_avant_correction` < 0.06 ; comptes de parties du `choix.json` == fiche ; GIF fourni pour verdict humain ; écrit `rapport_final.md` (rubrique 0-2 par critère).

- [ ] **Step 1 : écrire les ≥ 10 fiches** (schema Task 1, nombres en toutes lettres, poses de référence conformes).
- [ ] **Step 2 : lancer le batch** `python bench/valide.py --batch` (plusieurs heures : ~40 min × N) → exit 0.
- [ ] **Step 3 : verdict humain sur les GIFs** (gate finale, cf. Global Constraints « verdict qualité appartient à l'humain »).
- [ ] **Step 4 : rapport final + Commit** — `test: harnais de validation + rapport acceptance`.

---

## Auto-revue (faite à l'écriture)

- **Couverture spec** : phases 0-6 du design doc → Tasks 3-4 (P0), 5-10 (P1), 11 (P2), 12-13 (P3), 14 (P4), 15-16 (P5), 17 (P6). Sections 8-9 (conventions, rôles) → Global Constraints + Interfaces. ✔
- **Cohérence de types** : `Fiche`, `Choix`, `Vue`, `Rapport`, `ControleResult`, `BoucleResult` définis une fois chacun (Tasks 1, 6, 8, 11, 12, 13) et consommés tels quels en aval. ✔
- **Proportion** : pas de corps de fonction imposé sauf algos non déterminés par signature+tests (boucle, sculpture par cadres — une ligne d'algo chacun). ✔
- **Review Focus** : chaque ligne a son test rattaché (Tasks 1, 7, 2, 13, 14). ✔
