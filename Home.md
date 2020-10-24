Instituto Tecnológico de Costa Rica
Algoritmos y Estructuras de Datos II
Actividad 1

Jose Ignacio Granados Marín (2018319698).
Juan Ignacio Navarro Navarro (2019039662).

Durante la realización de esta actividad se logró la implementación de:

Travis: Tal y como se puede observar en la imagen "Travis" ([link](https://github.com/NachoGranados/golang-pokemon-api/blob/master/Images/Travis.png)) el build del repositorio y por ende, la conexión entre Travis y el documento .travis.yml, se estableció correctamente de manera que el página de Travis indica que el código compiló correctamente.

Heroku: Por otra parte, en el sitio de Heroku, el enlace entre Travis y Github fue exitosa. En la imagen "Heroku 1" ([link](https://github.com/NachoGranados/golang-pokemon-api/blob/master/Images/Heroku%201.png)) se puede observar que el repositorio de Github fue cargado correctamente mientras que en la imagen "Heroku 2" ([link](https://github.com/NachoGranados/golang-pokemon-api/blob/master/Images/Heroku%202.png)) se muestra el archivo Json desplegado por Heroku, después de haber realizado el método POST en el Rest API.

API Tester: Par este análisis particular, se decidió utilizar una extensión de Google Chrome llamada "Talend API Tester" el cual permite revisar y realizar peticiones a un determinada Rest API con su respectiva dirección https. En la imagen "API 1" ([link](https://github.com/NachoGranados/golang-pokemon-api/blob/master/Images/API%201.png)) se puede apreciar el método GET antes postear un nuevo Pokémon. Seguidamente, se realizó el método POST mostrado en la imagen "API 2" ([link](https://github.com/NachoGranados/golang-pokemon-api/blob/master/Images/API%202.png)). Y por último, en la imagen "API 3" ([link](https://github.com/NachoGranados/golang-pokemon-api/blob/master/Images/API%203.png)) se demuestra que el método POST fue realizado con éxito.

Así como fue lograron implementar ciertos aspectos de la actividad, algunos de ellos presentaron diversas complicaciones, los cuales serán detallados a continuación:

Despliegue de Pruebas Unitarias y Pruebas de Integración: Debido a la faltante de tiempo junto con el poco conocimiento del lenguaje de programación Go, se dificultó la implementación tanto de las pruebas unitarias como de las pruebas de integración, ya que al probar un Rest API se requieren realizar diferentes peticiones al mismo, para cumplir con las pruebas requeridas .Y por su parte, el código no presenta clases ni métodos a los cuales se le puedan aplicar pruebas de este tipo directamente.  Motivo por el cual no se logró dicho aspecto de la evaluación. Asimismo, se investigó la forma de implementación de dichas pruebas; sin embargo, no fue la ideal ya que el ejemplo, tomado como base, consistió en Rest API mucho más complejo en comparación con el de esta actividad.

2- Análisis con SonarCloud y Porcentaje de Cobertura de SonarQube:
Se puede observar que, durante el desarrollo de esta actividad, se realizaron diversos commits que involucran la implementación de SonarCloud en este repositorio de Github. Dicho análisis se puede observar en la imagen "SonarCloud" ([link](https://github.com/NachoGranados/golang-pokemon-api/blob/master/Images/SonarCloud.png)). Sin embargo, al momento de analizar el código con Travis, este presentó diversos problemas de compilación debido a que no logró identificar ciertas líneas de código del documento .travis.yml. Por lo que se decidió eliminar esta sección del código. Asimismo, la determinación del porcentaje de cobertura no pudo ser implementada debido al retraso en el build de Travis ya que el mismo no compilaba correctamente el análisis de SonarCloud. Por lo que se dificultó su implementación.
