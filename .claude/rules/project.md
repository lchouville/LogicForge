# Règles du projet : techno, architecture, conventions

## Stack
- Rust + Bevy 0.19 (ECS), compilé en wasm32-unknown-unknown pour le web (`web/`).
- Build release wasm : voir `.github/workflows/deploy-web.yml` (génère `web/logicforge.js` / `.wasm`, gitignorés).
- Commandes : `cargo build`, `cargo test`, `cargo build --release --target wasm32-unknown-unknown`.

## Architecture
- Modules sous `src/` : `simulation/` (ECS logique/portes), `editor/` (outils d'édition, placement), `rendering/` (sprites, couleurs de signal).
- Graphify maintient un graphe de connaissance (`graphify-out/`) — voir CLAUDE.md pour les règles de lecture/mise à jour.

## Conventions spécifiques
- À définir (textes affichés à l'utilisateur, structure des dossiers, etc.).
