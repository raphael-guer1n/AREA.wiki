<div align="center">
    <h1>AREA Project</h1>
    <h3>Accueil Wiki</h3>
</div>

## Pourquoi ce projet
- Plateforme d'automatisation inspirée de IFTTT/Zapier : une Action declenche automatiquement une REAction sur un autre service.
- Cible : une API REST en Go servie a une interface Web Next.js et une app mobile Flutter.
- Pour le contexte complet et la licence, voir `README.md` a la racine.

## Ce que vous trouverez ici
- Vision produit et architecture cible.
- Synthese des choix techniques et liens vers les POC.
- Ressources pratiques pour contribuer : code of conduct, licence, arborescence.

## Stack retenue (aperçu)
- Backend : Go pour la logique metier et l orchestration des AREAs.
- Web : Next.js pour une UI rapide, SEO-friendly et simple a deployer.
- Mobile : Flutter pour une experience multi-plateforme coherente.
- Donnees : PostgreSQL pour le schema relationnel principal (JSONB si besoin).
- Detail complet et justification : voir `technologies.md`.

## Organisation rapide du depot
- `README.md` : presentation generale du projet et objectifs.
- `POC/Backend`, `POC/Web`, `POC/Mobile`, `POC/DB` : notes de comparaison et exemples minimaux issus des POC.
- `CODE_OF_CONDUCT.md` et `LICENSE` : gouvernance et cadre legal.
