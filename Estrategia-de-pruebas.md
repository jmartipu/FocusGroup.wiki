# Estrategia de pruebas
Las aplicaciones seleccionadas

* GHOST (https://github.com/TryGhost/Ghost)
* CALENDULA (https://github.com/citiususc/calendula)
* MYEXPENSES (https://github.com/mtotschnig/MyExpenses)

1. Arquitecturas de las aplicaciones

  * [Ghost]( https://github.com/jmartipu/FocusGroup/wiki/Arquitectura_Ghost )
  * [MyExpenses]( https://github.com/jmartipu/FocusGroup/wiki/Arquitectura_MyExpenses )
  * [Calendula]( https://github.com/jmartipu/FocusGroup/wiki/Arquitectura_Calendula )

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

## Objetivo
Realizar pruebas a las principales funcionalidades de las aplicaciones seleccionadas, serán pruebas exploratorias y E2E para detectar defectos.

### Funcionalidades a probar
  * [Ghost](https://github.com/jmartipu/FocusGroup/wiki/GHOST---Funcionalidades)
  * [MyExpenses](https://github.com/jmartipu/FocusGroup/wiki/MyExpenses---Funcionalidades)
  * [Calendula](https://github.com/jmartipu/FocusGroup/wiki/CALENDULA---Funcionalidades)

## Niveles y tipos de pruebas:
- **N1:** Pruebas manuales de instalación y despliegue, por cada uno de las personas del equipo de pruebas por medio de la plataforma provista por NodeJS.
- **N2:** Pruebas de aceptación luego de instalar el ambiente por medio de pruebas exploratorias manuales, a cargo de cada uno de los integrantes del equipo de pruebas con un navegador de internet diferente y sobre diferentes dispositivos móviles cada uno con sistema operativo Android.
- **N3:** Pruebas de aceptación luego de instalar el ambiente, por medio de pruebas end-to-end automáticas en las herramientas *cypress* para _ghost_ y otra herramienta (aún por definir) para MyExpenses y Calendula.
