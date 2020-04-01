## ¿Cómo se usa?

* [Desde cURL](#desde-curl)
* [Desde Python](#desde-python)

### Desde cURL
```shellscript
curl https://covidapi.hackfunrosario.com/api/stats
```

La consulta devuelve los datos en formato **JSON**. La respuesta se ve así:

```json
{
  "success": true,
  "data": [...]
}
```

El campo `success` devuelve `true` o `false`. El campo `data` contiene una lista de objetos, con un máximo de 25 objetos por página.

#### Paginación
Para paginar los resultados basta con agregar el número de página al final de la consulta de la siguiente manera:

```shellscript
# para levantar la segunda página de todos los resultados
curl https://covidapi.hackfunrosario.com/api/stats/1

# para levantar la cuarta página filtrando por provincia
curl https://covidapi.hackfunrosario.com/api/getStatByProvincia/Buenos%20Aires/3 
```
**El índice de páginas comienza en 0**

### Desde Python
Para utilizar la API desde python se puede integrar el módulo [covid.py](https://github.com/Hackfun-Rosario/ArCovidRos/tree/master/wrapper).

El uso es bastante sencillo:
```python
from covid import CovidAPI

api = CovidAPI()

## para ver todos los documentos
res = api.stats()
print(res) # -> devuelve el contenido de la primera página (pag. 0) de stats

res = api.page(1).stats()
print(res) # -> devuelve la página siguiente

res = api.getStatsByProvincia("Santa Fe")
print(res) # -> devuelve la primera página de los resultados para Santa Fe

res = api.getStatByFecha("2020-03-14")
print(res) # -> devuelve la primera página de resultados para el 14 de Marzo del 2020
```

Todos los datos se devuelven como objetos de python siguiendo el formato `{ success: bool(), data: list() }`.
