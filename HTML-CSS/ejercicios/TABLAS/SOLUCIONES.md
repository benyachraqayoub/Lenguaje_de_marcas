# Soluciones - Tablas

## Ejercicio 4 - Horario de un equipo

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Horario del equipo Frontend</title>
</head>
<body>
  <h1>Horario del equipo</h1>

  <table>
    <thead>
      <tr>
        <th colspan="6" scope="colgroup">Equipo Frontend</th>
      </tr>
      <tr>
        <th scope="col">Hora</th>
        <th scope="col">Lunes</th>
        <th scope="col">Martes</th>
        <th scope="col">Miércoles</th>
        <th scope="col">Jueves</th>
        <th scope="col">Viernes</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <th scope="row">09:00</th>
        <td>Reunión</td>
        <td>Desarrollo</td>
        <td>Desarrollo</td>
        <td>Reunión</td>
        <td>Desarrollo</td>
      </tr>
      <tr>
        <th scope="row">10:00</th>
        <td>Desarrollo</td>
        <td>Desarrollo</td>
        <td>Code Review</td>
        <td>Desarrollo</td>
        <td>Desarrollo</td>
      </tr>
      <tr>
        <th scope="row">11:00</th>
        <td>Desarrollo</td>
        <td>Descanso</td>
        <td>Descanso</td>
        <td>Desarrollo</td>
        <td>Descanso</td>
      </tr>
      <tr>
        <th scope="row">12:00</th>
        <td>Descanso</td>
        <td>Desarrollo</td>
        <td>Desarrollo</td>
        <td>Descanso</td>
        <td>Desarrollo</td>
      </tr>
    </tbody>
  </table>
</body>
</html>
```

## Ejercicio 5 - Informe de rendimiento

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Informe de rendimiento</title>
</head>
<body>
  <header>
    <h1>Informe de rendimiento de la aplicación</h1>
  </header>

  <main>
    <section>
      <h2>Rendimiento por versión</h2>

      <table>
        <caption>Resultados de las pruebas de rendimiento</caption>
        <thead>
          <tr>
            <th scope="col">Versión</th>
            <th scope="col">Usuarios</th>
            <th scope="col">Tiempo medio de respuesta</th>
            <th scope="col">Errores</th>
            <th scope="col">Disponibilidad</th>
            <th scope="col">Estado</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <th scope="row">1.0</th>
            <td>1.200</td>
            <td>850 ms</td>
            <td>42</td>
            <td>97,8 %</td>
            <td>Revisar</td>
          </tr>
          <tr>
            <th scope="row">1.1</th>
            <td>2.500</td>
            <td>520 ms</td>
            <td>18</td>
            <td>99,1 %</td>
            <td>Estable</td>
          </tr>
          <tr>
            <th scope="row">2.0</th>
            <td>4.800</td>
            <td>310 ms</td>
            <td>7</td>
            <td>99,8 %</td>
            <td>Excelente</td>
          </tr>
        </tbody>
        <tfoot>
          <tr>
            <td colspan="6">Datos recopilados durante las pruebas de rendimiento.</td>
          </tr>
        </tfoot>
      </table>
    </section>

    <section>
      <h2>Criterios de evaluación</h2>

      <table>
        <thead>
          <tr>
            <th scope="col">Métrica</th>
            <th scope="col">Excelente</th>
            <th scope="col">Aceptable</th>
            <th scope="col">Revisar</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <th scope="row">Tiempo de respuesta</th>
            <td>&lt; 400 ms</td>
            <td>400–700 ms</td>
            <td>&gt; 700 ms</td>
          </tr>
          <tr>
            <th scope="row">Errores</th>
            <td>&lt; 10</td>
            <td>10–30</td>
            <td>&gt; 30</td>
          </tr>
          <tr>
            <th scope="row">Disponibilidad</th>
            <td>&gt; 99,5 %</td>
            <td>99–99,5 %</td>
            <td>&lt; 99 %</td>
          </tr>
        </tbody>
      </table>
    </section>
  </main>

  <footer>
    <p>Informe técnico de rendimiento.</p>
  </footer>
</body>
</html>
```
