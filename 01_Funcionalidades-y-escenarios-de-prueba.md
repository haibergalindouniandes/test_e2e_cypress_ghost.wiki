## Escenarios de prueba 
El proyecto cuenta con una suite de pruebas principal que tiene 8 escenarios de prueba automatizadas y cada uno cuenta con sus sub-escenarios de pruebas implementando las diferentes estrategias de generación de datos mencionadas anteriormente. A continuación, se detalla la información de las pruebas a realizar:

### Funcionalidades 

| Funcionalidades a probar | 
| ----- |
| Members |
| Pages |
| Posts |
| Staff |
| Login |

### Escenarios 

| **ID** | **Escenario** | **Descripción** |
| --- | --- | --- |
| 01 | Invitar personas| Escenario que realiza el envió de la invitación a unirse a un correo aleatorio.  |
| 02 | Crear nuevo miembro | Escenario que realiza la creación de un miembro con información aleatoria. |
| 03 | Editar miembro| Escenario que realiza la modificación del primer miembro que se encuentre en el listado de miembros con información aleatoria. |
| 04 | Cambiar password | Escenario que realiza el cambio de password del usuario administrador de la aplicación. |
| 05 | Crear Post | Escenario que realiza la creación de un nuevo post con información aleatoria y lo deja en estado borrador. |
| 06 | Modificar post | Escenario que realiza la modificación de un post existente con información aleatoria. |
| 07 | Crear página | Escenario que realiza la creación de una página con información aleatoria. |
| 08 | Modificar página | Escenario que realiza la modificación de una página existente con información aleatoria. |

### Estrategias de generación de datos
- **Pool de datos a-priori:** el proyecto cuenta con un archivo llamado `index.js` que le permitirá generar los archivos `Accounts.json`, `schemaCreatePage.json` y `Pages.json`, los cuales contienen datos aleatorios y que serán utilizados para la realización de las pruebas. Estos archivos seran geneados en la carpeta `./cypress/fixtures/`.
- **Pool de datos (pseudo) aleatorio dinámico:** para esta estrategia se hará uso del API de generación de datos aleatorios Mockaroo (https://mockaroo.com/), y se lanzará cada vez que se ejecute un escenario de prueba.
- **Escenario aleatorio:** para la generación de datos online se hará uso de la librería Faker (https://fakerjs.dev/) que permitirá ir generando datos aleatorios a medida que sean solicitados.


En el siguiente documento podrá encontrar la información más detallada acerca de las pruebas realizadas, su objetivo, resultado esperado y estrategia de generación de datos utilizada. 

[EscenariosDePruebasAutomatizacionGhost.xlsx](https://github.com/haibergalindouniandes/test_e2e_cypress_ghost/files/10100522/EscenariosDePruebasAutomatizacionGhost.xlsx)
