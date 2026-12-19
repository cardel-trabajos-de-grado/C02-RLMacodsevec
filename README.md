# RLMacodsevec

Prototipo en Python 2 que propone una enfermedad canina con un agrupamiento de síntomas y regresión lineal múltiple.

| Dato | Detalle |
|---|---|
| Trabajo de grado | Análisis comparativo de dos sistemas expertos para el apoyo diagnóstico veterinario en los caninos (ACODSEVEC) |
| Autores | Carlos Andrés Cabrera Matabajoy, Christian David Noreña Valencia |
| Director | Joshua David Triana Madrid |
| Codirector | Carlos Andrés Delgado Saavedra |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2016 |
| Repositorios del trabajo | [C02-Acodsevec](https://github.com/cardel-trabajos-de-grado/C02-Acodsevec): clasificador en Java con conteo de síntomas<br>[C02-TFIDFAcodsevec](https://github.com/cardel-trabajos-de-grado/C02-TFIDFAcodsevec): variante con pesos TF-IDF<br>[C02-TFIDFAcodsevecGUI](https://github.com/cardel-trabajos-de-grado/C02-TFIDFAcodsevecGUI): variante TF-IDF con pantalla de diagnóstico<br>[C02-RLMacodsevec](https://github.com/cardel-trabajos-de-grado/C02-RLMacodsevec): prototipo en Python con regresión lineal múltiple |
| Repositorio original | [Christian1994/RLMacodsevec](https://github.com/Christian1994/RLMacodsevec) |
| Versión en línea | https://cardel-trabajos-de-grado.github.io/C02-acodsevec-web/ |

## De qué trata

El trabajo compara una red neuronal y un clasificador de documentos para apoyar el diagnóstico veterinario en perros. La descripción general, con las enfermedades, los datos y los resultados, está en [C02-Acodsevec](https://github.com/cardel-trabajos-de-grado/C02-Acodsevec).

Este repositorio contiene un prototipo que el documento del trabajo no describe. Sigue un camino distinto al de las aplicaciones en Java: en lugar de medir similitudes entre vectores, agrupa los síntomas y evalúa una ecuación de regresión. Es también el primero de los cuatro por fecha de desarrollo, julio de 2016.

## Cómo funciona

La entrada son doce números, `X1` a `X12`. Cada uno indica cuántos síntomas de un conjunto presenta el animal.

1. `clustering.py` calcula con pesos fijos un valor para cada una de doce enfermedades o grupos.
2. Esos valores se promedian en cinco grupos. Si ninguno llega a 0,3, el programa responde que no hay un diagnóstico razonable.
3. Si gana el primero o el último grupo, la respuesta es directa.
4. En los otros tres, `rlm.py` ajusta una regresión por mínimos cuadrados, la evalúa con los síntomas del caso y escoge la enfermedad cuyo valor de referencia queda más cerca.

| Grupo | Enfermedades |
|---|---|
| G1 | Acariasis |
| G2 | Babesiosis, coccidiosis, dirofilariasis, leptospirosis |
| G3 | Moquillo, rabia |
| G4 | Erlichiosis, giardiasis, parvovirosis, leishmaniasis |
| G5 | Otitis por Otodectes |

El programa imprime también la suma de cuadrados del error (SCE) de la regresión usada.

## Tecnologías

Python 2 y NumPy. El repositorio no fija versiones.

## Estructura del repositorio

| Archivo | Contenido |
|---|---|
| `principal.py` | Punto de entrada y casos de prueba |
| `clustering.py` | Valores por enfermedad y grupos |
| `rlm.py` | Regresiones de los grupos G2, G3 y G4 |
| `acodsevec2.py` | Cálculo manual de la regresión de un grupo |

## Cómo ejecutarlo

Los pasos salen del código y no se volvieron a probar. Hacen falta Python 2 y NumPy.

```bash
python2 principal.py
```

El caso que se evalúa está escrito en `main()`. Para probar otro se cambian los doce valores o se activa una de las llamadas comentadas, que anotan el diagnóstico esperado.

## Limitaciones

- El documento no reporta resultados de este prototipo, y varias de sus enfermedades no están entre las once del trabajo.
- Los pesos y los datos de las regresiones están escritos en el código, sin indicar su origen.
- Giardiasis y parvovirosis tienen el mismo valor de referencia, así que la regresión no las distingue.
- Los comentarios del autor señalan casos con porcentajes bajos y un criterio de desempate pendiente.
- El código no corre en Python 3 y no hay pruebas automáticas.

## Licencia

El repositorio no declara licencia.
