# Mon assistant : droit, concours, business

Une équipe d'agents Claude qui partage une mémoire (le dossier `suivi/`) :

- **prof-droit** : cours, fiches, corrections, droit en profondeur
- **prepa-concours** : planning, annales, entraînements chronométrés, oral
- **business-mjpm-assurance** : trouver et lancer le business (MJPM, assurance ou autre)
- **carriere** : CV, LinkedIn, réseau, préparation d'entretiens
- **candidatures** : trouve des offres, prépare CV et lettre ciblés, envoie après ton accord, suit et relance

## Commandes

| Commande | Ce qu'elle fait |
|---|---|
| `/lecon` | Leçon de droit du jour : le prochain thème du programme, ou une révision prévue |
| `/lecon assurance-vie` | Leçon sur un thème ou une matière au choix |
| `/semaine` | Planning de la semaine |
| `/revision responsabilité civile` | Cours puis questions sur un thème |
| `/quiz contrat d'assurance 15` | Quiz noté, une question à la fois |
| `/concours` | Point sur la préparation, ou un entraînement |
| `/business` | Fait avancer le projet business |
| `/candidatures` | Offres, dossiers, envois (après ton « oui, envoie »), relances |
| `/bilan` | Bilan de la semaine, enregistré dans le journal |

Tu peux aussi parler normalement : « explique-moi la curatelle renforcée »,
« corrige mon cas pratique », « combien gagne un MJPM libéral ? ».

## Utilisation

Les agents et les commandes ne se chargent que si Claude est **ouvert dans ce
dossier**. La mémoire (`suivi/`) n'est gardée que si elle est enregistrée.

**Le plus simple (ordinateur et téléphone) : mettre ce dossier dans son propre
repo GitHub privé**, par exemple `mon-assistant` :

1. Sur GitHub, crée un repo **privé** `mon-assistant` (vide).
2. Copie dedans le contenu de ce dossier (`CLAUDE.md`, `.claude/`, `suivi/`, `README.md`).
3. **Téléphone** : app Claude → Code → nouvelle session sur `mon-assistant`.
   À la fin d'une séance, dis « enregistre et pousse le suivi » pour que la
   mémoire soit sauvegardée.
4. **Ordinateur** : `git clone` du repo, puis `claude` dans le dossier (ou
   ouvre le dossier dans Claude Cowork). Fais `git pull` avant de commencer
   pour récupérer ce que tu as fait sur le téléphone.

En attendant, sur l'ordinateur : `cd mon-assistant && claude` depuis ce repo
fonctionne déjà.

## Personnaliser

- Ton profil et les règles : `CLAUDE.md`
- Un agent : `.claude/agents/<nom>.md`
- Une commande : `.claude/commands/<nom>.md`
- Tes concours, objectifs et projet : `suivi/`
