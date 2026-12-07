# Sistema integrado — Gabinetes Eléctricos del Bajío

Proyecto final P3 · Análisis de Procesos de la Industria · Universidad La Salle Bajío.

Integra tres módulos con persistencia en CSV:

| Módulo | Archivo | CSV |
| --- | --- | --- |
| P1 Inventario de materia prima | `sistema/inventario.py` | `inventario.csv` |
| P2 Pedidos y logística (Rutas del Bajío) | `sistema/pedidos.py` | `clientes.csv`, `rutas.csv`, `pedidos.csv` |
| P3 Producción y calidad | `sistema/produccion.py` | `estaciones.csv`, `lista_materiales.csv`, `ordenes.csv` |

## Ejecutar (Windows, PowerShell)

```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python demo.py
pytest -v
```

`demo.py` copia `datos/` a `corrida/` y recorre el pedido PED-0101 desde la verificación de
inventario hasta la entrega. Los datos originales no se modifican.

Para la evidencia del Anexo B:

```
pytest -v > resultados_pytest.txt
python demo.py > corrida_demo.txt
```

## Estructura del sistema

El proyecto está organizado en tres módulos principales:

- **Inventario:** administra las materias primas y sus existencias.
- **Pedidos y logística:** gestiona clientes, pedidos y rutas de entrega.
- **Producción y calidad:** administra las órdenes de producción, estaciones y controles de calidad.

## Pruebas del sistema

El proyecto incluye pruebas automatizadas mediante pytest para verificar el funcionamiento de los módulos y sus operaciones.

## Persistencia de datos

La información del sistema se almacena mediante archivos CSV, permitiendo conservar los registros entre ejecuciones.
