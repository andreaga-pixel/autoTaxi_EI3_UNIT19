# AutoTaxi – Gestor de solicitudes y rutas

Sistema que registra solicitudes de taxi, las ordena por prioridad y busca
la ruta más corta de cada una en un mapa.

**Autora:** Andrea Gutiérrez Arcas
**Asignatura:** Unit 19 – Data Structures and Algorithms

## Cómo funciona

1. **Registro:** se comprueban los datos y la solicitud entra en la cola.
2. **Ordenación:** el lote se ordena por prioridad (el número más bajo va
   primero). Si hay empate, va antes la que llegó antes.
3. **Búsqueda:** se saca cada solicitud y se busca su ruta más corta con BFS.
4. **Resultado:** la solicitud guarda su estado final.

| Estado | Significado |
|---|---|
| PENDING | Está en la cola, esperando |
| HANDLED | Tiene ruta y se ha atendido |
| UNRESOLVED | Se buscó, pero no existe ninguna ruta |
| INVALID | El origen o el destino está fuera del mapa o sobre un obstáculo |

Si una solicitud falla, el programa sigue con la siguiente.

## Estructuras y algoritmos

| Pieza | Para qué sirve |
|---|---|
| Diccionario (`dict`) | Guarda todas las solicitudes y evita IDs repetidos |
| Cola (`deque`) | Entrega las solicitudes pendientes una a una |
| Inserción | Ordena el lote por prioridad y llegada |
| BFS | Encuentra una ruta con el menor número de movimientos |

## Operaciones de la cola

| Método | Qué hace | Coste |
|---|---|---|
| `enqueue(datos)` | Registra una solicitud | O(1) esperado |
| `find(id)` | Busca una solicitud por su ID | O(1) esperado |
| `list_pending()` | Lista las pendientes | O(n) |
| `list_all()` | Lista todas las registradas | O(n) |
| `reorder_pending(lote)` | Acepta el lote ya ordenado | O(n) |
| `dequeue()` | Saca la siguiente | O(1) |
| `is_empty()` | Dice si quedan pendientes | O(1) |

## Estructura del proyecto

```
autoTaxi_EI2_UNIT19/
├── autotaxi/
│   ├── models.py          Ficha de la solicitud y sus estados
│   ├── errors.py          Errores del sistema
│   ├── validation.py      Comprobaciones de los datos
│   ├── request_queue.py   Cola y registro de solicitudes
│   ├── ordenacion.py      Ordenación por inserción
│   ├── mapa.py            Carga y consulta de mapas
│   ├── busqueda.py        Búsqueda de rutas (BFS)
│   ├── gestor.py          Une todo y procesa el lote
│   ├── mapas/             Los 10 mapas del profesor (CSV)
│   └── original/          Código original del profesor
├── demo.py                Demostración de la cola
├── demo_ei3.py            Demostración del sistema completo
├── pruebas.py             8 pruebas de la cola
├── prueba_ordenacion.py   6 pruebas de la ordenación
├── pruebas_ei3.py         16 pruebas del sistema completo
├── prueba_rapida.py       Los 5 casos del código original, con mi búsqueda
├── medicion.py            Mediciones de tiempo y memoria
└── README.md
```

## Cómo ejecutarlo

Requisitos: **Python 3.10 o superior**. No hace falta instalar nada.

Desde la carpeta del proyecto:

```
python demo_ei3.py
```

Para repetir las pruebas:

```
python pruebas.py
python prueba_ordenacion.py
python pruebas_ei3.py
```

Para repetir las mediciones:

```
python medicion.py
```

## Origen del código

- La búsqueda parte del código del profesor Farian Rodriguez, que se
  conserva en `autotaxi/original/main.py`.
- El desarrollo ha contado con apoyo de herramientas de IA. La declaración
  completa está en el informe.