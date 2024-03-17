## Conclusiones SonarQube

SonarQube es una herramienta de gran valor para equipos de desarrollo software, debido a que permite indentificar y solucionar una gran variedad de problemas en el codigo (errores, vulnerabilidades, duplicidad, etc). Tambien nos proporciona metricas claras y sencillas de comprender acerca de la calidad del codigo.

Al ofrecer una informacion precisa y clara, permite a los equipos evaluar el estado del codigo de forma rapida permitiendo asi tomar medidas de calidad, con el fin de mejorarlo. Todo ello conlleva a fomentar la mejora del trabajo en equipo, obteniendo como resultado la entrega de productos de calidad.

Además, la capacidad de SonarQube para integrarse con otros sistemas y herramientas de desarrollo facilita su adopción en cualquier entorno de desarrollo. Cabe recalcar que la integración de SonarQube se puede realizar mediante varias vias como pueden ser Maven, GitHub Actions, Travis CI, etc.

En resumen, SonarQube es una herramienta muy util para la evaluación de la calidad del código. Ademas, impulsa a la eficiencia y mejora del desarrollo software. Su empleo puede marcar la diferencia en cuanto a calidad y fiabilidad se refiere.

## Conclusiones Codebeat

Codebeat es una herramienta de análisis estático de código que ayuda a los desarrolladores a mejorar la calidad de su código en el proceso de desarrollo continuo mediante la identificación de posibles problemas, violaciones de estilo y áreas de mejora. Utiliza distintos algoritmos de medición de calidad en busca de prácticas no óptimas, duplicidad de código y otros problemas que pueden afectar a las características de mantenibilidad, eficiencia y la fiabilidad de un producto software.

Se integra con repositorios de GitHub, GitLab y Bitbucket, y soporta 10 lenguajes de programación.

Proporciona exclusivamente un servicio basado en la nube (cloud), lo que implica que no ofrece una opción de instalación local.

Respecto a las métricas que analiza se pueden dividir en dos tipos según su nivel de aplicación:

### Function-level metrics

Estas métricas se aplican a nivel de funciones individuales dentro del código.

Las métericas que actuan a este nivel son las siguientes:

#### Assignment Branch Condition

El ABC es una métrica que ayuda a comprender la estructura del código sin enfocarse en la cantidad pura de líneas. Calcula el número de asignaciones (A), ramificaciones (B)y condiciones (C) en una sección de código. Aunque no mide la complejidad, indica cuánto trabajo realiza el código. Las altas puntuaciones de ABC sugieren falta de diseño y descuido de la testabilidad y mantenibilidad del código.

|ABC| = sqrt((A*A)+(B*B)+(C*C))

#### Cyclomatic complexity

La complejidad ciclomática de una sección de código es el número de caminos independientes dentro de ella. Una función con baja complejidad (como 1 o 2) requiere menos casos de prueba y es más fácil de comprender. Una complejidad alta indica código más difícil de probar y comprender.

#### Lines of code

Las líneas de código son las líneas de instrucciones excluyendo comentarios y espacios en blanco. Aunque es una métrica simple, las funciones largas pueden dificultar la lectura.

#### Arity

La aridad es el número de argumentos que una función recibe. Funciones con muchos argumentos son difíciles de usar y probar. Cuantos más argumentos, más complejo es el control de flujo. Esto puede resultar en una suite de pruebas extensa para una sola función.

Por ejemplo, una función con 4 argumentos booleanos requeriría 16 casos de prueba (2 ** 4) solo para cubrir todas las combinaciones posibles.

#### Number of return values

Permite que una función devuelva múltiples valores, lo que a menudo se utiliza para pasar errores junto con valores regulares en ausencia de manejo de excepciones tradicional. Sin embargo, esta práctica puede ser abusada, resultando en funciones que devuelven listas largas de valores difíciles de entender y manejar para los llamadores. Esto puede llevar a llamadas de funciones complicadas y a la necesidad de manejar explícitamente los valores devueltos, lo que dificulta la comprensión del código y puede llevar a errores en su uso.

#### Maximum block nesting

Indica qué tan profundamente anidado está el enunciado más complejo dentro de una función, reflejando un diseño complicado con mucho control de flujo o complejidad computacional.

#### Code duplication

El principio DRY (Don't Repeat Yourself) enfatiza que cada conocimiento debe tener una única representación en el sistema. Codebeat penaliza la duplicación de código más severamente que otras violaciones, ya que conduce a esfuerzos desperdiciados y problemas de mantenimiento.

### Namespace-level metrics

Estas métricas se aplican a nivel de espacio de nombres, en el caso de lenguajes de programación orientados a objetos (POO), como pueden ser Java y Python este nivel sería cada clase que compone el producto software y para el caso de lenguajes de programación procedurales, como pueden ser C y Go, este nivel serían las structs y enums.

Las métericas que actuan a este nivel son las siguientes:

#### Total complexity

La complejidad total representa el tamaño agregado de asignación de ramificación y condición de todo el espacio de nombres, señalando la necesidad de refactorizar funciones complejas o dividir el espacio de nombres en elementos más pequeños.

#### Lines of code

La longitud total de un espacio de nombres indica la extensión del código, y espacios más largos dificultan la navegación y comprensión del código, afectando su mantenibilidad.

#### Number of functions

El número de funciones indica la complejidad del espacio de nombres, sugiriendo que más de 15 funciones pueden requerir la división del espacio en módulos independientes.

#### Number of instance variables

El número de variables de instancia es una métrica que detecta clases con exceso de estado, ya que cada variable de instancia aumenta la cantidad de estados posibles del objeto, lo que puede conducir a comportamientos inesperados si no se comprenden todas las combinaciones de valores. Demasiadas variables de instancia pueden resultar en una clase difícil de probar y mantener.


Codebeat no tiene su propio sistema de generación de informes para la cobertura de código, pero puede utilizar herramientas de terceros como ruby-test-reporter y javascript-test-reporter. Estas herramientas son de código abierto y la documentación de Codebeat incluye un tutorial sobre cómo integrarlas en su flujo de trabajo. [Tutorial recubrimiento de código con herramientas de terceros](https://hub.codebeat.co/docs/test-coverage-reports#setting-up-for-go)

Codebeat proporciona un distintivo (badge) que se puede integrar en los repositorios para mostrar la calificación de calidad (GPA). Esta calificación, que va de 0 (peor) a 4 (mejor), se asemeja al sistema de calificaciones GPA utilizado en Estados Unidos. Aunque una puntuación más alta es generalmente preferible, es importante no centrarse únicamente en este número.

Es importante destacar que Codebeat es una aplicación gratuita, pero su uso se limita a un número reducido de repositorios públicos. Sin embargo, existe una opción de pago de 20€ al mes que ofrece acceso ilimitado a repositorios privados y un servicio dedicado.

## Conclusiones Codacy

La herramienta Codacy es una herramienta esencial para equipos de desarrollo de software, ya que ofrece una amplia gama de funcionalidades que permiten identificar y corregir diversas deficiencias en el código (tales como errores, vulnerabilidades, estilo de código, etc.). Además, proporciona métricas claras y comprensibles sobre la calidad del código, lo que facilita la evaluación rápida del estado del mismo y la toma de medidas para mejorarlo.

La capacidad de Codacy para ofrecer información precisa y detallada fomenta la colaboración entre equipos, lo que resulta en la entrega de productos de alta calidad. Además, su integración con una variedad de sistemas y herramientas de desarrollo, como GitHub, GitLab, Bitbucket, entre otros, simplifica su adopción en cualquier entorno de desarrollo.

En resumen, Codacy es una herramienta para evaluar y mejorar la calidad del código, impulsando la eficiencia y la excelencia en el desarrollo de software. Su uso puede marcar una gran diferencia en términos de calidad, fiabilidad y productividad en el proceso de desarrollo.

## Conclusiones Code Climate

Code climate es una importante herramienta que permite analizar el código fuente y ayuda a la mejora de la calidad de nuestro proyecto software. Gracias a esto, el usuario puede determinar cuáles son los defectos más importantes que se deben modificar. De esta forma mejoramos el rendimiento y la seguridad de nuestro programa.

Algunas de las características que Code climate posee son las siguientes:

### Análisis Automátizado

Code climate realiza de forma automática el análisis del código, de forma que recibes una retroalimentación instantánea de la calidad del código cada vez que se haya realizado un cambio en este.

### Puntuaciones y Métricas

Se encarga de cuantificar medidas relacionadas como la duplicación del código, la complejidad ciclomática o la cobertura de pruebas, de tal forma que podamos centrarnos en el defecto más sustancial.

### Integraciones con Herramientas de Desarrollo

Permite integrarse con otras herramientas de desarrollo, lo cual permite una cómoda progresión del desarrollo software sin preocupaciones a la hora de compatibilidades con las diferentes herramientas utilizadas.

Finalmente, podemos decir que Code climate es una gran herramienta que nos permite detectar problemas en un momento temprano del desarrollo software, determinando así en una mejora de calidad y rendimiento.

## Conclusión de general 

Si bien todas estas herramientas ofrecen características útiles, SonarQube destaca como la opción líder debido a su robustez, flexibilidad y capacidad para proporcionar análisis detallados de calidad de código. Su amplia gama de reglas predefinidas, su capacidad de personalización y su enfoque en la mejora continua del código lo convierten en una herramienta invaluable para mantener estándares elevados de desarrollo de software. Por lo tanto, SonarQube se destaca como la mejor opción para aquellos que buscan optimizar la calidad y la seguridad del código en sus proyectos de desarrollo.