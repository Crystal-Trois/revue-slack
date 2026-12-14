[English](README.md)

# Revue Slack

Un plugin Claude Code qui suit un espace Slack (communauté, club, réseau) à votre place. Chaque matin, Claude lit les nouveaux messages et les fils réactivés, ne garde que ce qui croise vos projets, et le dépose dans une page privée sur claude.ai :

- on vous mentionne ou on vous répond ;
- une question où vous êtes l'expert, une démo demandée, un appel à intervenants ;
- un membre dont le besoin croise votre activité (contact à créer) ;
- une visio, une rencontre dans votre ville ;
- un outil ou une ressource utile.

Pour chaque sujet, vous cliquez « Utile » ou « Pas pour moi », avec une note si vous voulez. La revue lit vos choix au passage suivant et ajuste son tri.

Claude ne fait que **lire** Slack : il ne poste rien, ne réagit à rien. Quand une réponse serait utile, il la suggère, et c'est vous qui la faites.

Une réalisation de [Crystal Trois](https://crystal-trois.com), société d'accompagnement à la transformation IA orientée fonds, dirigeants et comex.

Nos autres réalisations :

- [Ideat-IA](https://ideat-ia.com) : aide à la décision par un collège d'experts tenus par plusieurs IA
- [Partie Adverse](https://partie-adverse.com) : préparation d'une issue amiable à un litige par des IA qui confrontent les deux camps
- [Accessibility Sentinel](https://accessibility-sentinel.com) : recherche et audit en accessibilité numérique (RGAA et WCAG)
- [Tradeshow Video Player](https://video-player.crystal-trois.com) : lecteur vidéo autonome pour salons, musées et halls d'accueil
- [Listen AI Pro](https://listen-ai-pro.com) : transcription de réunions avec l'IA de votre choix

## Ce qu'il faut

- L'app **Claude desktop** (onglet Code) ou Claude Code, avec un abonnement claude.ai.
- Le **connecteur Slack** de claude.ai connecté à l'espace à suivre : sur claude.ai, Paramètres > Connecteurs > Slack.

## Installation

Dans un terminal (ou depuis une session Claude Code) :

```bash
claude plugin marketplace add Crystal-Trois/revue-slack
```

```bash
claude plugin install revue-slack@revue-slack
```

Ouvrez ensuite une nouvelle session dans l'onglet Code et écrivez :

> Installe la revue Slack

Claude vous pose quelques questions (la langue, français ou anglais, vos projets, ce qui vous intéresse, l'heure de la revue), puis crée :

- votre profil dans `~/.revue-slack/<espace>/` (`INTERETS.md` et `config.json`), sur votre machine uniquement ;
- votre page de revue sur claude.ai, privée ;
- la tâche planifiée qui fait la revue chaque matin.

Il propose ensuite un premier passage tout de suite.

## Au quotidien

- Les tâches planifiées tournent quand l'app Claude est ouverte. Si elle est fermée à l'heure prévue, la revue part au prochain lancement.
- Pour changer vos centres d'intérêt, modifiez `~/.revue-slack/<espace>/INTERETS.md` ou demandez-le à Claude (« ajoute tel projet à ma revue Slack »).
- Un jour sans rien pour vous donne une page vide : c'est normal, le tri privilégie la qualité.
- Sur un compte Slack gratuit, l'historique est limité à 90 jours.

## Mises à jour

```bash
claude plugin marketplace update revue-slack
```

```bash
claude plugin update revue-slack@revue-slack
```

Vos données (`~/.revue-slack/`) et votre page ne sont pas touchées.

## Vie privée

Le plugin ne contient aucune donnée personnelle. Votre profil reste sur votre ordinateur, les sujets retenus sont stockés dans la base de votre page claude.ai, visible de vous seul tant que vous ne la partagez pas. Les emails et téléphones des membres ne sont jamais recopiés.

## Licence

[MIT](LICENSE)
