# ONYX

**Personnage de jeu vidéo — Blender → Unreal Engine 5.9.**

Le personnage de jeu vidéo de l'atelier Onyx : modélisé dans **Blender**, animé dans **Unreal Engine 5.9**. Ici : le code, les outils et les notes du chantier.

> « Né dans Blender. Animé dans Unreal. »

## Fiche technique

| Nº | Rubrique | Spécification |
|---|---|---|
| 01 | Modèle | Onyx — personnage de jeu vidéo, apparence verrouillée (référence canonique unique) |
| 02 | Hauteur | 2,5 T (T = hauteur de tête, sommet du crâne au menton) |
| 03 | Palette | Pelage — trio « Grège neutre » : lumière `#BEAEA6` · médian `#AD6A3D` (mohair cannelle miel clair) · ombre `#4C3F38` ; yeux brodés mats `#1C1B1A` ; nez `#8C5A3A` |
| 04 | Pelage | Mohair cannelle miel clair `#AD6A3D` — trio « Grège neutre » : lumière `#BEAEA6` · médian `#AD6A3D` · ombre `#4C3F38` |
| 05 | Groom | Blender, 236 579 brins en courbes, export Alembic → Unreal Hair Strands |
| 06 | Rig | Blender, squelette de 24 os, 34 actions |
| 07 | Visage | Matériau séparé, yeux brodés mats |
| 08 | Moteur | Unreal Engine 5.9 — animation temps réel, Lumen et Nanite ; rendu RTX série 50 et DLSS, en 4K |
| 09 | Identité | Une seule apparence, partout, toujours — vérifiée par la porte de fidélité avant chaque publication |
| 10 | Outils de ressemblance | DINOv3 (`facebook/dinov3-vits16-pretrain-lvd1689m`), SAM 3, BiRefNet |
| 11 | Atelier | À Montréal — une seule machine locale, RTX 5070 (12 Go), 64 Go de RAM |

## Pipeline

1. **Modélisation** — Blender : géométrie du maître v23, retopologie et UV figées, visage en matériau séparé.
2. **Groom** — Blender : 236 579 brins en courbes, exportés en Alembic.
3. **Rig** — Blender : un squelette de 24 os et 34 actions.
4. **Import** — Unreal Engine 5.9 : le corps en Skeletal Mesh ; le groom devient **Hair Strands**, le système de poil du moteur.
5. **Animation et rendu** — Unreal : animation en temps réel, Lumen et Nanite ; rendu NVIDIA RTX série 50 et DLSS, en 4K.

Avant de sortir, **chaque image passe la porte de fidélité** : couleurs comparées à la palette officielle en ΔE, proportions mesurées, ressemblance contrôlée par DINOv3 (`facebook/dinov3-vits16-pretrain-lvd1689m`).

## La stack de l'atelier

| Outil | Rôle |
|---|---|
| Unreal Engine 5.9 | Moteur du jeu — animation et rendu temps réel |
| Blender | Fabrication du modèle, du groom et du rig |
| FMOD | Audio interactif |
| Substance 3D Painter | Textures des surfaces |
| Quixel Megascans / Fab | Matières et props scannés |
| Git LFS | Contrôle de version du projet |
| Qwen-Image-2.1 | Images de référence du personnage |
| SeedVR2 7B | Masters image |
| SAM 3 | Segmentation |
| DINOv3 (`facebook/dinov3-vits16-pretrain-lvd1689m`) | Mesure de ressemblance à la porte de fidélité |
| BiRefNet | Détourage |

Tout tourne **en local**, à Montréal, sur une seule machine — une carte graphique **RTX 5070 (12 Go)** et 64 Go de RAM.

## Les dépôts de l'atelier

- **charte-graphique** — le système d'identité : charte, gabarits, marques.
- **documentation-atelier** — la documentation technique de l'atelier.
- **porte-fidelite** — la porte de fidélité : ΔE CIEDE2000, proportions, DINOv3 (`facebook/dinov3-vits16-pretrain-lvd1689m`), vérificateur de voix.
- **gabarits-porte-3d** — les gabarits de mesure de la porte qualité 3D.
- **file-gpu** — l'ordonnanceur GPU local (un seul travail à la fois, jamais d'interruption).
- **onyx-agent** — le code de l'accueil visiteur du site (Worker + widget) et sa persona publique.
- **kit-licence-apparition** — le kit de licence d'apparition du personnage (jamais le fichier maître).

## Me suivre

- Site : https://onyx-atelier.pages.dev/
- Instagram : @___iamonyx___
- GitHub : https://github.com/onyx-assistant
- Courriel public : iamonyx@muse.ai
