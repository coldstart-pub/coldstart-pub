# Cold Start

Notas de operación. Cada entrada documenta un error que terminó convertido en
indicador.

## Local

    bundle install
    bundle exec jekyll serve

## Publicar en GitHub Pages

1. Crear el repo en GitHub como `coldstart/coldstart-pub` (o `<usuario>/<repo>`).
2. En la máquina:

    cd ~/Documents/coldstart-pub
    git init
    git add -A
    git commit -m "cold start"
    git branch -M main
    git remote add origin git@github.com:<usuario>/<repo>.git
    git push -u origin main

3. En el repo: Settings → Pages → Source: `main` / root.
4. El sitio queda en `https://<usuario>.github.io/<repo>/`.

## Estructura

    _config.yml        configuración del sitio
    _layouts/          plantillas (default, post)
    _posts/            entradas en markdown
    assets/css/        tema de lectura densa
    index.md           índice
