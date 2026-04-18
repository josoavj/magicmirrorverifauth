# MagicMirror — Auth Callback Page

Page de redirection intermédiaire qui reçoit les liens Supabase (confirmation d'email, réinitialisation de mot de passe) et redirige l'utilisateur vers l'application mobile via deep link.

## Fonctionnement

1. Supabase envoie l'utilisateur sur cette page avec les tokens dans l'URL (query string ou hash fragment)
2. La page lit les paramètres, affiche le statut approprié, et redirige automatiquement vers l'app après 700 ms
3. Si la redirection automatique échoue, l'utilisateur peut appuyer sur **"Ouvrir l'application"**

## Configuration

Ouvrir `auth-callback.html` et modifier la constante en haut du script :

```js
const DEEP_LINK_BASE = "magicmirror://auth/callback"; // ← ton scheme
```

## Hébergement

Héberger le fichier sur n'importe quel serveur statique (Vercel, Netlify, GitHub Pages…) et renseigner l'URL dans Supabase :

**Dashboard Supabase → Authentication → URL Configuration → Site URL**

```
https://ton-domaine.com/auth-callback.html
```

## États gérés

| Type de lien           | Comportement                                      |
|------------------------|---------------------------------------------------|
| `signup`               | Confirmation de compte → redirection vers l'app  |
| `recovery`             | Réinitialisation du mot de passe → redirection   |
| Lien invalide / expiré | Message d'erreur, pas de redirection automatique |

## Paramètres transmis au deep link

`type` · `access_token` · `refresh_token` · `token_type` · `expires_in`

## Dépendances

Aucune — fichier HTML/CSS/JS vanilla, aucune dépendance externe.
```
