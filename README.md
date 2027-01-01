<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
  <img alt="AirPress" src="assets/logo-light.svg" width="260">
</picture>

<h1>Plugins et thèmes</h1>

<p>Le catalogue officiel d'AirPress, construit et signé.</p>

<p><img alt="plugins 10" src="https://img.shields.io/badge/plugins-10-4d7c0f?style=flat-square&labelColor=111111"> <img alt="thèmes 4" src="https://img.shields.io/badge/th%C3%A8mes-4-4d7c0f?style=flat-square&labelColor=111111"> <img alt="signature Ed25519" src="https://img.shields.io/badge/signature-Ed25519-4d7c0f?style=flat-square&labelColor=111111"></p>

<p><a href="https://airpress.io/fr/"><b>Site</b></a> &nbsp;·&nbsp; <a href="https://github.com/airpress-io/airpress"><b>AirPress</b></a> &nbsp;·&nbsp; <a href="https://airpress.io/fr/plugins"><b>Plugins</b></a> &nbsp;·&nbsp; <a href="https://airpress.io/fr/themes"><b>Thèmes</b></a></p>

</div>

## Installation

Dans l'administration de votre site : **Plugins** ou **Thèmes**, onglet **Catalogue**.

À la main : téléchargez un `.zip` ci-dessous, puis **Installer un ZIP** dans le même écran.

## Plugins

| Nom | Description | Version | Archive |
|---|---|---|---|
| **[Assistant IA](plugins/ai-assistant)** | Traduit le site, rédige des brouillons de pages, d'articles et d'e-mails, complète le référencement. Avec votre propre clé. | 1.0.1 | [zip](plugins/ai-assistant/latest/ai-assistant.zip) |
| **[Barre d'annonce](plugins/announcement-bar)** | Affiche un message en bas du site et compte les clics. Plugin d'exemple : il montre un réglage, une route, un hook, un bloc, une page d'administration et un outil MCP. | 1.0.1 | [zip](plugins/announcement-bar/latest/announcement-bar.zip) |
| **[Blocs supplémentaires](plugins/blocks-plus)** | Quatre blocs de plus dans l'éditeur : onglets, compte à rebours, frise chronologique et tableau comparatif. | 1.1.0 | [zip](plugins/blocks-plus/latest/blocks-plus.zip) |
| **[Bulle de questions](plugins/chatbot)** | Une bulle en bas du site qui répond aux questions fréquentes, avec vos propres réponses. Sans IA, sans service extérieur. | 1.0.0 | [zip](plugins/chatbot/latest/chatbot.zip) |
| **[Mode maintenance](plugins/maintenance)** | Affiche une page d'attente pendant des travaux. Vous continuez à voir le site, et les moteurs de recherche savent que c'est temporaire. | 1.0.1 | [zip](plugins/maintenance/latest/maintenance.zip) |
| **[Newsletter](plugins/newsletter)** | Inscriptions depuis le site, rédaction dans l'éditeur d'e-mails et envoi à chaque abonné dans sa langue, avec lien de désabonnement. | 1.2.0 | [zip](plugins/newsletter/latest/newsletter.zip) |
| **[Notifications (Slack, Discord, Zapier…)](plugins/webhooks)** | Prévient un autre service quand un message arrive, qu'un contenu est publié ou que quelqu'un s'abonne. | 1.0.1 | [zip](plugins/webhooks/latest/webhooks.zip) |
| **[Redirections](plugins/redirects)** | Envoie les anciennes adresses vers les nouvelles, crée la redirection quand vous changez l'adresse d'une page publiée, et liste les liens cassés que vos visiteurs ont suivis. | 1.0.1 | [zip](plugins/redirects/latest/redirects.zip) |
| **[Rendez-vous et Google](plugins/google-services)** | Prise de rendez-vous en ligne, avec ou sans Google Agenda, et suivi du site dans Google Search Console. | 1.2.1 | [zip](plugins/google-services/latest/google-services.zip) |
| **[Statistiques et vérifications](plugins/head-tags)** | Plausible, Umami ou Matomo sans cookies, et les balises de vérification de Google, Bing et Pinterest. | 1.0.1 | [zip](plugins/head-tags/latest/head-tags.zip) |

## Thèmes

| Aperçu | Nom | Description | Version | Archive |
|---|---|---|---|---|
| <a href="themes/default"><img alt="Aperçu de AirPress" src="themes/default/apercu.svg" width="200"></a> | **[AirPress](themes/default)** | Le thème de base : net, contrasté, vert signature. Polices du système, aucun chargement externe. | 2.0.0 | [zip](themes/default/latest/default.zip) |
| <a href="themes/gazette"><img alt="Aperçu de Gazette" src="themes/gazette/apercu.svg" width="200"></a> | **[Gazette](themes/gazette)** | Esprit presse : colonne étroite, titres à empattements, lecture avant tout. Pour un blog ou un magazine. | 1.0.0 | [zip](themes/gazette/latest/gazette.zip) |
| <a href="themes/sable"><img alt="Aperçu de Sable" src="themes/sable/apercu.svg" width="200"></a> | **[Sable](themes/sable)** | Palette chaude et titres à empattements, pour l'artisanat, le soin, l'accueil. | 2.0.0 | [zip](themes/sable/latest/sable.zip) |
| <a href="themes/studio"><img alt="Aperçu de Studio" src="themes/studio/apercu.svg" width="200"></a> | **[Studio](themes/studio)** | Titres massifs, en-tête flottant et boutons ronds. Pour une agence, un produit, un portfolio. | 1.0.0 | [zip](themes/studio/latest/studio.zip) |

## Ce dépôt

```text
plugins/<nom>/latest/      la version actuelle, toujours à la même adresse
plugins/<nom>/<version>/   chaque version : archive et fiche signée
themes/<nom>/…             la même chose pour les thèmes
index.json                 la liste des versions, lue par airpress.io
```

Chaque fichier est accompagné d'une fiche `.json` signée (Ed25519) qui contient sa taille et son empreinte SHA-512. Votre site les vérifie avant toute mise à jour : un fichier modifié est refusé.

---

<div align="center">
  <sub>AirPress est édité par D2R Solutions · <a href="https://airpress.io/fr/">airpress.io</a> · <a href="https://airpress.io/fr/contact">Contact</a> · <a href="https://airpress.io/fr/mentions-legales">Mentions légales</a></sub>
</div>
