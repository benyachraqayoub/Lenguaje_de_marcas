# Soluciones - Listas

## Ejercicio 4 - Menú de navegación de CodeFactory

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>CodeFactory</title>
</head>
<body>
  <header>
    <h1>CodeFactory</h1>

    <nav>
      <ul>
        <li><a href="index.html">Inicio</a></li>
        <li><a href="cursos.html">Cursos</a></li>
        <li>
          <a href="formacion.html">Formación</a>
          <ul>
            <li><a href="html.html">HTML</a></li>
            <li><a href="css.html">CSS</a></li>
            <li><a href="javascript.html">JavaScript</a></li>
          </ul>
        </li>
        <li><a href="recursos.html">Recursos</a></li>
        <li><a href="contacto.html">Contacto</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <h2>Bienvenido a CodeFactory</h2>
    <p>Aprende tecnologías web con cursos prácticos y profesionales.</p>
  </main>

  <footer>
    <p>&copy; 2026 CodeFactory</p>
  </footer>
</body>
</html>
```

## Ejercicio 5 - Documentación técnica de Task API

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Task API - Documentación</title>
</head>
<body>
  <header>
    <h1>Task API - Documentación</h1>
  </header>

  <main>
    <section>
      <h2>Introducción</h2>
      <p>Task API permite crear, consultar, actualizar y eliminar tareas.</p>
    </section>

    <section>
      <h2>Endpoints disponibles</h2>
      <ul>
        <li>GET /tasks</li>
        <li>GET /tasks/{id}</li>
        <li>POST /tasks</li>
        <li>PUT /tasks/{id}</li>
        <li>DELETE /tasks/{id}</li>
      </ul>
    </section>

    <section>
      <h2>Pasos para realizar una petición</h2>
      <ol>
        <li>Obtener el token de autenticación.</li>
        <li>Crear la petición HTTP.</li>
        <li>Añadir las cabeceras necesarias.</li>
        <li>Enviar la petición.</li>
        <li>Procesar la respuesta.</li>
      </ol>
    </section>

    <section>
      <h2>Parámetros</h2>
      <dl>
        <dt>id</dt>
        <dd>Identificador único de la tarea.</dd>

        <dt>title</dt>
        <dd>Título descriptivo de la tarea.</dd>

        <dt>completed</dt>
        <dd>Indica si la tarea está completada.</dd>

        <dt>createdAt</dt>
        <dd>Fecha y hora de creación de la tarea.</dd>
      </dl>
    </section>

    <section>
      <h2>Ejemplo de estructura de datos</h2>
      <ul>
        <li>
          Task
          <ul>
            <li>
              Identificación
              <ul>
                <li>id</li>
              </ul>
            </li>
            <li>
              Información
              <ul>
                <li>title</li>
                <li>completed</li>
              </ul>
            </li>
            <li>
              Fecha
              <ul>
                <li>createdAt</li>
              </ul>
            </li>
          </ul>
        </li>
      </ul>
    </section>
  </main>
</body>
</html>
```
