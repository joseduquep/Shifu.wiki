# Sprint 1 - Plan de Negocios, Implementación, Casos de Prueba, Calidad del Software y Desarrollo del MVP

Este documento corresponde al **Sprint 1** Plan de Negocios, Implementación, Casos de Prueba, Calidad del Software y Desarrollo del MVP.  

---

## Índice

1. [Resumen Ejecutivo](#sección-1-resumen-ejecutivo)  
2. [Descripción del Negocio](#sección-2-descripción-del-negocio)  
3. [Análisis del Mercado](#sección-3-análisis-del-mercado)  
4. [Producto o Servicio](#sección-4-producto-o-servicio)  
5. [Implementación](#sección-5-implementación)  
6. [Casos de Prueba](#sección-6-casos-de-prueba)  
7. [Calidad del Software](#sección-7-calidad-del-software)  
8. [Desarrollo MVP V1](#sección-8-desarrollo-mvp-v1)  
9. [Meetings](#sección-9-meetings)  
10. [Retrospective](#sección-10-retrospective)  

---

## Sección 1. Resumen Ejecutivo
*(Por completar en este sprint. Incluir propuesta de valor y descripción breve del negocio.)*

---

## Sección 2. Descripción del Negocio
*(Por completar en este sprint. Incluir historia, antecedentes, misión, visión y valores.)*

---

## Sección 3. Análisis del Mercado

**Investigación de mercado**

En la actualidad, la Universidad EAFIT cuenta con una sección de profesores en su página web. Sin embargo, esta sección incluye únicamente a los docentes de planta, dejando por fuera a los de cátedra, quienes representan una parte importante del cuerpo académico. Además, la información que se muestra está limitada a la formación académica (pregrado, maestría, doctorado) y la institución donde estudiaron, sin ofrecer detalles adicionales como experiencia docente, áreas de interés, proyectos de investigación o disponibilidad de horarios.

Al analizar referentes externos, se observa que universidades de prestigio como Los Andes, Harvard y el MIT disponen de directorios más completos, que incluyen publicaciones académicas, líneas de investigación e incluso algunos intereses personales de los docentes. No obstante, esta información sigue siendo principalmente institucional y académica.

En el ámbito internacional, plataformas como RateMyProfessor han tenido gran acogida en países como Estados Unidos, permitiendo a los estudiantes compartir experiencias sobre los profesores. Sin embargo, este tipo de aplicaciones presenta limitaciones importantes: carecen de información académica oficial y, en muchos casos, dependen de opiniones subjetivas.

En este contexto, se identifica una oportunidad clara: no existe en EAFIT una plataforma centralizada que brinde información confiable y completa sobre todos los docentes (planta y cátedra), con un enfoque académico e institucional, pero sin abrir espacio a comentarios o calificaciones que puedan afectar la percepción de los profesores. De esta manera, el proyecto busca llenar ese vacío, ofreciendo un perfil más cercano e integral de los docentes para que los estudiantes cuenten con información clara al momento de elegir sus clases.


**Segmentación del Mercado**

El mercado se segmenta principalmente en:

_Estudiantes actuales de pregrado y posgrado_

* Necesitan información clara y organizada sobre los profesores para tomar decisiones informadas al momento de matricular materias, y realizar la selección de horario.

* Se interesan en conocer formación académica, disponibilidad de horarios, áreas de interés y estilo de enseñanza.

_Nuevos estudiantes_

* Están ingresando a la universidad y buscan orientación inicial sobre los docentes que impartirán las materias.

* Esta información les permite familiarizarse más rápido con el entorno académico y planear mejor su trayectoria.

_Profesores (planta y cátedra)_

* Obtienen un espacio digital para proyectar su perfil académico e intereses de manera más amplia y accesible.

* Especialmente valioso para los docentes de cátedra, quienes actualmente no aparecen en la página oficial de EAFIT.

_Áreas administrativas de la universidad_

* La plataforma representa la recopilación y consolidación del trabajo realizado por las áreas administrativas a lo largo de los años, quienes han buscado ejecutar un sistema similar, pero que, debido a limitaciones de tiempo y a la necesidad de atender otros procesos de mayor prioridad, este trabajo no ha podido implementarse de manera completa ni optimizada.

* La plataforma puede servir como un recurso complementario para mostrar la calidad del cuerpo docente, fortaleciendo la transparencia y atracción de nuevos estudiantes.


**Clientes objetivo**

El cliente objetivo principal es la Universidad EAFIT, y dentro de este contexto intervienen diversos actores, entre ellos: el área administrativa, que es la responsable de contratar y respaldar el desarrollo del proyecto. Para esta dependencia, la plataforma representa una herramienta institucional que mejora la organización y visibilidad de la información sobre los docentes, fortaleciendo la transparencia académica y optimizando los procesos de comunicación con la comunidad universitaria.

Dentro de este marco, se reconocen también como usuarios clave a los estudiantes de pregrado y posgrado, quienes requieren información más completa y accesible sobre los profesores para tomar decisiones académicas mejor fundamentadas. Actualmente, muchos de ellos dependen de canales informales como grupos de WhatsApp o recomendaciones entre compañeros, lo que evidencia la necesidad de una fuente oficial y confiable.

De manera complementaria, los nuevos estudiantes constituyen un grupo especialmente beneficiado, ya que contar con perfiles claros de los docentes facilita su adaptación al entorno académico y los ayuda a seleccionar asignaturas con mayor seguridad.

Por último, los profesores de planta y cátedra también se incluyen dentro del público de la plataforma, pues encuentran en ella un espacio para visibilizar su trayectoria académica y profesional. Esto es particularmente valioso en el caso de los docentes de cátedra, quienes actualmente no cuentan con un canal institucional que difunda su perfil.


**Análisis de competencia**

Análisis de competencia

El principal referente institucional en EAFIT es el directorio de profesores de planta disponible en la página oficial. Su fortaleza radica en la confiabilidad de la información, pues proviene directamente de la universidad; sin embargo, su alcance es limitado, ya que excluye a los docentes de cátedra y solo ofrece datos básicos de formación académica sin mostrar experiencia, intereses o detalles prácticos que faciliten la elección de materias.

En contraste, universidades como Los Andes, Harvard y MIT cuentan con directorios más completos, que incluyen publicaciones y proyectos de investigación. Estos perfiles refuerzan la seriedad académica de las instituciones y constituyen una de sus mayores fortalezas, aunque mantienen un enfoque estrictamente formal y académico, lo cual no responde a la necesidad de los estudiantes de contar con información cercana y práctica sobre sus profesores.

Finalmente, aplicaciones externas como RateMyProfessor representan otra forma de competencia. Su atractivo está en la participación estudiantil y la posibilidad de conocer experiencias de otros alumnos, pero presentan debilidades importantes: carecen de información oficial, dependen de opiniones subjetivas y, en ocasiones, pueden afectar injustamente la reputación de los docentes.

En este escenario, la propuesta se diferencia al combinar lo mejor de cada alternativa: mantiene la confiabilidad de la información institucional, amplía el alcance al incluir tanto a profesores de planta como de cátedra y evita la subjetividad de las opiniones al no permitir calificaciones ni comentarios. De esta manera, la plataforma se posiciona como una solución respetuosa, completa y accesible que responde a una necesidad aún no cubierta en el contexto local.


## Sección 4. Producto o Servicio

**Descripción del producto / servicio**
La plataforma es un sistema digital que centraliza la información de los profesores de EAFIT, incluyendo perfiles verificados con datos académicos, experiencia, materias impartidas y tiempo en la institución. Incorpora funciones de búsqueda avanzada y semántica con IA, resúmenes automáticos de perfiles y un dashboard administrativo con métricas de uso. Los estudiantes cuentan con registros básicos que permiten personalizar su experiencia, y la universidad mantiene control de la información mediante políticas de privacidad.

**Propuesta de valor**
La solución ofrece a la universidad una herramienta institucional confiable y transparente que integra tanto a profesores de planta como de cátedra. Para los estudiantes, representa un acceso rápido y organizado a información clave que fortalece su toma de decisiones académicas. Para los docentes, es un espacio de visibilidad profesional, y para la administración, una plataforma de gestión y proyección innovadora.

**Ciclo de vida del producto**
En su lanzamiento, la estrategia se enfocará en adopción y capacitación. Durante el crecimiento, se consolidará como fuente principal de consulta académica. En la madurez, se integrará plenamente en la vida universitaria, y en su renovación se actualizará con mejoras tecnológicas y nuevas funcionalidades que mantendrán su relevancia a largo plazo.



## Sección 5. Implementación

### Cronograma
El proyecto se organiza bajo la metodología ágil con entregas iterativas en sprints de dos semanas.  
Para el **Sprint 1** se priorizaron funcionalidades críticas que permiten habilitar el núcleo del sistema: registro de profesores y estudiantes, visualización de perfiles y gestión inicial de la información.

- **Semana 1,2:** Configuración de entornos, definición de arquitectura técnica y avance en FR01 (Registro profesor) y FR02 (Visualización de perfiles).  
- **Semana 3,4:** Desarrollo de FR06 (Registro estudiante) y FR07 (Gestión de cambios en perfil), pruebas unitarias e integración, y preparación de la demo para revisión.  

Este cronograma asegura que al final del sprint exista un MVP funcional que soporte la interacción básica entre profesores y estudiantes dentro de la plataforma.

### Hitos Clave
Los hitos definidos para el Release 1 son:  

1. **FR01 – Registro como profesor:** habilitación de cuentas verificadas para docentes.  
2. **FR02 – Visualización de perfiles de profesores:** interfaz inicial para consulta de información.  
3. **FR06 – Registro como estudiante:** acceso de usuarios aprendices con perfiles básicos.  
4. **FR07 – Gestión de cambios en perfiles:** capacidad de modificar y mantener la información actualizada.  

Estos hitos son **medibles, alcanzables y coherentes** con la visión del proyecto, garantizando que el producto evolucione de forma iterativa y controlada.

### Recursos Necesarios

- **Técnicos:**  
  - Repositorio en GitHub para control de versiones e issues.  
  - Herramienta de gestión para backlog y seguimiento de sprints.  
  - Entornos locales y despliegue inicial en servidor de pruebas.  

- **De gestión:**  
  - Reuniones  
  - Documentación centralizada en Wiki

---

## Sección 6. Casos de Prueba
*(Por completar en este sprint. Incluir diseño, criterios de aceptación, ejecución y reporte de errores.)*

---

## Sección 7. Calidad del Software
*(Por completar en este sprint. Incluir estándares de nombramiento, análisis estático y estrategia de branching.)*

---

## Sección 8. Desarrollo MVP V1
*(Por completar en este sprint. Incluir cumplimiento funcional y gestión técnica del desarrollo.)*

---

## Sección 9. Meetings
En esta sección se documentan las ceremonias del sprint con sus respectivas evidencias:  

<img width="1600" height="939" alt="image" src="https://github.com/user-attachments/assets/9193cf46-0df8-4042-a627-b763e0137a46" />

---

## Sección 10. Retrospective
En comparación con la entrega anterior, y siguiendo el feedback dado por las profesoras Liliana y Paola, el equipo implementó mejoras en:  

- **Organización del backlog:** mayor claridad en las prioridades y estimaciones más realistas.  
- **Comunicación interna:** Mejoramos mucho la comunicación entre nosotros, la asignación de tareas y la relación entre nosotros ahora es mas cercana, dinámica, amigable y como equipo.  
- **Gestión de tiempos:** asignación más precisa de esfuerzos, evitando sobrecarga en tareas individuales.  


---
