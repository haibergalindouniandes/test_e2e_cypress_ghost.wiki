## Estructura de carpetas
La estructura interna de la aplicación a nivel de carpetas y su finalidad es la siguiente:

![image](https://drive.google.com/uc?export=view&id=169dirgjKP5sTfUcJAa0_ahw-JuTZznJF)


**cypress:** Carpeta contenedora de las funcionalidades de Cypress.
-	**fixtures:** Donde se guarda los archivos que se usaran en los mocks, pueden ser imágenes, videos, txt etc.
-	**integration:** Donde se guarda los archivos que se usaran en los mocks, pueden ser imágenes, videos, txt etc.
<br>* **PageObjects**:  Carpeta que contiene las clases necesarias para hacer la abstracción de los elementos a utilizar de una página. Ej: `login.js`
<br>* **step-definitions**:  Carpeta que contiene los test de pruebas automatizados. Ej: `createPage.spec.js`
-	**screenshots**: Carpeta que contiene el registro de screenshots generados por la ejecución de las pruebas.

**support:** Carpeta que contiene todos los archivos JS con las funcionalidades utilitarias que necesita el proyecto. Ej: `utils.js`
 

## Instalación y configuración
Para utilizar hacer uso del test de pruebas de la aplicación Ghost, se deben seguir los siguientes pasos:
- Obtenga el código fuente del repositorio: haga clic en Descargar como Zip y descomprima la carpeta en su máquina o clone el repositorio en su ambiente local.
- Instalar los módulos requeridos: Usando [Node Package Manager](https://www.npmjs.com/), run `npm install` en la carpeta raíz; esto instalara los módulos de Cypress CLI y otras dependencias necesarias para el correcto funcionamiento del proyecto, como lo es el módulo de [faker](https://www.npmjs.com/package/faker). En caso de que ya tenga instalado Cypress, es mejor evitar instalarlo nuevamente en esta carpeta; puede realizar la instalación de dependencias de forma independiente, para esto ejecuta los comandos: `npm install faker`.
- Configure las propiedades de la aplicación: La carpeta raíz del repositorio contiene el archivo `properties.config.js`, el cual brinda los siguientes parámetros que se pueden modificar: 
<br>* `appName:` Nombre de la aplicación a probar. Ej: Monkey LosEstudiantes.com.
<br>* `baseUrl:` Url de la aplicación a pruebas. Ej: `http://localhost:2368/ghost/`.
<br>* `delay:` Tiempo de retraso entre ejecuciones. Este valor debe ser en milisegundos. Ej: `1000`.
<br>* `emailLogin:` Correo electrónico de la cuenta administrador de la aplicación. Ej: `jose_2345@pruebas.com.co`.
<br>* `passwordLogin:` Contraseña de la cuenta administrador de la aplicación. Ej: `jose@2345`.
<br>* `dashboardPage:` Url de la página del dashboard de la aplicación. Ej: `http://su_dominio/ghost/#/dashboard`.
<br>* `staffPage:` Url de la página de staff de la aplicación. Ej: `http://su_dominio/ghost/#/settings/staff`.
<br>* `settingsGeneralPage:` Url de la página de configuraciones generales de la aplicación. Ej: `http://su_dominio/ghost/#/settings/general`.

## Ejecución
- Una vez realizada la configuración del archivo `properties.config.js` para lanzar la ejecucón de las pruebas, a través de la terminal ejecute el siguiente comando: `./node_modules/.bin/cypress run --config-file ./properties.config.js`. 

## Resultados
Cuando finalice la ejecución de la prueba, se generará en la carpeta de `./results` con un video de la ejecución en un navegador y adicional a esto se genera una carpeta en la ruta `./cypress/screenshots` con los screenshots tomados durante la ejecución de la prueba.
