# Autofix Torcatori Premium - GitHub Pages

Versiune statica, fara Grav, fara PHP si fara build step. Folderul acesta poate fi urcat direct pe GitHub Pages.

## Ce contine

- `index.html` - pagina principala
- `styles.css` - stilurile site-ului
- `script.js` - animatii si interactiuni simple
- `assets/` - logo, favicon si imaginile site-ului
- `robots.txt` - fisier SEO minimal
- `.nojekyll` - evita procesarea Jekyll pe GitHub Pages

## Cum il publici pe GitHub Pages

1. Creeaza un repository nou pe GitHub, de exemplu `autofix-torcatori-premium`.
2. Urca toate fisierele din acest folder in repository.
3. In GitHub mergi la `Settings` -> `Pages`.
4. La `Build and deployment`, alege `Deploy from a branch`.
5. Alege branch-ul `main` si folderul `/root`.
6. Salveaza.

Dupa cateva minute, site-ul va fi disponibil la:

```text
https://username.github.io/autofix-torcatori-premium/
```

## Observatii

Site-ul foloseste doar linkuri relative, deci functioneaza corect si pe un subpath GitHub Pages.

Formularele de contact sunt facute ca actiuni directe prin telefon/email/linkuri, nu prin backend. Pentru formular real cu trimitere email, foloseste ulterior Formspree, Netlify Forms, Vercel sau hosting cu backend.
