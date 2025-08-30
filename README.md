Natasja Jaramillo y Marcela Mora
Calidad De Software - Portafolio Técnico Grupal
Nuestra Propuesta de Valor
Somos un equipo de QA especializados en automatización de pruebas y aseguramiento de la calidad. Nuestro objetivo es garantizar la fiabilidad y eficiencia de los productos digitales para empresas innovadoras.

1. Investigación de Cliente: LATAM Airlines Group
Aquí está nuestro análisis técnico sobre por qué elegimos a LATAM Airlines como nuestro cliente objetivo.

Criterio	Justificación y Análisis
Valores y Propósito	LATAM se enfoca en conectar personas y simplificar los viajes. Sus valores giran en torno a la seguridad, la excelencia en el servicio y la sostenibilidad. Esto se alinea con un equipo de QA, que busca asegurar la calidad y fiabilidad de los productos para garantizar una experiencia de usuario fluida.
Productos Principales	Además de los servicios de vuelo, la empresa opera con una amplia gama de productos digitales: una aplicación móvil para gestión de reservas y check-in, la plataforma web de ventas, el programa de fidelidad LATAM Pass y sistemas de gestión de logística y carga. Estos productos, con alta interacción de usuario, requieren de un enfoque robusto en pruebas de software.
Tecnologías Utilizadas	LATAM trabaja con un stack tecnológico moderno. Utilizan lenguajes como Java y Python para el desarrollo de APIs y microservicios. Implementan bases de datos como PostgreSQL y DynamoDB, y despliegan sus servicios en la nube con Amazon Web Services (AWS). Su infraestructura también incluye herramientas de automatización como Jenkins y GitHub Actions.
Metodologías de Trabajo	La compañía ha adoptado metodologías ágiles como Scrum y Kanban para gestionar sus equipos y ciclos de desarrollo. Los equipos se organizan en "tribus" y "células" ágiles, lo que promueve una entrega continua y un enfoque iterativo en el desarrollo de sus productos digitales.
Enfoque en Innovación	LATAM invierte en innovación a través de su centro de tecnología y su compromiso con la experiencia del cliente. Exploran nuevas tecnologías para optimizar operaciones, como la automatización robótica de procesos (RPA) y la inteligencia artificial (IA) para predecir la demanda y personalizar la experiencia del cliente.

Aportes de Valor Concretos

Como equipo, podemos aportar valor a LATAM de las siguientes tres maneras:

Implementación de una Suite de Automatización para Flujos Críticos: Podemos diseñar y construir una suite de pruebas funcionales automatizadas con Selenium WebDriver y el patrón Page Object Model. Esto permitirá la ejecución de pruebas de regresión en los flujos de usuario más importantes (como check-in, reserva y gestión de vuelos), reduciendo drásticamente el tiempo de ciclo y la detección tardía de defectos.

Establecimiento de Pruebas de Calidad Continua en APIs: Dada la arquitectura de microservicios de LATAM, podemos integrar pruebas de API (usando REST Assured) en sus pipelines de CI/CD (Jenkins). Esto asegurará la estabilidad y el correcto funcionamiento de las APIs clave, previniendo errores de integración antes de que lleguen a la interfaz de usuario.

Mejora de la Colaboración con BDD: Podemos introducir un enfoque BDD (Behavior-Driven Development) para alinear a los equipos de negocio, desarrollo y QA. Al utilizar Gherkin para escribir escenarios de prueba en un lenguaje natural, facilitaremos una comunicación más clara y nos aseguraremos de que todos los desarrollos cumplan con los requisitos del negocio desde el inicio.

Preguntas Relevantes para el Cliente

Estas son tres preguntas estratégicas que demuestran interés y proactividad:

"Dado el volumen de productos digitales que manejan (app móvil, web, etc.), ¿cuál consideran que es el mayor desafío en su proceso actual de QA para garantizar la calidad en cada entrega?"

"Han adoptado metodologías ágiles como Scrum y utilizan herramientas de CI/CD como Jenkins. ¿Cómo se integran actualmente los equipos de QA y desarrollo para asegurar una entrega continua de código de alta calidad?"

"Con el objetivo de mejorar la experiencia del cliente, ¿están evaluando nuevas tecnologías o frameworks de automatización? ¿Hay alguna funcionalidad específica, como el programa de fidelidad LATAM Pass, en la que buscan automatizar pruebas de manera más profunda?"

2. Nuestra Metodología de Trabajo en Equipo
Como equipo, nos centramos en la organización, colaboración y comunicación para asegurar un desarrollo de proyecto fluido y eficiente. Aplicamos una metodología ágil adaptada a las necesidades de nuestro grupo.

Planificación inicial: Definimos roles principales para cada integrante y establecimos objetivos claros con tiempos de entrega realistas para cada tarea.

Comunicación y Coordinación: Mantuvimos una comunicación constante y fluida mediante herramientas digitales. Realizamos reuniones breves y periódicas para revisar avances, resolver dudas y reasignar tareas.

Desarrollo Colaborativo: Cada integrante del equipo se encargó de un componente específico de los proyectos. El trabajo era revisado exhaustivamente antes de ser fusionado, asegurando la calidad del producto final.

Cierre y Retroalimentación: Al finalizar el proyecto, realizamos una retrospectiva grupal para identificar nuestros principales aprendizajes, reconocer nuestras fortalezas como equipo y detectar áreas de mejora para futuros proyectos.

3. Proyectos Representativos
Aquí están nuestros 5 proyectos seleccionados, cada uno con su documentación detallada en la carpeta proyectos/.

MediGuard API: Este proyecto consiste en una suite automatizada de control de calidad para la API REST de MediPlus. Mediante herramientas como REST Assured y Apache JMeter, se validan los aspectos funcionales, de seguridad y de rendimiento de la API. Las pruebas automatizadas revelaron vulnerabilidades de seguridad críticas, como la falta de autenticación, y confirmaron que varios métodos HTTP no estaban correctamente habilitados, lo que permitió identificar vulnerabilidades graves que requieren atención inmediata.

Módulo 5: Este proyecto se enfoca en la automatización de pruebas basadas en la metodología BDD (Behavior-Driven Development). Utiliza Gherkin para crear escenarios de prueba legibles y Cucumber para ejecutar la lógica detrás de esos escenarios. El objetivo principal es mejorar la comunicación entre los equipos de negocio, QA y desarrollo, asegurando que todos entiendan el comportamiento esperado de la aplicación.

crud-tdd-proyecto: Este proyecto es un esfuerzo de desarrollo de software centrado en la creación de un sistema CRUD para tareas. Mediante el Desarrollo Dirigido por Pruebas (TDD), el equipo desarrolló 23 pruebas automatizadas (unitarias, de integración y funcionales) antes de escribir código de producción. Este enfoque garantizó una arquitectura limpia y un producto final robusto y de alta calidad que aplica principios clave como SOLID.

proyecto-final-qa: Este proyecto es una suite de pruebas funcionales automatizadas diseñada para validar flujos de usuario clave, como el inicio de sesión y el registro. Desarrollada con Selenium WebDriver y TestNG, utiliza el Modelo de Objetos de Página (POM) para garantizar la mantenibilidad y escalabilidad del código. La suite también incorpora buenas prácticas como las pruebas basadas en datos, la ejecución multiplataforma y la generación automática de evidencia de prueba para mejorar la calidad de las pruebas de regresión y reducir los costos de detección de defectos.

proyecto_bdd: Este proyecto se enfoca en la automatización de pruebas basadas en la metodología BDD (Behavior-Driven Development). Utiliza Gherkin para crear escenarios de prueba legibles y Cucumber para ejecutar la lógica detrás de esos escenarios. El objetivo principal es mejorar la comunicación entre los equipos de negocio, QA y desarrollo, asegurando que todos entiendan el comportamiento esperado de la aplicación.

4. Matriz FODA Grupal
Aquí se encuentra nuestro análisis interno y externo como equipo.

Interno	Fortalezas (F):	Debilidades (D):
1. Dominio de herramientas tecnológicas adquiridas durante el curso.	1. Experiencia laboral en IT aún limitada al ámbito formativo.
2. Capacidad de aprendizaje continuo y adaptación a nuevas tecnologías.	2. Dependencia de supervisión académica en algunos procesos.
3. Comunicación efectiva y disposición al trabajo colaborativo.	3. Mejorar la gestión del tiempo y priorización de tareas.
4. Diversidad de habilidades y roles que se complementan dentro del equipo.	4. Falta de especialización avanzada en tecnologías específicas.
5. Compromiso y responsabilidad con los objetivos del grupo.	5. Limitada red de contactos profesionales en la industria tecnológica.

Exportar a Hojas de cálculo
Externo	Oportunidades (O):	Amenazas (A):
1. Creciente demanda de perfiles junior en el sector tecnológico.	1. Alta competencia en el mercado laboral IT.
2. Aumento de programas de primer empleo y prácticas profesionales.	2. Rápido cambio en tecnologías que exige actualización constante.
3. Crecimiento del teletrabajo y la colaboración remota.	3. Exigencia de experiencia previa en muchas ofertas laborales.
4. Impulso en programas de becas para fomentar nuevos talentos.	4. Riesgo de desmotivación por largos procesos de inserción laboral.
5. Demanda de soluciones digitales en pequeñas y medianas empresas.	5. Automatización y uso de IA que podría reducir la demanda de ciertos perfiles junior.


