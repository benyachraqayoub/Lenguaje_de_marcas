# Soluciones - Formularios

## Ejercicio 3 - Inscripción a un curso

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Inscripción a un curso</title>
</head>
<body>
  <h1>Inscripción a un curso</h1>

  <form action="#" method="post">
    <fieldset>
      <legend>Datos personales</legend>

      <label for="nombre">Nombre:</label>
      <input type="text" id="nombre" name="nombre" autocomplete="name" required>

      <label for="email">Email:</label>
      <input type="email" id="email" name="email" autocomplete="email" required>

      <label for="fecha-nacimiento">Fecha de nacimiento:</label>
      <input type="date" id="fecha-nacimiento" name="fecha-nacimiento" required>
    </fieldset>

    <fieldset>
      <legend>Curso</legend>

      <label for="curso">Curso:</label>
      <select id="curso" name="curso" required>
        <option value="html-css">HTML y CSS</option>
        <option value="javascript">JavaScript</option>
        <option value="python">Python</option>
        <option value="backend">Desarrollo Backend</option>
      </select>

      <label for="horas">Horas semanales:</label>
      <input type="number" id="horas" name="horas" min="1" max="40" required>

      <label for="experiencia">Nivel de experiencia:</label>
      <input type="range" id="experiencia" name="experiencia" min="0" max="10" value="5">
    </fieldset>

    <button type="submit">Inscribirme</button>
  </form>
</body>
</html>
```

## Ejercicio 4 - Formulario de perfil profesional

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Perfil profesional</title>
</head>
<body>
  <h1>Perfil profesional</h1>

  <form action="#" method="post">
    <fieldset>
      <legend>Información personal</legend>

      <label for="nombre">Nombre:</label>
      <input type="text" id="nombre" name="nombre" autocomplete="given-name" required>

      <label for="apellidos">Apellidos:</label>
      <input type="text" id="apellidos" name="apellidos" autocomplete="family-name" required>

      <label for="email">Email:</label>
      <input type="email" id="email" name="email" autocomplete="email" required>

      <label for="telefono">Teléfono:</label>
      <input type="tel" id="telefono" name="telefono" autocomplete="tel" required>

      <label for="fecha-nacimiento">Fecha de nacimiento:</label>
      <input type="date" id="fecha-nacimiento" name="fecha-nacimiento" required>
    </fieldset>

    <fieldset>
      <legend>Perfil profesional</legend>

      <label for="github">URL de GitHub:</label>
      <input type="url" id="github" name="github" placeholder="https://github.com/usuario" required>

      <label for="linkedin">URL de LinkedIn:</label>
      <input type="url" id="linkedin" name="linkedin" placeholder="https://www.linkedin.com/in/usuario" required>

      <label for="experiencia">Años de experiencia:</label>
      <input type="number" id="experiencia" name="experiencia" min="0" max="40" required>

      <label for="usuario">Nombre de usuario:</label>
      <input type="text" id="usuario" name="usuario"
             minlength="4" maxlength="15" pattern="[A-Za-z0-9_]+" required>
    </fieldset>

    <fieldset>
      <legend>Biografía</legend>
      <label for="biografia">Biografía:</label>
      <textarea id="biografia" name="biografia"
                minlength="50" maxlength="500" required></textarea>
    </fieldset>

    <button type="submit">Guardar perfil</button>
  </form>
</body>
</html>
```

## Ejercicio 5 - Formulario profesional de candidatura

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Candidatura - TechJobs</title>
</head>
<body>
  <header>
    <h1>TechJobs</h1>
  </header>

  <main>
    <form action="#" method="post">
      <fieldset>
        <legend>Datos personales</legend>

        <label for="nombre">Nombre:</label>
        <input type="text" id="nombre" name="nombre" autocomplete="given-name" required>

        <label for="apellidos">Apellidos:</label>
        <input type="text" id="apellidos" name="apellidos" autocomplete="family-name" required>

        <label for="email">Email:</label>
        <input type="email" id="email" name="email" autocomplete="email" required>

        <label for="telefono">Teléfono:</label>
        <input type="tel" id="telefono" name="telefono" autocomplete="tel" required>

        <label for="fecha-nacimiento">Fecha de nacimiento:</label>
        <input type="date" id="fecha-nacimiento" name="fecha-nacimiento" required>
      </fieldset>

      <fieldset>
        <legend>Datos profesionales</legend>

        <label for="puesto">Puesto:</label>
        <select id="puesto" name="puesto" required>
          <option value="frontend">Frontend Developer</option>
          <option value="backend">Backend Developer</option>
          <option value="full-stack">Full Stack Developer</option>
          <option value="devops">DevOps Engineer</option>
          <option value="data">Data Engineer</option>
        </select>

        <label for="experiencia">Años de experiencia:</label>
        <input type="number" id="experiencia" name="experiencia" min="0" max="40" required>

        <label for="portfolio">Portfolio:</label>
        <input type="url" id="portfolio" name="portfolio"
               placeholder="https://miportfolio.example" required>

        <label for="github">GitHub:</label>
        <input type="url" id="github" name="github"
               placeholder="https://github.com/usuario">

        <label for="disponibilidad">Disponibilidad:</label>
        <input type="date" id="disponibilidad" name="disponibilidad" required>

        <label for="salario">Pretensión salarial:</label>
        <input type="number" id="salario" name="salario"
               min="18000" max="120000" step="1000" required>

        <label for="ingles">Nivel de inglés:</label>
        <input type="range" id="ingles" name="ingles" min="0" max="10" value="5">

        <label for="codigo">Código de candidato:</label>
        <input type="text" id="codigo" name="codigo"
               minlength="8" maxlength="8" pattern="DEV-[0-9]{4}"
               placeholder="DEV-1234" required>
      </fieldset>

      <fieldset>
        <legend>Carta de presentación y tecnologías</legend>

        <label for="carta">Carta de presentación:</label>
        <textarea id="carta" name="carta"
                  minlength="100" maxlength="1500" required></textarea>

        <p>Tecnologías:</p>
        <label><input type="checkbox" name="tecnologias" value="html"> HTML</label>
        <label><input type="checkbox" name="tecnologias" value="css"> CSS</label>
        <label><input type="checkbox" name="tecnologias" value="javascript"> JavaScript</label>
        <label><input type="checkbox" name="tecnologias" value="typescript"> TypeScript</label>
        <label><input type="checkbox" name="tecnologias" value="python"> Python</label>
        <label><input type="checkbox" name="tecnologias" value="java"> Java</label>
        <label><input type="checkbox" name="tecnologias" value="sql"> SQL</label>
        <label><input type="checkbox" name="tecnologias" value="docker"> Docker</label>
      </fieldset>

      <button type="submit">Enviar candidatura</button>
      <button type="reset">Limpiar</button>
    </form>
  </main>
</body>
</html>
```
