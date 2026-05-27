# VisualGo website

Sitio estático para Play Store / política de privacidad de VisualGo.

## Despliegue en GitHub Pages

1. Crea el repo `elloko678/visualgo-website` en GitHub.
2. Sube el contenido de esta carpeta:
   ```
   git init
   git remote add origin git@github.com:elloko678/visualgo-website.git
   git add .
   git commit -m "Sitio inicial de VisualGo"
   git branch -M main
   git push -u origin main
   ```
3. En Settings → Pages → Source: `Deploy from a branch` · `main` / `/ (root)`.
4. URLs públicas (en cuanto Pages termine):
   - `https://elloko678.github.io/visualgo-website/`
   - `https://elloko678.github.io/visualgo-website/privacy.html`

Estas URLs ya están enlazadas desde la app (SettingsScreen y AboutScreen).
