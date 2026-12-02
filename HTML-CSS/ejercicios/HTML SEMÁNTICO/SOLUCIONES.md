# Soluciones - HTML semantico

## Ejercicio 1 - De div a HTML semantico

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Mi sitio web</title>
</head>
<body>
  <header>
    <h1>Mi sitio web</h1>
    <nav>
      <a href="index.html">Inicio</a>
      <a href="blog.html">Blog</a>
      <a href="contacto.html">Contacto</a>
    </nav>
  </header>

  <main>
    <section>
      <h2>Bienvenido</h2>
      <p>Bienvenido a mi sitio web.</p>
    </section>
  </main>

  <footer>
    <p>&copy; 2026 Mi sitio web</p>
  </footer>
</body>
</html>
```

`header` aporta significado estructural a navegadores y tecnologias de apoyo. Un `<div class="header">` solo representa una caja generica sin indicar que el contenido es una cabecera.

## Ejercicio 2 - Estructura de una pagina corporativa

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>TechNova</title>
</head>
<body>
  <header>
    <h1>TechNova</h1>
    <nav>
      <a href="#quienes-somos">Quienes somos</a>
      <a href="#servicios">Nuestros servicios</a>
      <a href="#contacto">Contacto</a>
    </nav>
  </header>

  <main>
    <section id="quienes-somos">
      <h2>Quienes somos</h2>
      <p>Somos una empresa ficticia especializada en soluciones tecnológicas.</p>
    </section>

    <section id="servicios">
      <h2>Nuestros servicios</h2>
      <p>Desarrollo web, soporte técnico y consultoría digital.</p>
    </section>

    <section id="contacto">
      <h2>Contacto</h2>
      <p>Ponte en contacto con nuestro equipo.</p>
    </section>
  </main>

  <footer>
    <p>&copy; 2026 TechNova</p>
  </footer>
</body>
</html>
```

## Ejercicio 3 - article frente a section

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Noticias tecnológicas</title>
</head>
<body>
  <header>
    <h1>Noticias tecnológicas</h1>
  </header>

  <nav>
    <a href="index.html">Inicio</a>
    <a href="noticias.html">Noticias</a>
  </nav>

  <main>
    <section>
      <h2>Últimas noticias</h2>

      <article>
        <h3>Una nueva IA mejora el reconocimiento de voz</h3>
        <p><time datetime="2026-11-20">20 de noviembre de 2026</time></p>
        <p>Autor: Elena Martín</p>
        <p>Los investigadores presentan una mejora para entornos con mucho ruido.</p>
        <p>La tecnología permite transcribir conversaciones con mayor precisión.</p>
        <a href="noticia-ia.html">Leer la noticia completa</a>
      </article>

      <article>
        <h3>Nuevos estándares para el almacenamiento seguro</h3>
        <p><time datetime="2026-11-18">18 de noviembre de 2026</time></p>
        <p>Autor: Raúl Ortega</p>
        <p>Las empresas preparan la adopción de controles más estrictos.</p>
        <p>Las nuevas recomendaciones afectan a usuarios y administradores.</p>
        <a href="noticia-seguridad.html">Leer la noticia completa</a>
      </article>

      <article>
        <h3>El desarrollo web adopta prácticas más sostenibles</h3>
        <p><time datetime="2026-11-15">15 de noviembre de 2026</time></p>
        <p>Autor: Nuria Campos</p>
        <p>Reducir recursos y optimizar imágenes se vuelve prioritario.</p>
        <p>Los proyectos buscan mejorar rendimiento y consumo energético.</p>
        <a href="noticia-sostenibilidad.html">Leer la noticia completa</a>
      </article>
    </section>
  </main>

  <footer>
    <p>&copy; 2026 Noticias tecnológicas</p>
  </footer>
</body>
</html>
```

Se usa `<article>` porque cada noticia puede publicarse de forma independiente. `<section>` agrupa las noticias dentro de una categoría temática.

## Ejercicio 4 - Página principal de DevBlog

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>DevBlog</title>
</head>
<body>
  <header>
    <h1>DevBlog</h1>
    <nav>
      <a href="index.html">Inicio</a>
      <a href="articulos.html">Artículos</a>
      <a href="categorias.html">Categorías</a>
    </nav>
  </header>

  <main>
    <section>
      <h2>Artículos recientes</h2>

      <article>
        <h2>Introducción a HTML semántico</h2>
        <p>Autor: Ana López</p>
        <p><time datetime="2026-11-10">10 de noviembre de 2026</time></p>
        <figure>
          <img src="img/html-semantico.jpg" alt="Esquema de una página con etiquetas HTML semánticas">
          <figcaption>Estructura semántica de una página web.</figcaption>
        </figure>
        <p>Las etiquetas semánticas describen el propósito de cada bloque.</p>
        <a href="html-semantico.html">Leer artículo</a>
      </article>

      <article>
        <h2>Buenas prácticas con imágenes</h2>
        <p>Autor: Carlos Ruiz</p>
        <p><time datetime="2026-11-08">8 de noviembre de 2026</time></p>
        <figure>
          <img src="img/imagenes-html.jpg" alt="Código HTML utilizado para insertar una imagen">
          <figcaption>Uso de src, alt y width en una imagen.</figcaption>
        </figure>
        <p>Las imágenes necesitan atributos claros y contenido alternativo útil.</p>
        <a href="imagenes-html.html">Leer artículo</a>
      </article>

      <article>
        <h2>Cómo organizar una página multimedia</h2>
        <p>Autor: Marta Vidal</p>
        <p><time datetime="2026-11-03">3 de noviembre de 2026</time></p>
        <figure>
          <img src="img/multimedia.jpg" alt="Reproductores de audio y vídeo en una página web">
          <figcaption>Contenido multimedia integrado con HTML5.</figcaption>
        </figure>
        <p>Audio y vídeo pueden añadirse sin plugins externos.</p>
        <a href="multimedia-html.html">Leer artículo</a>
      </article>
    </section>

    <aside>
      <section>
        <h2>Sobre el autor</h2>
        <p>Equipo editorial especializado en desarrollo web.</p>
      </section>

      <section>
        <h2>Redes profesionales</h2>
        <a href="https://github.com/">GitHub</a>
        <a href="https://www.linkedin.com/">LinkedIn</a>
      </section>

      <section>
        <h2>Categorías</h2>
        <a href="categoria-html.html">HTML</a>
        <a href="categoria-css.html">CSS</a>
        <a href="categoria-javascript.html">JavaScript</a>
      </section>
    </aside>
  </main>

  <footer>
    <p>&copy; 2026 DevBlog</p>
    <a href="aviso-legal.html">Aviso legal</a>
    <a href="privacidad.html">Privacidad</a>
  </footer>
</body>
</html>
```

## Ejercicio 5 - Refactorización

Como el PDF no incluye el código base completo, una refactorización válida del modelo habitual sería:

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Web semántica</title>
</head>
<body>
  <header>
    <h1>Mi web</h1>
  </header>

  <nav>
    <a href="index.html">Inicio</a>
    <a href="servicios.html">Servicios</a>
    <a href="contacto.html">Contacto</a>
  </nav>

  <main>
    <section>
      <h2>Artículos</h2>
      <article>
        <h3>Artículo principal</h3>
        <p>Publicado el <time datetime="2026-11-01">1 de noviembre de 2026</time>.</p>
      </article>
    </section>

    <aside>
      <h2>Información adicional</h2>
      <p>Contenido relacionado.</p>
    </aside>
  </main>

  <footer>
    <p>&copy; 2026 Mi web</p>
  </footer>
</body>
</html>
```
