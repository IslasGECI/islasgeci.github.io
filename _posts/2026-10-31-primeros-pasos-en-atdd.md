---
layout: post
title: "Primeros pasos en ATDD"
author: Evaristo
tags: programación dataops
---

En nuestros repositorios, las pruebas que escribimos con TDD suelen ser de bajo nivel.
De ahora en adelante, también agregamos pruebas de aceptación de alto nivel para cada funcionalidad nueva.
Aquí explicamos la práctica que estamos adoptando.

## De TDD a ATDD

Con TDD escribimos una prueba unitaria (que truena) desde la perspectiva del programador; luego escribimos el código que la hace pasar.
Con ATDD escribimos primero una prueba de aceptación, que observa el sistema por su interfaz pública desde la perspectiva de quien lo usa.

El ciclo tiene dos bucles.
El bucle externo es la prueba de aceptación, que truena mientras la funcionalidad no existe.
El bucle interno es TDD, que construye las piezas internas con pruebas unitarias.
La prueba de aceptación pasa cuando el comportamiento completo existe.

La especificación es el conjunto de pruebas de aceptación; no hay un archivo aparte.
Un criterio de aceptación es una prueba de aceptación.
El escenario es la descripción del criterio con la estructura Given/When/Then.
El escenario vive en el docstring de la prueba, así que la prosa y el código son el mismo archivo.
Escribimos el escenario antes que el código de la prueba.
La prueba define qué significa terminar.

Una prueba que truena es un criterio empezado y no implementado.
Una prueba omitida es un criterio que todavía no empezamos.

## El flujo de trabajo

Primero declaramos la interfaz pública y preparamos el objetivo que corre las pruebas; después lo usamos en la siguiente funcionalidad.

### 1. Declarar la interfaz pública

`AGENTS.md` debe decir cuál es la interfaz pública, por ejemplo, una API o una CLI.
Las pruebas de aceptación observan el sistema solo por esa interfaz.

### 2. Ejecutar las pruebas de aceptación

El objetivo `acceptance` corre solo las pruebas de aceptación; `tests` sigue siendo el bucle interno de TDD.

```make
 acceptance:
 	pytest --verbose tests/test_acceptance_*.py
```

En R, el objetivo corre `testthat::test_dir("tests/testthat", filter = "acceptance", stop_on_failure = TRUE)` con `Rscript -e`.
La expresión va con `-e`: `Rscript` no tiene la opción `--expr`.
`test_dir()` ya usa `stop_on_failure = TRUE` por omisión.
Si el objetivo corre un solo archivo con `testthat::test_file()`, pasa `stop_on_failure = TRUE`; sin esa opción termina con código 0 aunque truene la prueba.
Lo verificamos con testthat 3.1.5.

El canal ejecuta el mismo objetivo en la imagen del proyecto.

```yaml
 - name: Run acceptance tests
   run: make acceptance
```

## El primer ciclo

Elegimos la siguiente funcionalidad, no una que ya funciona.

### 1. Escribir los criterios como pruebas omitidas

Escribimos el escenario antes del código de la prueba.
Esta práctica es nueva: hasta ahora, escribíamos las pruebas sin escribir el escenario al que corresponden.

Cada funcionalidad puede tener múltiples criterios de aceptación.
Escribimos todos los criterios de la funcionalidad como pruebas omitidas antes de implementar.
Así, la lista de pruebas omitidas es el plan de la funcionalidad.

Escribimos cada escenario en tres líneas: `Given:`, `When:` y `Then:`.
`Given:` describe el estado inicial, `When:` una sola acción y `Then:` el resultado que observa quien usa la interfaz pública.
Cada escenario observa un solo evento, aunque `Then:` mencione varios aspectos del mismo resultado.
`Then:` nombra algo que la interfaz pública devuelve: una respuesta, un código de estado, un cuerpo, un campo o una cabecera.
El estado interno no es un resultado; si el escenario menciona una fila o una fecha guardada, lo escribimos como lo que el cliente observa.
El cuerpo de la prueba marca las mismas tres secciones con `# Given`, `# When` y `# Then`.

Una prueba activa no lleva decorador; una prueba omitida lo lleva y no corre.

Si la interfaz es una API de FastAPI, usamos `TestClient` y un archivo por funcionalidad.

```python
 from fastapi.testclient import TestClient
 from <modulo>.api import app

 client = TestClient(app)


 def test_<criterio>():
     """Given: <estado inicial, con los datos concretos que lo producen>
     When: <la única acción>
     Then: <lo que devuelve la interfaz pública>"""

     # Given
     # <Preparamos el estado inicial.>
     # When
     response = client.post("/<endpoint>")
     # Then
     assert response.status_code == 200
```

Mientras el esqueleto no exista, importamos la aplicación dentro de la prueba; cuando exista, la importamos al inicio del archivo.

La prueba omitida es la misma, con el decorador.

Si la interfaz es una CLI de Typer, usamos `CliRunner` y la misma estructura.

```python
 import pytest
 from typer.testing import CliRunner
 from <modulo>.cli import app

 runner = CliRunner()


 @pytest.mark.skip(reason="Not implemented")
 def test_version():
     """Given: <estado inicial>
     When: <la única acción>
     Then: <lo que devuelve la interfaz pública>"""

     # Given
     # <Preparamos el estado inicial.>
     # When
     result = runner.invoke(app, ["version"])
     # Then
     assert result.exit_code == 0
```

En R, usamos `testthat` y un archivo por funcionalidad.
La omisión se marca con `skip("Not implemented")` dentro de la prueba.

```r
 library(<paquete>)

 describe("Múltiplos de tres y cinco", {
   it("dice Fizz para múltiplos de tres", {
     # Given: un número múltiplo de tres
     # When: llamamos fizzbuzz(3)
     # Then: devuelve "Fizz"

     # Given
     numero <- 3
     # When
     resultado <- fizzbuzz(numero)
     # Then
     expect_equal(resultado, "Fizz")
   })

   it("dice Buzz para múltiplos de cinco", {
     # Given: un número múltiplo de cinco
     # When: llamamos fizzbuzz(5)
     # Then: devuelve "Buzz"

     skip("Not implemented")
     # Given
     numero <- 5
     # When
     resultado <- fizzbuzz(numero)
     # Then
     expect_equal(resultado, "Buzz")
   })
 })
```

La prueba en R es un archivo por funcionalidad en `tests/testthat/test_acceptance_<funcionalidad>.R`.
testthat corre el archivo en una sesión nueva, sin el paquete adjunto.
Por eso el archivo empieza con `library(<paquete>)`: así solo alcanza la interfaz pública y no los ayudantes internos.

En Python, la lista de criterios sin implementar se ve con `pytest -rs`.
En R, el reporte de testthat muestra las pruebas omitidas.
La lista de pruebas omitidas es el plan, no una deuda; el canal verifica las pruebas que corren.
Nada exige implementar todas las pruebas omitidas.

### 2. Rojo

Quitamos la omisión de una sola prueba y ejecutamos `make acceptance` en la imagen de desarrollo.
La prueba truena porque el comportamiento todavía no existe.

### 3. Implementar hasta el verde

Implementamos con TDD las piezas internas.
Cada iteración del bucle interno de TDD nos acerca un poco más a pasar la prueba de aceptación del bucle externo de ATDD.
Para pasar de rojo a verde en una iteración de ATDD, nos tomará muchas iteraciones de TDD.

## Conclusión

La especificación queda en el repositorio y el canal verifica las pruebas que corren.
La lista de pruebas omitidas muestra lo que falta; el canal no exige completarla.
El siguiente proyecto empieza con un criterio: escribimos su escenario y su prueba.
