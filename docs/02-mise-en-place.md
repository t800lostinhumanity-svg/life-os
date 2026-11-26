# Mise en place (environ 1 heure)

## 1. Les outils
- L'application **Claude** (sur téléphone pour le vocal, sur ordinateur pour le travail long).
- Un espace **Notion** (gratuit suffit).
- Dans Claude, connectez les connecteurs **Notion** et **Google Calendar** (et Gmail, Drive si utile).

## 2. Le portrait (20 minutes, en vocal)
Ouvrez une conversation et donnez à Claude le questionnaire [`prompts/00-portrait.md`](../prompts/00-portrait.md). Répondez librement, à l'oral, un bloc à la fois. Claude range vos réponses.

## 3. Le QG dans Notion
Demandez à Claude de créer la structure décrite dans [`notion/structure.md`](../notion/structure.md) : la page QG, le Profil, la Vision, la Feuille de route, et les bases Journal, Projets, Finances, Opportunités, Veille.

## 4. Le manuel de l'agent
Copiez [`prompts/01-manuel-agent.md`](../prompts/01-manuel-agent.md) dans une page Notion « Manuel de l'agent », puis demandez à Claude de le compléter avec votre portrait et les liens de vos pages et bases.

## 5. Les rendez-vous automatiques
Créez des **tâches programmées** (claude.ai) avec les prompts de [`prompts/`](../prompts/) :

| Tâche | Quand | Prompt |
|---|---|---|
| Briefing du matin | jours de semaine, avant votre journée | `02-briefing-matin.md` |
| Revue de la semaine | dimanche fin d'après-midi | `03-revue-hebdo.md` |
| Veille | une fois par semaine | `04-veille.md` |
| Radar opportunités | une fois par semaine | `05-radar-opportunites.md` |

**Important :** chaque tâche programmée doit avoir les connecteurs **Notion** et **Google Calendar** activés dans ses réglages. Sans eux, elle ne peut ni lire votre QG ni écrire dans le journal. Activez les notifications pour les recevoir sur votre téléphone.

## 6. Le rythme
- **Chaque matin** : lire le briefing (2 minutes).
- **Chaque dimanche** : répondre aux 3 questions de la revue, en vocal.
- **Chaque mois** : mettre à jour les chiffres (finances, indicateurs).
- **Chaque trimestre** : revoir la feuille de route avec l'agent.
