## ¿Cuál es el formato de la data?
El campo data contiene una lista de objetos. Ejemplo de un objeto:

```json
{
  "fecha": "2020-03-30T00:00:00.000Z",
  "timestamp": 1585526400000,
  "provincia": "Santa Fe",
  "departamento": "Funes",
  "confirmados_total": 0,
  "confirmados_dif": 1,
  "muertes_total": 0,
  "muertes_dif": 0,
  "recuperados_total": 0,
  "recuperados_dif": 0,
  "url": "https://www.argentina.gob.ar/sites/default/files/30-03-20-reporte-vespertino-covid-19.pdf"
}
```

**fecha** y **timestamp** son la fecha a la que corresponde la data.

**provincia** y **departamento** pueden, o no, estar presentes. Si ese es el caso entonces los datos corresponden a la provincia entera (si no hay departamento) o es un dato a nivel nacional (si no hay provincia).

Los campos terminados en **\_dif** son el diferencial por fecha, provincia y departamento.  
Los campos terminados en **\_total** son la sumatoria hasta la fecha por provincia y departamento.

El campo **provincia** también puede tener el valor _indeterminado_, indicando que no hay data sobre la ubicación.
