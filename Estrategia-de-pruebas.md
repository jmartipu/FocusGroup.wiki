# Estrategia de pruebas
Las aplicaciones seleccionadas

* GHOST (https://github.com/TryGhost/Ghost)
* CALENDULA (https://github.com/citiususc/calendula)
* MYEXPENSES (https://github.com/mtotschnig/MyExpenses)

1. Arquitecturas de las aplicaciones

  * [Ghost]( https://github.com/jmartipu/FocusGroup/wiki/Arquitectura_Ghost )
  * [MyExpenses]( https://github.com/jmartipu/FocusGroup/wiki/Arquitectura_MyExpenses )
  * [Calendula]( https://github.com/jmartipu/FocusGroup/wiki/Arquitectura_Calendula )

2. Contexto de ejecución del proceso de pruebas, es decir, presupuesto de pruebas (horas persona y horas máquina), infraestructura disponible, herramientas a usar, dinero disponible para pago de recursos de pruebas tales como crowdsourced/cloud-based testing o granjas de dispositivos.

## Contexto de ejecución del proceso de pruebas
<br>**Hardware:** 4 equipos portátiles.</br>
<br>**Software:** Máquina virtual de linux Ubuntu, con IDE de pruebas Cypress.</br>
<br>**Recurso Humano:** 4 ingenieros de pruebas.</br>
<br>**Tiempo:** 30 horas total equipo pruebas por semana</br>

## Posibles herramientas a utilizar
**GHOST (web)**
* Cypress
* Nightwatch 
* Protractor
* CasperJS

**Calendula y Myexpenses (Móviles)**

* RERAN 
* Espresso Test Recorder
* APIs con Espresso 
* UIAutomator
* Appium

3. Objetivos del proceso de pruebas. Por ejemplo si el enfoque es en la parte funcional o no funcional; si el enfoque es alcanzar cobertura de código o detectar defectos; si las pruebas son exploratorias o no.

4. Funcionalidades a probar
  * [Ghost](https://github.com/jmartipu/FocusGroup/wiki/GHOST---Funcionalidades)
  * [MyExpenses](https://github.com/jmartipu/FocusGroup/wiki/MyExpenses---Funcionalidades)
  * [Calendula](https://github.com/jmartipu/FocusGroup/wiki/CALENDULA---Funcionalidades)
5. Tipos y niveles de pruebas a realizar, de acuerdo con los elementos anteriores descritos en la estrategia
Después de la revisión de las tres aplicaciones seleccionadas donde se obtuvieron las arquitecturas de cada una, y sus principales módulos.