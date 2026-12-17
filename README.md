# FletchAero — product site

Homepage plus product pages for KC TITAN and KC SPOT.
Static HTML, no build step. Open `index.html` or serve the folder.

    index.html      homepage: all four products
    titan.html      KC TITAN, with configurator and specs
    spot.html       KC SPOT
    endurance-isr.html  redirect to spot.html (old address)
    draft/          redirect to the homepage
    media/          hero video, poster, product images, payload configuration renders

**Configurator** — five payload configurations that auto-advance every 4.8s,
pause on hover, stop on click and resume after 14s idle. Only runs while the
section is on screen, and respects `prefers-reduced-motion`.

**Theming** — change `--accent` at the top of the `<style>` block.
