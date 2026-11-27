# Rutas Puebla

## 1. Descripción del proyecto

**Rutas Puebla** es una plataforma web diseñada para consultar y administrar información sobre las paradas del transporte público en Puebla. Su objetivo es facilitar la organización de los puntos de ascenso y descenso, permitiendo conocer su ubicación, las rutas relacionadas y su estado actual.

La plataforma cuenta con un panel principal, un directorio de paradas, un mapa interactivo y un apartado de actividad reciente. Su interfaz permite visualizar la información de manera clara y realizar operaciones de registro, consulta, edición y eliminación.

## 2. Objetivo

Desarrollar una herramienta que facilite la administración y consulta de paradas del transporte público, proporcionando información organizada sobre sus ubicaciones, colonias, municipios, rutas y disponibilidad.

## 3. Funcionalidades principales

### Panel principal
Presenta un resumen general de la información registrada en el sistema mediante indicadores:

- Total de paradas registradas.
- Cantidad de rutas identificadas.
- Número de paradas activas.
- Total de colonias cubiertas.

También muestra un mapa con las ubicaciones registradas, paradas destacadas y accesos rápidos a las funciones principales.

### Directorio de paradas
Permite consultar y administrar los registros de las paradas.

Sus funciones son:

- Registrar nuevas paradas.
- Consultar los datos de cada parada.
- Editar información existente.
- Eliminar registros.
- Buscar por nombre, colonia o ruta.
- Filtrar las paradas por su estado: activas o inactivas.

Cada registro contiene los siguientes datos:

| Campo | Descripción |
|---|---|
| Identificador | Código único de la parada. |
| Nombre | Nombre asignado a la parada. |
| Colonia | Zona donde se encuentra. |
| Municipio | Municipio correspondiente. |
| Latitud | Coordenada geográfica. |
| Longitud | Coordenada geográfica. |
| Rutas | Rutas de transporte relacionadas. |
| Estado | Indica si la parada está activa o inactiva. |

### Mapa interactivo
Permite visualizar geográficamente las paradas registradas en Puebla.

- Cada parada se representa mediante un marcador.
- Al seleccionar un marcador se muestra información del lugar.
- Se pueden consultar el nombre, la colonia, las rutas y el estado.
- Es posible localizar una parada desde el directorio.
- Incluye una opción para visualizar todas las ubicaciones.

El mapa utiliza Leaflet y los mapas de OpenStreetMap.

### Actividad reciente
Muestra los movimientos realizados en el directorio, por ejemplo:

- Registro de una nueva parada.
- Actualización de información.
- Eliminación de una parada.

Esto permite consultar los últimos cambios realizados dentro de la plataforma.

## 4. Tecnologías utilizadas

- **HTML5:** estructura y organización del contenido.
- **CSS3:** diseño visual, colores, distribución, animaciones y adaptación de la interfaz.
- **JavaScript:** funcionamiento de los botones, formularios, búsquedas, filtros y administración de registros.
- **Leaflet:** biblioteca utilizada para implementar el mapa interactivo.
- **OpenStreetMap:** proveedor de información cartográfica.
- **LocalStorage:** almacenamiento de los registros en el navegador.

## 5. ¿Cómo funciona el sistema?

### Registro de una parada

1. Ingresar al apartado **Directorio de paradas**.
2. Seleccionar el botón **Nueva parada**.
3. Completar el formulario con el nombre, colonia, municipio, coordenadas y rutas.
4. Seleccionar si la parada estará activa o inactiva.
5. Guardar el registro.

Una vez guardada, la parada aparece en el directorio y se actualizan los indicadores del panel principal y los marcadores del mapa.

### Edición de una parada

1. Localizar el registro dentro del directorio.
2. Seleccionar el botón de edición.
3. Modificar los campos necesarios.
4. Guardar los cambios.

La información actualizada se refleja en las secciones correspondientes.

### Eliminación de una parada

1. Buscar la parada que se desea eliminar.
2. Seleccionar el botón de eliminación.
3. Confirmar la acción.

Después de confirmar, el registro deja de aparecer en el directorio y en el mapa.

### Búsqueda y filtros

El directorio cuenta con un campo de búsqueda que permite localizar registros por nombre, colonia o ruta. También incluye un filtro para mostrar todas las paradas, únicamente las activas o solamente las inactivas.

## 6. Almacenamiento de información

El sistema utiliza **LocalStorage** para conservar los registros realizados desde el navegador.

La información se guarda mediante una clave denominada:

`rutasPuebla:paradas`

Cuando se vuelve a abrir la página en el mismo navegador, el sistema recupera los registros guardados y los muestra nuevamente.

Los registros iniciales permiten visualizar ejemplos de paradas ubicadas en diferentes zonas de Puebla y San Andrés Cholula.

## 7. Instalación y ejecución

Para utilizar Rutas Puebla, sigue estos pasos:

1. Descargar el archivo `rutas_puebla_profesional.html`.
2. Guardarlo en una carpeta de tu computadora.
3. Localizar el archivo.
4. Abrirlo con Google Chrome o cualquier navegador compatible.
5. Esperar a que carguen los elementos de la página.

Se recomienda contar con conexión a Internet para visualizar correctamente el mapa y sus elementos cartográficos.

## 8. Organización de la interfaz

La plataforma está dividida en cuatro secciones principales:

| Sección | Función |
|---|---|
| Resumen | Presenta los indicadores y la información general. |
| Directorio de paradas | Permite registrar, buscar, editar y eliminar paradas. |
| Mapa de rutas | Muestra las ubicaciones geográficas. |
| Actividad reciente | Presenta los últimos movimientos realizados. |

## 9. Consideraciones

- Los datos de las paradas pueden modificarse desde el directorio.
- Las coordenadas deben introducirse correctamente para mostrar la ubicación adecuada.
- Las rutas se pueden registrar separadas por comas.
- La información guardada se conserva en el navegador donde se realizaron los cambios.
- El mapa necesita conexión a Internet para cargar los recursos de OpenStreetMap.

## 10. Autoría

**Proyecto:** Rutas Puebla  
**Área:** Desarrollo de Software  
**Tecnologías:** HTML, CSS y JavaScript  
**Propósito:** Organización y consulta de información de paradas del transporte público en Puebla.