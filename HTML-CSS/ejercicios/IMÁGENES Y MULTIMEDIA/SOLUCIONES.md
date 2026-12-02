# Soluciones - Imagenes y multimedia

## Ejercicio 1 - Mi primera imagen

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Valencia</title>
</head>
<body>
  <h1>Valencia</h1>
  <p>Valencia es una ciudad española situada junto al Mediterráneo.</p>

  <img src="img/ciudad.jpg" alt="Vista del centro histórico de Valencia">

  <p>Es conocida por su arquitectura, su gastronomía y su Ciudad de las Artes y las Ciencias.</p>
</body>
</html>
```

El atributo `alt` ofrece una descripción útil si la imagen no carga y permite que las tecnologías de apoyo expliquen su contenido. Sin `alt`, la información de la imagen puede perderse.

## Ejercicio 2 - Galería de imágenes

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Galería turística</title>
</head>
<body>
  <h1>Galería de lugares turísticos</h1>
  <p>Descubre tres lugares destacados de Valencia.</p>

  <h2>Museo de las Ciencias</h2>
  <img src="img/museo.jpg"
       alt="Exterior moderno del Museo de las Ciencias de Valencia"
       width="600">
  <p>El museo forma parte de la Ciudad de las Artes y las Ciencias.</p>

  <h2>Playa de la Malvarrosa</h2>
  <img src="img/playa.jpg"
       alt="Arenas de la Playa de la Malvarrosa junto al mar Mediterráneo"
       width="600">
  <p>La playa ofrece paseo marítimo y una amplia zona de arena.</p>

  <h2>Jardín del Turia</h2>
  <img src="img/parque.jpg"
       alt="Senderos verdes y puentes del antiguo cauce del río Turia"
       width="600">
  <p>El antiguo cauce del Turia es ahora un gran parque urbano.</p>
</body>
</html>
```

## Ejercicio 3 - Imágenes semánticas con figure

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Monumentos de Valencia</title>
</head>
<body>
  <h1>Monumentos de Valencia</h1>

  <h2>La Lonja de la Seda</h2>
  <p>Edificio histórico declarado Patrimonio de la Humanidad.</p>
  <figure>
    <img src="img/lonja.jpg"
         alt="Fachada gótica y torre de la Lonja de la Seda">
    <figcaption>La Lonja de la Seda, monumento gótico valenciano.</figcaption>
  </figure>

  <h2>Torres de Serranos</h2>
  <p>Una de las puertas medievales que protegía la ciudad.</p>
  <figure>
    <img src="img/serranos.jpg"
         alt="Torres de Serranos flanqueando la entrada monumental">
    <figcaption>Las Torres de Serranos desde el puente sobre el antiguo cauce.</figcaption>
  </figure>

  <h2>Ciudad de las Artes y las Ciencias</h2>
  <p>Complejo arquitectónico dedicado a la ciencia y la cultura.</p>
  <figure>
    <img src="img/artes-ciencias.jpg"
         alt="Edificios blancos futuristas junto a los estanques azules">
    <figcaption>Arquitectura contemporánea de la Ciudad de las Artes y las Ciencias.</figcaption>
  </figure>
</body>
</html>
```

`figure` relaciona semánticamente una imagen con su pie. Es más claro que una imagen seguida de un párrafo independiente y permite reutilizar o mover ambos elementos juntos.

## Ejercicio 4 - Audio y vídeo

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Valencia multimedia</title>
</head>
<body>
  <h1>Valencia en audio y vídeo</h1>

  <h2>Audio de la ciudad</h2>
  <p>Escucha una grabación de los sonidos de Valencia.</p>
  <audio controls>
    <source src="media/ciudad.mp3" type="audio/mpeg">
    Tu navegador no soporta la reproducción de audio.
  </audio>

  <h2>Vídeo turístico</h2>
  <p>Descubre los lugares más representativos de Valencia.</p>
  <video controls poster="media/portada.jpg" width="720">
    <source src="media/ciudad.mp4" type="video/mp4">
    Tu navegador no soporta la reproducción de vídeo.
  </video>
</body>
</html>
```

## Ejercicio 5 - Página multimedia de un destino turístico

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Guía turística de Valencia</title>
</head>
<body>
  <header>
    <h1>Guía turística de Valencia</h1>
  </header>

  <main>
    <section>
      <h2>Introducción</h2>
      <p>
        Valencia combina patrimonio histórico, playas, gastronomía y
        arquitectura contemporánea.
      </p>
      <img src="media/ciudad.jpg"
           alt="Vista panorámica de Valencia y sus edificios junto al Mediterráneo"
           width="800">
    </section>

    <section>
      <h2>Lugares destacados</h2>

      <h3>La Lonja de la Seda</h3>
      <figure>
        <img src="media/monumento.jpg"
             alt="Fachada de la Lonja de la Seda iluminada por el sol"
             width="600">
        <figcaption>Monumento histórico del centro de Valencia.</figcaption>
      </figure>
      <p>Conjunto civil gótico construido para el comercio de la seda.</p>

      <h3>La playa de la Malvarrosa</h3>
      <figure>
        <img src="media/playa.jpg"
             alt="Orilla arenosa y mar azul en la playa de la Malvarrosa"
             width="600">
        <figcaption>La Malvarrosa, junto al Paseo Marítimo.</figcaption>
      </figure>
      <p>Una de las playas urbanas más conocidas de la ciudad.</p>

      <h3>Jardín del Turia</h3>
      <figure>
        <img src="media/paseo.jpg"
             alt="Camino rodeado de árboles en el Jardín del Turia"
             width="600">
        <figcaption>Zona verde creada sobre el antiguo cauce del río.</figcaption>
      </figure>
      <p>Gran parque urbano que atraviesa Valencia de este a oeste.</p>
    </section>

    <section>
      <h2>Experiencia sonora</h2>
      <p>Escucha los sonidos tradicionales y urbanos de Valencia.</p>
      <audio controls>
        <source src="media/audio.mp3" type="audio/mpeg">
        Tu navegador no puede reproducir el archivo de audio.
      </audio>
    </section>

    <section>
      <h2>Vídeo turístico</h2>
      <p>Recorrido visual por los lugares más representativos de la ciudad.</p>
      <video controls poster="media/portada.jpg" width="720">
        <source src="media/video.mp4" type="video/mp4">
        Tu navegador no puede reproducir el archivo de vídeo.
      </video>
    </section>

    <section>
      <h2>Información adicional</h2>
      <p>
        <a href="https://www.visitvalencia.com/" target="_blank" rel="noopener noreferrer">
          Consultar la página oficial de turismo de Valencia
        </a>
      </p>
    </section>
  </main>
</body>
</html>
```
