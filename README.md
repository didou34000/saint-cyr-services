# Site Saint-Cyr Services

Site vitrine statique : du HTML, du CSS et un petit fichier JavaScript. Aucune base de
données, aucune dépendance, aucun compte à créer. Il s'ouvre tel quel dans un navigateur
et s'héberge n'importe où.

## Points à finaliser

Le site est public à https://www.saint-cyr-services.fr/. Les informations déjà
transmises par l'entreprise ont été intégrées. Les points suivants restent à confirmer.

| Où | Quoi | Fichier |
|---|---|---|
| Mentions légales | **Médiateur de la consommation** pour les prestations hors ACCÈS SAP — le client doit y adhérer | `mentions-legales.html`, rubrique « Médiation de la consommation » |
| Contact | **Jours et horaires d'appel** — la fiche Google indique une fermeture à 19 h, le détail par jour reste à recopier | `index.html` (carte Téléphone) |

Le numéro **06 68 05 33 81** est utilisé partout, en lien cliquable (`tel:`) et en lien
WhatsApp (`wa.me/33668053381`). L’adresse, l’e-mail et le SIRET ont été repris des
informations et documents transmis par le client. La mention de franchise de TVA doit
être revue si sa situation fiscale change. Les mentions légales ne reproduisent plus
l’attestation d’assurance, dont la validité doit être suivie séparément.

## Crédit d'impôt et coopération ACCÈS SAP

Le site annonce **50 % de crédit d'impôt sur l'entretien** — en pastille dans le hero, en
section dédiée sur l'accueil, et sur la page « Entretien de jardin ».

Le client indique que le dispositif est porté dans le cadre d'une coopération avec
**ACCÈS SAP**, en mode prestataire. ACCÈS SAP communique la déclaration
**SAP532923984**. Le site le précise sur l'accueil et la page « Entretien de jardin ».
La création n'est pas présentée comme éligible.

Le statut, le périmètre des prestations couvertes et la formulation commerciale doivent
rester conformes aux documents fournis par ACCÈS SAP.

Ce qui est écrit sur le site, et qui est exact sous cette condition :

- 50 % des dépenses, en **crédit** d'impôt (donc versé même si le client n'est pas imposable)
- plafond spécifique aux petits travaux de jardinage : **5 000 € de dépenses par an et par
  foyer fiscal**, soit 2 500 € rendus
- base légale : article 199 sexdecies du CGI
- **seul l'entretien courant** y ouvre droit (tonte, taille de haies, débroussaillage,
  désherbage, ramassage de feuilles). La création — allées, plantation, terrasses — non.
  C'est pour ça que la mention n'apparaît que sur l'accueil et la page entretien, et sur
  aucune des cinq autres pages prestations.

Non mentionnée sur le site car elle demande une inscription séparée : l'**avance immédiate**
de l'URSSAF, qui permet au client de ne payer que 50 % sur le moment au lieu d'attendre la
déclaration. À ajouter si l'entreprise y adhère.

## Affirmations commerciales à faire valider

Le site s'engage sur quelques promesses courantes du métier. Elles sont plausibles mais
personne ne les a confirmées : à relire avec l'intéressé, ce sont des engagements
contractuels vis-à-vis d'un client.

- « Devis gratuit », « déplacement et chiffrage sans engagement » (hero, bandeau, contact)
- « Chantier laissé propre, déchets verts évacués » (hero)
- « Dates annoncées et tenues » (section Méthode)
- « On répond, et si on est sur un chantier, on rappelle en fin de journée » (contact)

Tout le reste du texte décrit le métier, les techniques et les matériaux : rien qui engage
l'entreprise sur un fait vérifiable.

## Structure

```
index.html                     page d'accueil (hero, prestations, réalisations,
                               coulisses, méthode, contact)
prestations/                   une page par prestation
  amenagement-mineral.html
  taille-topiaires.html
  gazon-pelouse.html
  plantation-massifs.html
  piscine-terrasses.html
  debroussaillage.html         sources : arrêté préfectoral DDTM34-2025-04-15800, Service-Public
  paysagiste-montpellier.html  création de jardin, renvoie vers les autres prestations
  entretien-jardin.html
mentions-legales.html
conseils/
  preparer-devis-entretien-jardin.html  guide pratique pour préparer une demande
robots.txt  sitemap.xml        référencement sur www.saint-cyr-services.fr
assets/css/style.css           toute la mise en forme, dans un seul fichier
assets/js/main.js              menu mobile, apparition au scroll, visionneuse photo
assets/img/                    photos converties en WebP, deux tailles
assets/favicon.svg
photos/                        photos d'origine — NE PAS METTRE EN LIGNE (13 Mo de sources)
```

## Les photos

Les 22 photos d'origine (`.jpeg`, 13 Mo) ont été converties en WebP en deux tailles :

- `nom.webp` — grand côté 1500 px, pour l'affichage en plein écran
- `nom-sm.webp` — grand côté 700 px, pour les vignettes

Total : 5,9 Mo au lieu de 13 Mo, et seules les vignettes visibles se chargent
(`loading="lazy"`). C'est ce qui fait qu'une page s'ouvre vite en 4G sur un chantier.

### Ajouter une photo

1. Déposer l'original dans `photos/`.
2. Le convertir (nécessite `cwebp`, installable avec `brew install webp`) :

```bash
cwebp -q 60 -m 6 -sharp_yuv -resize 1500 0 "photos/ma-photo.jpg" -o "assets/img/mon-slug.webp"
```

```bash
cwebp -q 58 -m 6 -sharp_yuv -resize 700 0 "photos/ma-photo.jpg" -o "assets/img/mon-slug-sm.webp"
```

(Pour une photo verticale, remplacer `-resize 1500 0` par `-resize 0 1500`.)

3. Copier un bloc `<button class="shot">` existant dans la galerie et remplacer le nom du
   fichier, le `data-caption`, et l'`alt` de l'image.

### Photos écartées

- **Les jardins de Versailles** (`WhatsApp Image 2026-08-11 at 16.01.55 (1).jpeg`) : ce n'est
  pas un chantier de l'entreprise, la publier laisserait croire le contraire. Elle reste
  dans `photos/`.
- Deux photos laissent voir un véhicule marqué **« Aqueduc Jardin »** : la remorque sur
  `palmiers-espace-commercial` et l'arrière du fourgon sur `chantier-taille-haie`. À arbitrer
  selon ce qu'est cette entreprise (ancien employeur, partenaire…).

## Après chaque modification du CSS ou du JS

```bash
python3 empreinte.py
```

Le script recalcule une empreinte du contenu de `style.css` et `main.js` et l'ajoute aux liens
de toutes les pages, y compris les conseils (`style.css?v=92cf1b4a`). Tant que le fichier ne bouge pas, l'empreinte ne bouge
pas et le navigateur garde sa version en cache. Dès qu'il change, l'URL change et le navigateur
recharge tout seul.

Sans ça, une correction de CSS peut rester invisible pendant une heure : le navigateur continue
de servir l'ancienne feuille depuis son cache, et on croit que le bug n'est pas corrigé.

## Voir le site en local

```bash
cd "/Users/dorian/Desktop/st cyr" && python3 -m http.server 5173
```

Puis ouvrir <http://localhost:5173>.

## Mettre en ligne

Hébergement sur **Vercel**, relié au dépôt GitHub : chaque push sur `main` republie le site.
La configuration (URLs propres et en-têtes de cache) est dans `vercel.json`. Changer
d'hébergeur impose de mettre à jour la rubrique « Hébergement » des mentions légales.

Ne pas oublier de renseigner le vrai nom de domaine dans les `canonical`, `og:image`,
`sitemap.xml` et `robots.txt`.

## L'identité

Elle vient des fichiers officiels de l'entreprise : `logo.png` et `favicon.png`. Les couleurs
du site ont été relevées au compte-gouttes dessus, rien n'est inventé.

| | Relevé sur le logo | Variable CSS |
|---|---|---|
| Lime de la feuille haute | `#8fbf1a` | `--vert` |
| Lime clair | `#b4dc3c` | `--vert-clair` |
| Vert forêt de la feuille basse | `#084020` | `--vert-deep` |
| Fond du favicon (sections sombres) | `#06301d` | `--ink-2` |
| Texte | `#10241a` | `--ink` |

Fichiers générés à partir des originaux (qui restent dans `photos/`) :

- `assets/logo-mark.webp` — la marque seule (le « S » feuille), utilisée dans l'en-tête et le pied de page
- `assets/logo.webp` — le lockup complet avec le texte, disponible pour les documents et impressions
- `assets/favicon-32.png`, `favicon-180.png` (icône iOS), `favicon-512.png`

Pour changer toute la palette, modifier le bloc `:root` en haut de `assets/css/style.css`.

## Les avis clients

Les avis affichés sur la page d'accueil sont **recopiés mot pour mot depuis la fiche Google
« SAINT CYR SERVICES »** : Damien Arnaud et Trésors de couture. Ce sont les extraits
recueillis lors de la création du site, et non un flux actualisé automatiquement.
Le lien de la fiche transmis par le client permet de consulter les avis actuels.
La note globale et le nombre total ne sont plus affichés pour éviter une information périmée.

Ne rien reformuler : ce sont les mots des clients. Pour en ajouter un, dupliquer le bloc
`<figure class="avis__carte">` dans `index.html` et recopier le texte tel quel.

La note globale n'est volontairement **pas** déclarée en `aggregateRating` dans les données
structurées : pour une entreprise locale, les avis sur sa propre entreprise ne sont
pas éligibles aux étoiles des résultats enrichis Google, même issus d'une plateforme tierce.

## À faire sur la fiche Google

`https://www.saint-cyr-services.fr/avis` redirige vers le formulaire d’avis Google (`vercel.json`).
C’est l’adresse à mettre dans les QR codes imprimés : si la fiche change, modifier seulement la redirection.

**Au 23 décembre 2026 :** Google (recherche et Maps, sans compte) n'affiche plus que la nouvelle
fiche « Saint-Cyr Services », identifiant `ChIJASuT0rGlAqcRARvQ3yIsCFY`, 1 avis. L'ancienne
n'apparaît plus, mais la réponse de Google sur le doublon reste à confirmer. Le lien du site
pointe vers la nouvelle fiche. Lien direct d'avis (QR code) :
https://search.google.com/local/writereview?placeid=ChIJASuT0rGlAqcRARvQ3yIsCFY

État précédent, au 8 octobre 2026 : récupération de l'ancienne fiche et traitement d'un doublon en
attente auprès de Google. Ne pas créer une autre fiche, supprimer la fiche historique
ou diffuser un QR code d'avis avant identification de la fiche à conserver. Les actions
suivantes s'appliqueront une fois l'accès rétabli.

Vérifier dans la fiche existante « SAINT CYR SERVICES » que le champ Site Web contient
`https://www.saint-cyr-services.fr/`. Ne pas créer une deuxième fiche. L'état actuel
des réglages n'a pas pu être vérifié dans l'administration Google lors de l'audit SEO.

Les horaires réels figurent sur la fiche (fermeture à 19 h). Ils n'ont pas été recopiés sur le
site faute de connaître le détail jour par jour.

## Référencement naturel

Le plan, les observations et les étapes nécessitant un accès Google figurent dans
[docs/seo-plan.md](docs/seo-plan.md). Les pages utilisent les URL canoniques sans
extension, des métadonnées uniques et une identité locale cohérente en JSON-LD.
Les dates du sitemap doivent refléter de vraies modifications des pages, pas chaque déploiement.

Contrôles reproductibles, sans installation de dépendances pour la partie statique :

```powershell
node scripts/check-seo.cjs
node scripts/check-seo.cjs --live
node scripts/check-seo.cjs --browser
node scripts/check-seo.cjs --browser --live
```

Les contrôles navigateur requièrent Playwright et Chrome (le runtime Codex inclut Playwright).
Avec `--browser --live`, ils portent sur le domaine public, pas seulement sur la copie locale.
Les captures de contrôle sont locales, dans `artifacts/`, et ne sont pas déployées.

## Choix techniques

- Un seul fichier CSS, variables en haut (`:root`) : changer la palette se fait en trois lignes.
- Aucune police externe : rien à télécharger, rien qui bloque l'affichage, aucun cookie.
- Aucun script tiers, aucun traceur → pas de bandeau cookies à afficher.
- Visionneuse photo native (`<dialog>`), utilisable au clavier (flèches, Échap) et au doigt
  (balayage).
- `prefers-reduced-motion` respecté : les animations s'effacent pour qui les a désactivées.
- Contrastes vérifiés : le plus faible est à 5,6:1, au-dessus du seuil WCAG AA (4,5:1).
