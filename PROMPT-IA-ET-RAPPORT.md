# Rapport de correction - Web defectueux

## Prompt IA utilisée

```
Utilisez le chat AI de Cursor pour identifier et corriger les bogues de mise en page.

Transformez-le en un composant réutilisable (par exemple, Card(title, price, features)).

Collez le code mis à jour dans un nouveau fichier et testez-le.

Soumettez le code avant et après, ainsi que la prompt IA utilisée.
```

---

## Bogues identifiés et corrigés

### Bogues HTML

| Ligne | Avant (incorrect) | Après (corrigé) |
|-------|-------------------|-----------------|
| 1 | `<! DOCTYPE html>` | `<!DOCTYPE html>` |
| 3 | `<tête>` | `<head>` |
| 49 | `<h2>Plan de base<h2>` | `<h2>Plan de base</h2>` |
| 54 | `li<li>Basic Support</li>` | `<li>Basic Support</li>` |
| 56 | `</ ul>` | `</ul>` |
| 48 | `class="pricing"` (CSS utilise `.prix`) | Harmonisation des classes |

### Bogues CSS (propriétés en français/incorrectes)

| Avant | Après |
|-------|-------|
| `Couleur de fond` | `background-color` |
| `Box-shdow` | `box-shadow` |
| `Rembourrage` | `padding` |
| `gauche` | `left` |
| `Poids de la police` | `font-weight` |
| `gras` | `bold` |
| `vert` | `#22c55e` (vert) |
| `rembourrage-gauche` | `padding-left` |
| `.présente li` | `.features li` / `.card__features li` |
| `Bordure en bas` | `border-bottom` |
| `1px #eee solide` | `1px solid #eee` |
| `Arrière-plan` | `background` |
| `bleu` | `#3b82f6` |
| `Blanc` | `white` |
| `frontière : aucune` | `border: none` |
| `Marge-haut` | `margin-top` |
| `:survol` | `:hover` |
| `bleu foncé` | `#2563eb` |

---

## Fichiers générés

- **index-avant.html** : Code original avec tous les bogues
- **index-apres.html** : Code corrigé avec composant Card réutilisable
- **index.html** : Fichier original du projet (inchangé)

---

## Composant Card réutilisable

Le composant `Card(title, price, features, buttonText)` :
- **title** : Titre du plan
- **price** : Prix affiché
- **features** : Tableau des fonctionnalités
- **buttonText** : Texte du bouton (optionnel)

Exemple d'utilisation :
```javascript
const card = Card('Plan Pro', '19,99 $ /mois', ['10 Go Stockage', 'Support prioritaire'], 'Choisir');
container.appendChild(card);
```

