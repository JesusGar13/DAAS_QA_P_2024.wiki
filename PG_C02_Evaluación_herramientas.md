[Vídeo Codebeat Sergio Martín Reizábal](https://universidaddeburgos-my.sharepoint.com/:v:/g/personal/smr1008_alu_ubu_es/EeM4Q6Y7CiFKl-F980-w9ocBTpHDyrztsSJyzWepQZIxjA?e=8L0M1O)

[Vídeo SonarQube Javier Pampliega Garcia](https://universidaddeburgos-my.sharepoint.com/:v:/g/personal/jpg1011_alu_ubu_es/EYViAnpdeg9CveKMWK3QYNABNLm093_MZSX_9D6gW0GrNA?e=H2N8P4)

[Vídeo Code Climate Celia Martínez Ortega](https://universidaddeburgos-my.sharepoint.com/:v:/g/personal/cmo1004_alu_ubu_es/ETXhg8sfzCtOvHJERKFls9sBte8QnjAcfa1TTiI6QrPKCA?e=9xLXhW)

[Video Codacy Jesus Garcia Ballesteros](https://universidaddeburgos-my.sharepoint.com/:v:/g/personal/jgb1007_alu_ubu_es/ER1EJw74RctDvP9q9g2_AOoBUNTZ8c8XaiRfYttLN31sKw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=AdQHAD)

|                            | Codacy | Codebeat | Code Climate | SonarQube |
|----------------------------|--------|----------|--------------|-----------|
|Badges         		 		 |  1    | 1 |	2	        |	 11       | 
|Exportación de resultados	 |  True     |False|False		        |	True         | 
|Lenguajes de programación soportados| 49        |10|11		        |	33	| 
|Características				 |  5    |3|4		        |	6        | 
|Configuración de reglas		 |    Si   | Si 	     |		Si        |	 Si       | 
|Herramienta independiente o solo accesible desde el servicio on cloud|    Local y On Cloud (ambas)    |Servicio On cloud| On cloud		        |	Local y On Cloud        | 
|Deuda Técnica				 |    Si    | 	No     |	Si	        |	Si        |
|Métricas soportadas				 |   5     | 7 |	7	        |	9        | 

** Añadir en la cabecera un enlace a un vídeo generado por el grupo de estudiantes donde se expliquen los valores de las medidas. En el vídeo deberían participar todos los integrantes del grupo.

# Explicación en detalle de cada métrica

## Codacy

**Badges**: Si  [![Codacy Badge](https://app.codacy.com/project/badge/Grade/d69b9f17ee854c41adf55ee498a2afcd)](https://app.codacy.com/gh/JesusGar13/poolobject/dashboard?utm_source=gh&utm_medium=referral&utm_content=&utm_campaign=Badge_grade)

**Exportación de resultados**: Si. Se permite la generacion de informes de calildad de codigo en formato CSV 

**Lenguajes de programación soportados**: Lenguajes: Apex, AsuncAPI, AWS cloudFormation, Azure Resource Manager Templates, C, C++, CoffeScript, Crystal, CSS, Dart, Dockfile, Elixir, Github Actions, Go, Groovy, Heim, Java, JavaScript, JSON, JSP, kotlin, Kubernetes, Less, Mardown, objetive-C, OpenAPI, PHP, PL/SQL, PostgresSQL, PowerShell, Python, ruby, rust, Sass, Scala, Serveriess Framework, Shell, Swift, Terraform, Transact-SQL, TypeScript, Unity, Velocity, Visual basic, VisualForce, XML, XSL y YAML

**Características**: 5 Caracteristicas: funcionalidad, fiabilidad, usabilidad, mantenibilidad, portabilidad 

**Configuración de reglas**: SI, se permite configurar distintas reglas, llamadas: Gate policies, coding standards y bulk copy patterns 

**Herramienta independiente o solo accesible desde el servicio on cloud**:

**Deuda Técnica**: Permite controlar/reducir a traves de un ciclo automatizado

**Métricas soportadas**: Grade, Issues, Complexity, Duplication, Code coverage

**Bibliografía**: [codacy documentacion](https://docs.codacy.com/)

## Codebeat

**Badges**: [![codebeat badge](https://codebeat.co/badges/42ddde30-8bff-4e59-add4-bcaea56b8e98)](https://codebeat.co/projects/github-com-sermare16-poolobject-master)

**Exportación de resultados**: No, únicamente permite la visualización del reporte a través de su página web

**Lenguajes de programación soportados**: Swift, Objective-C, Go, Ruby, Python, Java, Kotlin, Javascript, Typescript, Elixir

**Características**: Mantenibilidad (code duplication, cyclomatic complexity, lines of code ), eficiencia (lines of code, maximum block nesting), usabilidad (Arity)  	     

**Configuración de reglas**: Permite la configuración de reglas personalizadas

**Herramienta independiente o solo accesible desde el servicio on cloud**: Servicio On cloud

**Deuda Técnica**: No

**Métricas soportadas**: Assignment Branch Condition, Cyclomatic complexity, Lines of code, Arity, Number of return values, Maximum block nesting, Code duplication

**Bibliografía**: [CodeBeat Documentation](https://hub.codebeat.co/docs)

## Code Climate

**Badges**: [![Maintainability](https://api.codeclimate.com/v1/badges/aacb7097296d18f8bba7/maintainability)](https://codeclimate.com/github/cmo1004/poolobject2/maintainability)
[![Test Coverage](https://api.codeclimate.com/v1/badges/aacb7097296d18f8bba7/test_coverage)](https://codeclimate.com/github/cmo1004/poolobject2/test_coverage)

**Exportación de resultados**: Es posible visualizar los reportes por medio de la página web

**Lenguajes de programación soportados**: Ruby, Python, PHP, JavaScript, Java, TypeScript, GoLang, Swift, Scala, Kotlin, C#

**Características**: Mantenibilidad, funcionalidad, eficiencia y fiabilidad

**Configuración de reglas**: Si, permite configurar distintas reglas mediante filtros que confugura el propio usuario

**Herramienta independiente o solo accesible desde el servicio on cloud**: On cloud

**Deuda Técnica**: Si, permite visualizar los valores en un gráfico

**Métricas soportadas**: Maintainability, test coverage, code smells, duplication, issues, lines of code, Churn vs maintainability

**Bibliografía**: [Code Climate Documentation](https://docs.codeclimate.com/)

## SonarQube

**Badges**: [![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=Pamplii17_poolobject&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=Pamplii17_poolobject) [![Security Rating](https://sonarcloud.io/api/project_badges/measure?project=Pamplii17_poolobject&metric=security_rating)](https://sonarcloud.io/summary/new_code?id=Pamplii17_poolobject)

**Exportación de resultados**: Si, es posible generar reportes en formato PDF

**Lenguajes de programación soportados**: ABAP, Apex, Azure Resource Manager, C, C++, CloudFormation, COBOL, C#, CSS, Docker, Flex, Go, HTML, Java, JavaScript, Kotlin, Kubernetes, Objective-C, PHP, PLI, PLSQL, Python, RPG, Ruby, Scala, Secrets, Swift, Terraform, TypeScript, TSQL, VB.NET, VB6, XML

**Características**: Mantenibilidad, Funcionalidad, Fiabilidad, Usabilidad, Eficiencia, Portabilidad

**Configuración de reglas**: Permite la configuración de reglas

**Herramienta independiente o solo accesible desde el servicio on cloud**: Local y On Cloud

**Deuda Técnica**: Si

**Métricas soportadas**: Complexity, Duplications, Issues, Maintainability, Quality Gates, Reliability, Security, Size, Tests

**Bibliografía**: [SonarQube Documentation](https://docs.sonarsource.com/sonarqube/latest/)   
