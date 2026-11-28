> [!WARNING]
> **Esta ontología está DEPRECADA** desde noviembre de 2026 y ya no se mantiene (tanto la versión 1.0 como la candidata v1.1-rc de este repositorio).
> Ha sido sustituida por la **[Ontología EDINT de Agenda](https://edint.es/def/agenda)** ([repositorio](https://github.com/EDINT-Ontologia/edint-ontologia-agenda)), desarrollada en el Espacio de Datos de Territorios Inteligentes (EDINT) promovido por la FEMP y basada en schema.org.
> Las URIs `http://vocab.linkeddata.es/datosabiertos/def/cultura-ocio/agenda#` se mantienen por compatibilidad, pero se recomienda usar la nueva ontología en nuevas publicaciones y migrar los datos existentes.
>
> **This ontology is DEPRECATED** and no longer maintained. It has been superseded by the [EDINT Agenda ontology](https://edint.es/def/agenda).

# cultura-ocio-agenda-eventos-actividades
Este repositorio contiene el material relacionado con el vocabulario sobre  la descripción de eventos pertenecientes a la agenda cultural de una ciudad, que se identifica (y publica) en la siguiente URI:

http://vocab.linkeddata.es/datosabiertos/def/cultura-ocio/agenda

La primera versión de este vocabulario fue publicada en marzo del año 2015. El historial de cambios, así como los issues que se generaron para esta primera versión, fueron gestionados en el repositorio general sobre datos abiertos que se encuentra en https://github.com/opencitydata/vocabularios-datos-abiertos, y que se encuentra en estado *deprecated*, dado que posterioremente se decidió crear un repositorio en GitHub por cada uno de los vocabularios con los que se estaba trabajando, por comodidad.

Por tanto, se pretende con esto llevar un control de cambios entre versiones.

### Lista de cambios:
* [10/03/2018] Actualización de referencias a las URIs donde se encuentra publicada la última versión.
* [07/05/2018] Aceptado pull request de OnToology para la generación de documentación [[OnToology update #2]](https://github.com/opencitydata/cultura-ocio-agenda-eventos-actividades/pull/2)
* [16/05/2018] Documentación regenerada a la última versión y añadidos ejemplos de uso.
* [24/03/2022] Comienzo de la actualización a la versión 1.1, con nuevos patrones
* [20/05/2022] Versión 1.1, realizada en el contexto de un Trabajo Fin de Grado de la ETSI Informáticos (se adjuntará documento cuando esté disponible)

La versión 1.0 de este vocabulario (v1.0) está siendo utilizada en el contexto de la actuación sobre datos abiertos del proyecto "Plataforma de Gobierno Abierto, Colaborativa e Interoperable" (https://www.ciudadesabiertas.es/). Dentro de los objetivos específicos de este proyecto no se encuentra el desarrollo, actualización o validación de este vocabulario, aunque no se descarta que puedan realizarse cambios cuando los conjuntos de datos correspondientes tengan que ser expuestos por medio de la API de datos abiertos que se está desarrollando en el proyecto.


## Historia

La selección de este vocabulario como prioritario para este repositorio se remonta a la iniciativa OjoAlData100, que identificó los siguientes campos relevantes:

### Núm
13
### Clasificación NTI
Cultura y ocio
### Clasificación NTI (Descripción)
Tiempo libre
### Conjunto de datos
Agenda de Actividades (se unifica en una agenda todo) incluyendo cursos y cursos deportivos
### Comentarios
Definido en norma UNE 178301:2015, haciendo referencia al vocabulario http://vocab.linkeddata.es/datosabiertos/def/cultura-ocio/agenda
### Valor (De 1 peor a 5 mejor)
5
### Descripción
Cualquier tipo de eventos que se produzcan en la ciudad, con sus datos de comienzo, fin, participantes, etc.
### Ejemplo
http://datos.alcobendas.org/dataset/agenda
 
 http://www.datosabiertos.jcyl.es/web/jcyl/set/es/calendario/agenda_cultural/1284272830453
 
 http://www.zaragoza.es/api/recurso/cultura-ocio/evento-zaragoza/76958
### Campos minimos
Título, Descripción, Temática, Organismo que lo promueve, Entidades colaboradoras, Tipo de evento, Fecha de inicio, Hora de inicio, Fecha de fin, Hora de fin, Lugar de celebración - Equipamiento, Dirección, Localidad, Colectivo destinatario - Tipo de público, Requisitos previos participantes, Precio, Forma de inscripción, Lugar de inscripción, Accesible, Número máximo de participantes
### Tamaño de ciudad
Indiferente
### Tipo ciudad (costa, montaña, capital de provincia, …etc)
Todas
### Frec. Actualización minima
Diaria (como mínimo)
Tiempo real (recomendado)
### Histórico relevante
Sí (por ejemplo, para comparar agendas previas). El histórico tiene poco valor de reutilización, pero mucho de comparación
### Afectado LOPD
No

