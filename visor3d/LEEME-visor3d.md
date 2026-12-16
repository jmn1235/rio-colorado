# Visor 3D de avance de obra — Dúplex Río Colorado (carpeta `visor3d/`)

Este archivo explica cómo funciona el visor, para integrarlo a la web de gestión.

## Qué es
Un visor web (three.js, sin dependencias externas salvo Firebase) del modelo 3D completo de los 4 dúplex:
estructura de CYPE, arquitectura de SketchUp e instalaciones.
Cada elemento 3D pertenece a un **ítem del modelo** (columna 1 de la tabla de abajo).
El % de avance de cada ítem pinta como "ejecutado" esa proporción de sus elementos, en orden de obra
(revoques y pintura van de arriba hacia abajo).

## Archivos
- `index.html`: el visor completo (HTML + JS en un solo archivo).
- `three-bundle.js`: three.js empaquetado.
- `*.glb`: geometría del modelo. `*.json`: metadatos de cada elemento (`[id, ítem, nombre, piso, volumen, descripción]`).
- `modelos.json`: qué `.glb` carga cada parte del modelo (rutas relativas).

No hace falta build: alcanza con copiar la carpeta tal cual a `rio-colorado/visor3d/`.
Queda servido en `https://jmn1235.github.io/rio-colorado/visor3d/`.

## Cómo se actualiza el avance (objetivo)
El visor tiene dos modos de ver el avance, que el usuario elige en el panel lateral:

1. **Según certificación** (por defecto cuando está vinculado). Lee de Firestore, con el mismo proyecto Firebase
   (`riocolorado-1561b`) y la misma raíz (`proyectos/rio-colorado`), estas colecciones y documentos:
   `presupuesto`, `items` (cómputo), `certificados`, `config/estructura` y `config/modelo3d` (opcional).
   Con eso calcula el avance físico **con la misma lógica de la app**:
   - por ítem del cómputo: renglones de certificados aprobados, en orden cronológico;
   - por rubro: promedio de sus ítems ponderado por `moPresupUSD`; si el rubro no tiene ítems, usa `presupuesto.avance`.
   Ese % se aplica a todos los ítems del modelo asignados al rubro, y se actualiza en vivo con `onSnapshot`.
   En este modo los controles de esos ítems quedan bloqueados.
2. **A discreción**: el usuario mueve los % a mano para simular o mostrar escenarios.
   Esos valores se guardan **solo en el navegador** (localStorage `avanceRC`) y nunca se escriben en Firestore.

El visor **solo lee** Firestore: no escribe nada en la base de la app.

### Sesión
El visor usa la app Firebase por defecto (`initializeApp(config)` sin nombre).
Servido desde el mismo origen que la web (`jmn1235.github.io`), toma la sesión de Google que ya está abierta en la app,
y si recordó el vínculo (`localStorage.vinculoWeb = "1"`) se vincula solo al abrir.
Si no hay sesión, el botón "Vincular con la web de gestión" abre el login de Google con popup.
Las reglas de Firestore tienen que permitir leer esas colecciones a los usuarios autorizados (administrador y visor).

### Asignación ítem del modelo → rubro
Por defecto está en la constante `MACROS` de `index.html` (tabla de abajo). La web la puede **sobrescribir sin tocar el visor**
con un documento `proyectos/rio-colorado/config/modelo3d`:
```json
{ "mapa": { "escal": "Losa alivianada", "seco": "Mampostería restante", "aa": "" } }
```
`clave del ítem del modelo → nombre exacto del rubro`. Con `""` el ítem queda sin vincular.
La comparación de nombres ignora mayúsculas, tildes y flechas.

### Vínculo más fino, por ítem del cómputo (opcional)
Si un documento de `items` (cómputo) tiene el campo `modelo3d: ["bases", "basesesc"]`, esos ítems del modelo toman el avance
**de ese ítem del cómputo** en lugar del avance del rubro. Si varios ítems del cómputo apuntan al mismo ítem del modelo,
se promedian ponderados por `moPresupUSD`.

### Orden y nombres de macrorubros
Si existe `config/estructura.macrorubros`, el panel del visor usa ese orden y esos nombres.

## Ítems del modelo y rubro asignado por defecto
| clave | ítem del modelo | rubro por defecto |
|---|---|---|
| bases | Bases de fundación | Fundaciones |
| troncos | Troncos de columna | Columnas Fund → PB |
| vfund | Vigas de fundación | Vigas de PB |
| basesesc | Fundaciones de escaleras | Fundaciones |
| colpb | Columnas planta baja | Columnas PB → Entrepiso |
| muropb | Mampostería portante PB | Mampostería portante PB |
| v290 | Vigas nivel +2.90 | Vigas de entrepiso |
| vig | Viguetas pretensadas +2.90 | Losa alivianada |
| bov | Bovedillas EPS +2.90 | Losa alivianada |
| l290 | Capa de compresión +2.90 | Losa alivianada |
| mepb | Mampostería exterior PB | Mampostería restante |
| mipb | Mampostería interior PB | Mampostería restante |
| colpa | Columnas planta alta | Columnas Entrepiso → Cubierta |
| muropa | Mampostería portante PA | Mampostería portante PA |
| v560 | Vigas nivel +5.60 | Vigas en nivel de cubierta |
| colsup | Columnas sobre +5.60 | Columnas Cubierta → Tanque |
| v700 | Vigas nivel +7.00 | Vigas en nivel de tanque elevado de agua |
| l700 | Losa de tanque (nivel +7.00) | Losas macizas de tanques de agua |
| mepa | Mampostería exterior PA | Mampostería restante |
| mipa | Mampostería interior PA | Mampostería restante |
| mesup | Parapetos y tímpanos | Mampostería restante |
| metal | Estructura metálica de techo | Cubierta metalica |
| chapas | Chapas de cubierta | Cubierta metalica |
| zing | Babetas y zinguerías | Cubierta metalica |
| escal | Escaleras | (sin rubro) |
| cielpb | Cielorrasos PB | Cielorrasos |
| cielpa | Cielorrasos PA | Cielorrasos |
| contpb | Contrapiso PB | Contrapisos |
| carppb | Carpeta de nivelación PB | Carpetas de nivelacion |
| carppa | Carpeta de nivelación PA | Carpetas de nivelacion |
| pisopb | Pisos PB | Pisos y revestimientos |
| pisopa | Pisos PA | Pisos y revestimientos |
| umbr | Umbrales y antepechos | Pisos y revestimientos |
| vent | Ventanas | Carpinterías |
| puert | Puertas | Carpinterías |
| herr | Herrería | Herrería |
| cerco | Cercos | Obras exteriores |
| medi | Medianeras | Mampostería restante |
| solext | Solados exteriores y parquización | Obras exteriores |
| otros | Remates y otros | Obras exteriores |
| rgPB | Revoque grueso PB | Revoque grueso |
| rfPB | Revoque fino PB | Revoque fino |
| rgPA | Revoque grueso PA | Revoque grueso |
| rfPA | Revoque fino PA | Revoque fino |
| rgSUP | Revoque grueso parapetos y tímpanos | Revoque grueso |
| rfSUP | Revoque fino parapetos y tímpanos | Revoque fino |
| pintI | Pintura interior | Pintura |
| pintE | Pintura exterior | Pintura |
| aa | Equipos de aire acondicionado | (sin rubro) |
| clo | Desagües cloacales PA | Instalación sanitaria |
| clopb | Desagües cloacales PB | Instalación sanitaria |
| elpb | Instalación eléctrica PB | Instalación eléctrica |
| elpa | Instalación eléctrica PA | Instalación eléctrica |
| eltab | Tableros eléctricos | Instalación eléctrica |
| eps | Telgopor para embutir cañerías | Instalación eléctrica |
| plu | Desagües pluviales | Instalación sanitaria |
| can | Canaletas y embudos | Instalación sanitaria |
| seco | Tabiques de construcción en seco 20 cm | (sin rubro) |
| ciels | Cielorraso suspendido bajo baños | Cielorrasos |
| tanque | Tanques de agua 1500 L | Instalación sanitaria |
| mesada | Mesadas de cocina | Artefactos y grifería |
| artef | Artefactos sanitarios | Artefactos y grifería |
| mueb | Muebles | (sin rubro) |
| rop | Roperos y vestidor | (sin rubro) |

