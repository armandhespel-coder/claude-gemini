# Claude + Gemini : les 3 prompts

Claude ne sait pas faire d'images, ni regarder une vidéo, ni parler. Gemini, si.
On branche Gemini dans Claude Code avec un serveur MCP gratuit ([gemini-mcp](https://github.com/RLabs-Inc/gemini-mcp)), et Claude s'en sert tout seul.

## 1. La clé Gemini (gratuite pour commencer)

Va sur [Google AI Studio](https://aistudio.google.com/apikey), clique sur **Create API key**, copie-la.

> Les images et la voix peuvent être facturées sur le palier payant de Google si tu en fais beaucoup. Surveille ta conso dans AI Studio.

## 2. La commande d'installation

Dans ton terminal (remplace `TA_CLE` par ta clé) :

```bash
claude mcp add gemini -s user -- env GEMINI_API_KEY=TA_CLE npx -y @rlabs-inc/gemini-mcp
```

Relance Claude Code, tape `/mcp` : tu dois voir **gemini** connecté.

## 3. Les 3 prompts

### Prompt 1 : les images

```
Utilise Gemini (gemini-generate-image) pour me faire 4 visuels différents de : [ton idée].
Format 9:16, style : [ton style, ex. photo réaliste, lumière douce, couleurs de ma marque].
Montre-les-moi, dis-moi lequel est le plus fort et pourquoi, puis propose une version améliorée de celui-là.
```

### Prompt 2 : comprendre pourquoi une vidéo a cartonné

```
Avec Gemini (gemini-youtube), regarde cette vidéo en entier : [lien YouTube].
Dis-moi pourquoi elle a fait autant de vues : le hook des 3 premières secondes, la structure,
les moments où elle relance l'attention, le rythme.
Ensuite écris-moi un script de 45 secondes sur [mon sujet] qui reprend la même mécanique, sans copier le texte.
```

### Prompt 3 : la voix off

```
Écris un script de voix off de 30 secondes sur [ton sujet], phrases courtes, ton naturel.
Puis fais-le lire par Gemini (gemini-speak) en français, avec une voix posée
(liste les voix avec gemini-list-voices si besoin), et donne-moi le fichier audio.
```

---

Par [Armand Hespel](https://www.instagram.com/hespel_armand/) · tu veux monter tes vidéos avec l'IA ? [Monteur IA](https://monteur-ia.aptibots.com)
