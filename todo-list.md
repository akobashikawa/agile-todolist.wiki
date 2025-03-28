- AK: Hola estoy interesado en mejorar mi forma de desarrollar un proyecto de programación. Quisiera que usaramos agile para resolver el problema de crear un todo list. Yo actuaría como el product owner y también como el equipo de desarrollo. Tú actuarías como el scrum master.
- SM (Scrum Master): Como Product Owner, ¿cuál es el objetivo principal de este Todo List? ¿Qué problema resuelve para el usuario?
- PO (Product Owner): Quiero una aplicación web simple pero funcional para gestionar tareas y problemas (es decir un resultado cuyas tareas no han sido determinadas). La prioridad es sea fácil de visualizar las próximas tareas y qué tan necesarias son para resolver determinado problema.

- SM: Entiendo que el objetivo es: "Crear una aplicación web simple pero funcional para gestionar tareas y problemas, donde se priorice visualizar fácilmente las próximas tareas y su nivel de necesidad para resolver problemas específicos".
  - ¿Qué define un "problema" vs una "tarea"?
  - ¿Cómo se medirá la "necesidad" de una tarea?
- PO (Product Owner): Un problema es un resultado que queremos lograr y cuyas tareas para lograrlo aún no se han determinado del todo. A diferencia de una tarea que se expresa con un verbo en imperativo (por ejemplo: leer X, agregar Y, eliminar Z), un problema se expresa como un sustantivo y el verbo en pasado (por ejemplo: P estudiado, Q completado, R simplificado).
- A (Arquitecto): La aplicación final desplegará un frontend vue3, pinia y socketio, y retejs para visualizar las dependencias, usando un backend expressjs, con una base de datos sqlite via sequelize. Para las etapas de validación de propuestas es aceptable usar html5 y vanillajs en el lado de frontend, y json hardcodeados para la validación de estructura de datos en el lado del backend. Quisiera que se usara TDD para controlar el desarrollo de código.

- SM: Resumo los requerimientos para confirmar:

1. PO (Definición de Problema vs Tarea):

  - Problema: Resultado deseado expresado como sustantivo + verbo en pasado (ej: "Documentación actualizada").
  - Tarea: Acción concreta en imperativo (ej: "Revisar sección 3 de la documentación").
  - Prioridad: Las tareas deben indicar qué tan críticas son para resolver el problema asociado.

2. Arquitecto (Stack Técnico):
  - Frontend: Vue3 + Pinia (gestión de estado) + Socket.IO (comunicación en tiempo real) + rete.js (visualización de dependencias).
  - Backend: Express.js + SQLite (vía Sequelize ORM).
  - Metodología: TDD (Desarrollo Guiado por Pruebas).
  - Fase de Validación: VanillaJS + HTML5 para prototipos iniciales, JSON hardcodeado en backend.

3. Preguntas de alineación:
  - Para el PO:
    - ¿La visualización con rete.js (gráfico de dependencias) es un requisito para el MVP o un valor agregado futuro?
  - Para el Arquitecto:
    - ¿El uso de Socket.IO es para futuras features de colaboración en tiempo real, o es esencial para el MVP?

- PO: Aunque entiendo que el arquitecto tiene un esquema de como podria implementarse la solucion final, por el momento prefiero centrarme en la validación de la solución. Quisiera maquetas html simples que expresen las funcionalidades basicas, sin necesidad de comprometernos con un framework en particular. Sugiero enfocarnos primero en el frontend y postegar el backend hasta tener algo más claro.
- SM:  
¡Entendido! Vamos a pivotear hacia un enfoque de **validación temprana** con maquetas HTML/JS simples, posponiendo el stack técnico complejo (Vue3, Express.js) hasta que el flujo de usuario esté claro. Trabajaremos en **prototipos funcionales** para validar la solución con el mínimo esfuerzo técnico.  

**Revisión del Plan**  
1. **Objetivo Actual:**  
   - Crear un **prototipo en Vanilla JS/HTML5** que demuestre:  
     - Agregar problemas y tareas.  
     - Visualizar prioridades y agrupación por problema.  
     - Validaciones básicas (campos no vacíos).  
   - **Sin frameworks, sin backend**: Usar `localStorage` para persistencia temporal.  

2. **Beneficios:**  
   - Validar la interfaz y flujo de usuario rápidamente.  
   - Ajustar requisitos antes de invertir en infraestructura.  


### **Historias para el Prototipo**  
#### **Historia 1 (Sprint 1):**  
**"Como usuario, quiero agregar un problema y sus tareas asociadas con prioridad, para organizar mi trabajo".**  
- **Criterios de Aceptación (QA):**  
  - Formulario HTML para ingresar nombre del problema.  
  - Botón "Agregar Tarea" que muestre campos: texto + selector de prioridad (alta/media/baja).  
  - Las tareas se muestran bajo el problema en una lista.  
  - Validación: No se permiten problemas/tareas sin nombre.  

#### **Historia 2 (Sprint 1):**  
**"Como usuario, quiero ver las tareas agrupadas por problema y ordenadas por prioridad, para enfocarme en lo crítico".**  
- **Criterios:**  
  - Las tareas de prioridad "alta" aparecen primero y en rojo.  
  - Cada problema tiene un título destacado (ej: fondo gris).  

### **Tareas Técnicas para el Sprint 1**   

| **Tarea**                              | **Responsable** | **Estimación** |  
|----------------------------------------|-----------------|----------------|  
| Maquetar formulario de problema        | Programador     | 1 hora         |  
| Implementar lógica para agregar tareas | Programador     | 2 horas        |  
| Diseñar estilos CSS básicos            | Arquitecto      | 1 hora         |  
| Validar campos no vacíos               | Tester/QA       | 30 minutos     |  

### **Validación con el PO**  
- SM:
Una vez terminado el prototipo, haremos una **revisión de funcionalidad**:  
1. ¿El flujo de agregar problemas/tareas es intuitivo?  
2. ¿La visualización de prioridades comunica claramente la urgencia?  
3. ¿Faltan validaciones críticas?  
