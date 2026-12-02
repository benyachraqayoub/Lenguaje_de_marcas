# Solucion del Examen Oficial - Modelo A

## Parte 1 - Preguntas tipo test

| Nº | Respuesta |
|---:|:---|
| 1 | C |
| 2 | D |
| 3 | C |
| 4 | D |
| 5 | C |
| 6 | D |
| 7 | B |
| 8 | B |
| 9 | D |
| 10 | B |
| 11 | C |
| 12 | A |
| 13 | B |
| 14 | D |
| 15 | B |
| 16 | D |
| 17 | A |
| 18 | C |
| 19 | A |
| 20 | A |
| 21 | A |
| 22 | A |
| 23 | C |
| 24 | A |
| 25 | B |
| 26 | D |
| 27 | C |

## Pregunta abierta 1 - Anidar frente a relacionar con identificadores

Anidar consiste en incluir directamente el dato completo dentro de otro objeto. Por ejemplo:

```json
{
  "prestamo": {
    "id": 1,
    "socio": {
      "id": 1,
      "nombre": "Lucía Ferrer"
    }
  }
}
```

Ventaja: se obtiene toda la informacion necesaria de una sola lectura. Es conveniente cuando los datos forman parte del mismo recurso y siempre se utilizan juntos.

Relacionar mediante identificadores guarda una referencia a otro registro:

```json
{
  "socios": [
    { "id": 1, "nombre": "Lucía Ferrer" }
  ],
  "prestamos": [
    { "id": 1, "socioId": 1 }
  ]
}
```

Ventaja: evita duplicar datos y permite actualizar el socio una sola vez. Es conveniente para entidades reutilizadas en varios lugares, como socios y prestamos.

## Pregunta abierta 2 - XPath y XSD

Nombres de los productos de la categoria `Perifericos`:

```xpath
//producto[categoria='Periféricos']/nombre
```

Valores de todos los atributos `id`:

```xpath
//producto/@id
```

Declaracion XSD:

```xml
<xs:element name="producto">
  <xs:complexType>
    <xs:sequence>
      <xs:element name="nombre" type="xs:string"/>
      <xs:element name="categoria" type="xs:string"/>
      <xs:element name="precio" type="xs:decimal"/>
    </xs:sequence>
    <xs:attribute name="id" type="xs:string" use="required"/>
  </xs:complexType>
</xs:element>
```

Si el precio aparece antes del nombre, la validacion falla porque `xs:sequence` obliga a respetar el orden `nombre`, `categoria` y `precio`. Ademas, si falta `id`, el atributo obligatorio tambien provoca un error de validacion.

## Pregunta abierta 3 - contacto.html

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Contacto - Biblioteca Municipal</title>
</head>
<body>
  <header>
    <h1>Contacto</h1>
  </header>

  <main>
    <p>
      Puedes ponerte en contacto con la Biblioteca Municipal Ausias March
      para consultar horarios, servicios y reservas.
    </p>
    <p>
      <a href="mailto:info@biblioval.es">Enviar un correo a la biblioteca</a>
    </p>
    <p>
      <a href="tel:+34961101010">Llamar al telefono de la biblioteca</a>
    </p>
    <p>
      <a href="https://www.valencia.es/" target="_blank" rel="noopener noreferrer">
        Consultar el portal del Ayuntamiento de Valencia
      </a>
    </p>
  </main>

  <footer>
    <p><a href="index.html">Volver a la pagina principal</a></p>
  </footer>
</body>
</html>
```
