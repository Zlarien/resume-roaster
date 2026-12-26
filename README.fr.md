# Resume Roaster

Déposez un CV (PDF, DOCX ou TXT) : un modèle de langage le critique sans ménagement et donne trois conseils concrets, en français.

![Resume Roaster en mode démo : le bouton d'envoi, le message qui dit que l'API est indisponible, et la critique d'exemple](docs/screenshot.png)

[English version](README.md) · [API et mise en ligne](docs/deploy.md)

## Essayer

```bash
git clone https://github.com/Zlarien/resume-roaster.git
cd resume-roaster && npm install
npm start
```

Ouvrez `http://localhost:7860`. Sans clé, la page montre une critique d'exemple marquée `[Mode démo]` : le fichier n'est pas analysé.

Pour une vraie analyse, donnez une clé Groq avant `npm start`.

Linux, macOS :

```bash
export LLM_PROVIDER=groq GROQ_API_KEY=votre_cle
```

Windows PowerShell :

```powershell
$env:LLM_PROVIDER="groq"; $env:GROQ_API_KEY="votre_cle"
```

## Comment ça marche

[server.js](server.js) reçoit le fichier, en extrait le texte, garde les 12 000 premiers caractères et les envoie au modèle choisi : Groq, OpenAI ou Hugging Face. [index.html](index.html) affiche la réponse, ou la critique d'exemple si le serveur répond par une erreur.

## Limites

- Aucun test automatique ; `npm run check` ne vérifie que la syntaxe de `server.js`.
- Groq (`openai/gpt-oss-120b`) et OpenAI (`gpt-6-luna`) n'ont pas été essayés avec une vraie clé.
- Hugging Face : l'adresse appelée ne répondait plus en décembre 2026.
- Avec une clé, le texte du CV part chez le fournisseur choisi.
- Un PDF scanné est refusé (pas de lecture d'image). Taille maximale : 6 Mo.

## Contexte

Projet personnel, écrit en mars et avril 2026. Un agent de code a été utilisé (voir les coauteurs des commits).
