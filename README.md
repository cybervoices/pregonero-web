# pregonero-web

Web pública de CyberVoices (www.cybervoices.net), generada por pregonero: resúmenes automáticos de pódcast de ciberseguridad e IA, en español e inglés.

- **Contenido** (`content/es`, `content/en`): lo escribe la etapa `publicacion` de pregonero desde un
  servidor casero y lo sube con `git push`. No se edita a mano.
- **Diseño**: Hugo con el tema [PaperMod](https://github.com/adityatelange/hugo-PaperMod), fijado como submódulo en `themes/PaperMod`.
- **Publicación**: `.github/workflows/hugo.yaml` construye la web con Hugo y la publica en GitHub Pages en cada push a `main`.

Solo se publican resúmenes con enlace al episodio original; ni transcripciones ni audio.
Los textos los escribe una IA local y pueden contener errores.
