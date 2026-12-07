# Dashboard de Atención Hospitalaria en Power BI

Proyecto final de la carrera de **Data Analytics** (Coderhouse).
Tablero interactivo para que la dirección de una red de salud siga el volumen de atención, los costos, la cobertura y la calidad del servicio, con filtros por sede, especialidad, diagnóstico y período.

**Autora:** Romina Belén Vögeli

## Vista previa

**Atención Hospitalaria**

![Página Atención Hospitalaria](capturas/atencion-hospitalaria.png)

**Especialidades**

![Página Especialidades](capturas/especialidades.png)

**Pacientes**

![Página Pacientes](capturas/pacientes.png)

**Diagnósticos**

![Página Diagnósticos](capturas/diagnosticos.png)

**Modelo de datos**

![Modelo de datos en esquema estrella](capturas/modelo-de-datos.png)

## Problema de negocio

La red de salud tiene sedes en varias provincias de Argentina (hospitales públicos, clínicas y sanatorios privados y centros de salud) y necesita una vista única de su actividad. El tablero busca responder:

- ¿Cuántas atenciones se realizan y cómo evolucionan en el tiempo?
- ¿Qué especialidades y sedes concentran más actividad y costo?
- ¿Cuánto del costo cubre la obra social y cuánto paga el paciente?
- ¿Cómo se relacionan la gravedad del diagnóstico, los reingresos y las derivaciones?
- ¿Qué nivel de satisfacción reportan los pacientes?

Hipótesis de trabajo: el costo crece con la gravedad del diagnóstico; urgencias e internaciones son más largas y costosas; la cobertura varía según el tipo de obra social; la tasa de reingreso depende de la especialidad y la gravedad; y el tipo de atención difiere según el tipo de sede.

## Datos

Datos ficticios, estructurados como un modelo estrella en `Dataset_Hospital.xlsx`:

| Tabla | Registros | Contenido |
|---|---|---|
| Hechos_Atenciones | 3.300 | Una fila por atención: tipo, estado, duración, días de internación, costo, cobertura, reingreso, derivación y satisfacción |
| Dim_Paciente | 1.800 | Género, edad, grupo etario, provincia, ciudad y obra social |
| Dim_Medico | 45 | Especialidad, matrícula, años de experiencia y sede |
| Dim_Especialidad | 12 | Especialidad y área asistencial |
| Dim_Diagnostico | 15 | Código estilo CIE-10, categoría clínica y gravedad |
| Dim_Sede | 6 | Nombre, ciudad, provincia y tipo de institución |
| Dim_ObraSocial | 6 | Obra social o prepaga y tipo de cobertura |
| Dim_Fecha | 1.096 | Calendario 2023–2025 |

El archivo incluye una hoja *Diccionario_Datos* con la descripción de cada campo.

## Qué incluye el modelo

- **Esquema estrella** con relaciones uno a muchos entre las dimensiones y la tabla de hechos.
- **Más de 35 medidas DAX** organizadas en carpetas: financieras (costo total y promedio, monto cubierto, monto a cargo del paciente), de volumen (atenciones, pacientes únicos, médicos activos, cancelaciones), de calidad (satisfacción, tasa de reingreso a 30 días, tasa de derivación, % de diagnósticos graves), operativas (duración promedio, días de internación) y de análisis temporal (año actual vs. año anterior, variación interanual, costo acumulado del año).
- Patrones DAX como `VAR`/`RETURN`, `SWITCH(TRUE())`, `RANKX`, `SAMEPERIODLASTYEAR` y `TOTALYTD`.

## Páginas del tablero

1. **Portada** y **Glosario**, con navegación entre páginas.
2. **Atención Hospitalaria:** KPI de atenciones, costo promedio, tasa de reingreso y satisfacción; atenciones por % de cobertura; atenciones del año por ciudad; monto a cargo del paciente por ciudad; filtro por sede.
3. **Especialidades:** médicos activos, especialidad de mayor costo y experiencia promedio; atenciones por médico y experiencia promedio según especialidad; detalle por profesional.
4. **Pacientes:** atenciones por paciente, pacientes únicos, atenciones completadas y canceladas; ticket promedio por paciente; comparación interanual por ciudad.
5. **Diagnósticos:** atenciones con diagnóstico grave, % de diagnósticos graves y tasa de derivación; atenciones por diagnóstico; filtros por año y gravedad.
6. **Tooltips personalizados** que muestran médicos activos vs. registrados y pacientes atendidos vs. registrados al pasar el mouse.

## Indicadores principales

| Indicador | Valor |
|---|---|
| Total de atenciones | 3.300 |
| Costo promedio por atención | $64.180 |
| Tasa de reingreso a 30 días | 8,8 % |
| Satisfacción promedio (1 a 5) | 2,97 |
| Diagnósticos graves | 12,8 % |
| Tasa de derivación | 16,5 % |
| Especialidad de mayor costo | Psiquiatría |

## Herramientas

Power BI Desktop · Power Query · DAX · Excel

## Cómo abrirlo

1. Descargar `Dataset_Hospital.pbix` y `Dataset_Hospital.xlsx`.
2. Abrir el `.pbix` con [Power BI Desktop](https://www.microsoft.com/es-es/power-platform/products/power-bi/desktop) (gratis, para Windows).
3. Si pide reconectar los datos, ir a *Transformar datos → Configuración de origen de datos* y apuntar al Excel descargado.

## Archivos

| Archivo | Contenido |
|---|---|
| `Dataset_Hospital.pbix` | Tablero de Power BI |
| `Dataset_Hospital.xlsx` | Datos de origen y diccionario de datos |
| `Documentacion_Dashboard_Hospital.docx` | Documentación técnica: objetivos, hipótesis, metodología, medidas y diccionario de datos |
| `capturas/` | Imágenes de las páginas del tablero |
