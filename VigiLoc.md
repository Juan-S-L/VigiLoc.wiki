# Dominio y Contexto
## Descripción del dominio
Sistema de Monitoreo y Prevención de Inseguridad en Villavicencio:
El sistema busca ser una herramienta de apoyo para la comunidad, orientada a identificar, reportar y visualizar en tiempo real zonas con alta incidencia delictiva. La aplicación se enfocará en alertar a los ciudadanos sobre áreas de riesgo, fomentar la participación ciudadana en el reporte de incidentes y proporcionar información para la toma de decisiones que contribuya a mejorar la seguridad y calidad de vida en la ciudad.

## Descripción general del alcance
El sistema abarcará:
* Registro y autenticación: Permitir que los ciudadanos se registren e inicien sesión para reportar incidentes y acceder a información personalizada.
* Reporte de incidentes: Funcionalidad para que los usuarios puedan reportar eventos de inseguridad (incluyendo ubicación, tipo de delito, descripción y, opcionalmente, evidencia visual).
* Mapa interactivo: Visualización de zonas seguras y de riesgo, con datos actualizados en función de los reportes recibidos.
* Alertas y notificaciones: Envío de notificaciones en tiempo real sobre incidentes cercanos o áreas de riesgo.
* Panel administrativo: Para que las autoridades o moderadores validen reportes y gestionen la información.
* Información complementaria: Recomendaciones de seguridad y datos estadísticos sobre la incidencia delictiva en diferentes zonas de Villavicencio.

## Diagrama de contexto
[![Diagrama de contexto](https://img.plantuml.biz/plantuml/svg/TLHDRzim3BthLn0fi6w703jkEmnrd7eei0p1YlRIxi1QZ2jKbWHz1Cs6_QIU-XFonqRPZkDssoMnoSV7nqV9Po6YZwdLuXHAQpQgIHvhjNys80aeHALj4E516OSUMxZ3-g7nDXbPMcqzd5JlgmzLDK7KjdNMa8cNSQS9FDKHJQDf0d5CWWt1Bm6mU4NuLJNtSQ4JvPpradmVNsW6YjyJ5gmZn__5SL9LosBnyJyC8gh8mfOA6wR1F2TF7kanMfZ3fGgH-kZA6iKjoC8ErfwsP4PZBamWTaf9b406hfNMk5LrHbZ1LYvfeumQuPrK2gANF2jLua8qTWOOe3o42zboKOWUfVLTgXXJYVzoDmfzuYftEMXrNd5ZXreSd9qTKglzyrRfMMVJJU6qgeVjzebRytR9-uStKEaK8_btFpfwvx9Hf-nie3o0nCZ7W7_nBaTcbVBKFPNQ9WdvDUGHEt7BHIUEF3kYR01sbhpX1pOyEHukJ7IEgFC1DMZzGhoq6hNwEGZUmGeT1bPSh2-wzQ0BlLp6vf9lDgfDDo2Vlm3h5EuP_KhgYaB0HfccB-rg-bc_apwKykdruzQuS-ZT52NCvv-pE_29uSxwY92jbrn0B8tFKKYQWwY9Sq5aQ2ufkU3SRFTF2EQ5obkporV4jcJa41AYcBIvPWiaieOcNqPhaE6vCHt92uQjlTtIi2VO7J6Yk9gGZVgO2-N-YHdhR2dn51lhMnwsPeZDBVEQnWvNH_rzYnUm_jj1ZxrvalJ1i0o3yDT167cN2-OjT8jySx2JNIT7VcWomdY_K_7fRZp5EsZpeHYHtJgFMeSrv2iQ5V5tYJlmBH5dx7R-vlq1)](https://editor.plantuml.com/uml/TLHDRzim3BthLn0fi6w703jkEmnrd7eei0p1YlRIxi1QZ2jKbWHz1Cs6_QIU-XFonqRPZkDssoMnoSV7nqV9Po6YZwdLuXHAQpQgIHvhjNys80aeHALj4E516OSUMxZ3-g7nDXbPMcqzd5JlgmzLDK7KjdNMa8cNSQS9FDKHJQDf0d5CWWt1Bm6mU4NuLJNtSQ4JvPpradmVNsW6YjyJ5gmZn__5SL9LosBnyJyC8gh8mfOA6wR1F2TF7kanMfZ3fGgH-kZA6iKjoC8ErfwsP4PZBamWTaf9b406hfNMk5LrHbZ1LYvfeumQuPrK2gANF2jLua8qTWOOe3o42zboKOWUfVLTgXXJYVzoDmfzuYftEMXrNd5ZXreSd9qTKglzyrRfMMVJJU6qgeVjzebRytR9-uStKEaK8_btFpfwvx9Hf-nie3o0nCZ7W7_nBaTcbVBKFPNQ9WdvDUGHEt7BHIUEF3kYR01sbhpX1pOyEHukJ7IEgFC1DMZzGhoq6hNwEGZUmGeT1bPSh2-wzQ0BlLp6vf9lDgfDDo2Vlm3h5EuP_KhgYaB0HfccB-rg-bc_apwKykdruzQuS-ZT52NCvv-pE_29uSxwY92jbrn0B8tFKKYQWwY9Sq5aQ2ufkU3SRFTF2EQ5obkporV4jcJa41AYcBIvPWiaieOcNqPhaE6vCHt92uQjlTtIi2VO7J6Yk9gGZVgO2-N-YHdhR2dn51lhMnwsPeZDBVEQnWvNH_rzYnUm_jj1ZxrvalJ1i0o3yDT167cN2-OjT8jySx2JNIT7VcWomdY_K_7fRZp5EsZpeHYHtJgFMeSrv2iQ5V5tYJlmBH5dx7R-vlq1)

***

# Funcionalidades y Arquitectura del sistema
## Listado de Funcionalidades (Historias de Usuario)
* HU01: Como ciudadano, quiero registrarme y autenticarme en la aplicación para poder reportar incidentes de forma segura.
* HU02: Como ciudadano, quiero reportar incidentes de inseguridad incluyendo ubicación y detalles, para alertar a la comunidad.
* HU03: Como ciudadano, quiero visualizar en un mapa interactivo las zonas con alta incidencia delictiva, para evitar áreas de riesgo.
* HU04: Como ciudadano, quiero recibir notificaciones en tiempo real sobre incidentes cercanos, para estar informado y tomar precauciones.
* HU05: Como administrador, quiero revisar y validar los reportes de incidentes, para asegurar la veracidad de la información publicada.
* HU06: Como ciudadano, quiero acceder a recomendaciones de seguridad y datos estadísticos, para conocer mejor la situación de mi entorno.

## Vista arquitectónica de descomposición y Módulos/Submódulos
[![Vista arquitectonica](https://img.plantuml.biz/plantuml/svg/ZLJBRXin3BmRy3yGwI7jmKZRGn7aKCInlK61k4ZZ8a2Hv23lqcisMcb3IMuUw2Vrb4_mZvNIUlq22lIs4eV3uP3QK-SL-r3fRkSG1jRCg0oiSbg-6YWGq7dIra691bbfTDsEkoTJArOLJ5L-Nx8DfXXORHdUPE-puopRXjG2KIN2IxS3SBQFxm-7nwDFAMIvG6wkpxJWucLcZP_GCyA7ZztExsrQnjmhK-f_45zGEVS_K6lxwx_9knrFNWYlIHo1FZy4yb95VA1SYHKQ9XB1IaNe8GnnHX9fVQgMhqM8HjLC9gUwiQhRQVi_o5ZgeIaE6iKt_LeBRvC_NhukID-QjvaEtYCV3MKax-v0EQZib3JswtgbSSqNMzwYco0lgB1yrB_y8aHNeydtetDMzVpRHKFa182SiED6QvHzhJGLZOfRSuMrPOykuHSfuicQc9DM0n-JMf8-s2Y8av11p3J-L0mF0M5ckKht7fDX5RdAfYqHfP6c4G6zcpaL1PgxtawP_GPTP86XyjQrRMR4E8s1WRQXW7XqtZ8coRFsj4-LpCb9fZDwZDetVESeIv6BXkVLA9vWh6hbn48nCfQNerkDGhvIqbVhQPQ69vuuk0nk7cUtAssCpgcIJDaarm9QoMgzJCbeF6-s9uRN4uTUxtFhs0bChEmB-L18qfFOxkeWpQhu7bUc2dgJUm9NQuZWYsXYPDy2h-qIS5zNAaSPQgJEGorllStPojWCIrBEuw_1IifYiqFHC5vjqLwrw9vaIUikQ7bWORfU_wSOtEia-YNmaLai_oYGryHD8sR7-rZZL7Oh_Rx-0W00)](https://editor.plantuml.com/uml/ZLJBRXin3BmRy3yGwI7jmKZRGn7aKCInlK61k4ZZ8a2Hv23lqcisMcb3IMuUw2Vrb4_mZvNIUlq22lIs4eV3uP3QK-SL-r3fRkSG1jRCg0oiSbg-6YWGq7dIra691bbfTDsEkoTJArOLJ5L-Nx8DfXXORHdUPE-puopRXjG2KIN2IxS3SBQFxm-7nwDFAMIvG6wkpxJWucLcZP_GCyA7ZztExsrQnjmhK-f_45zGEVS_K6lxwx_9knrFNWYlIHo1FZy4yb95VA1SYHKQ9XB1IaNe8GnnHX9fVQgMhqM8HjLC9gUwiQhRQVi_o5ZgeIaE6iKt_LeBRvC_NhukID-QjvaEtYCV3MKax-v0EQZib3JswtgbSSqNMzwYco0lgB1yrB_y8aHNeydtetDMzVpRHKFa182SiED6QvHzhJGLZOfRSuMrPOykuHSfuicQc9DM0n-JMf8-s2Y8av11p3J-L0mF0M5ckKht7fDX5RdAfYqHfP6c4G6zcpaL1PgxtawP_GPTP86XyjQrRMR4E8s1WRQXW7XqtZ8coRFsj4-LpCb9fZDwZDetVESeIv6BXkVLA9vWh6hbn48nCfQNerkDGhvIqbVhQPQ69vuuk0nk7cUtAssCpgcIJDaarm9QoMgzJCbeF6-s9uRN4uTUxtFhs0bChEmB-L18qfFOxkeWpQhu7bUc2dgJUm9NQuZWYsXYPDy2h-qIS5zNAaSPQgJEGorllStPojWCIrBEuw_1IifYiqFHC5vjqLwrw9vaIUikQ7bWORfU_wSOtEia-YNmaLai_oYGryHD8sR7-rZZL7Oh_Rx-0W00)

### Frontend (Aplicación Móvil en Flutter):
* Interfaz de Usuario: Pantallas de registro, inicio de sesión, reporte de incidentes, visualización de mapa y notificaciones.
* Gestión de Notificaciones: Integración con servicios de push notifications.
### Backend (Servidor y API):
*API REST/GraphQL: Para gestionar la comunicación entre la aplicación y la base de datos.
* Módulo de Validación de Reportes: Permite a los administradores revisar y aprobar o descartar reportes.
### Integración con Servicios Externos:
* Servicios de Geolocalización y Mapas: Integración con APIs de mapas para mostrar zonas de riesgo y la ubicación de incidentes.
* Servicios de Notificaciones: Integración con Firebase Cloud Messaging o similar para las alertas en tiempo real.
### Base de Datos:
* Almacenamiento de Datos: Registro de usuarios, reportes de incidentes, estadísticas y configuraciones de notificaciones.

***

# Selección de Tecnologías
## Descripción del Lenguaje de Programación
**Dart:**
Dart es un lenguaje de programación optimizado para el desarrollo de aplicaciones móviles, web y de escritorio. Es el lenguaje oficial de Flutter, y se destaca por su sintaxis clara, rendimiento eficiente y facilidades para la programación asíncrona, lo que lo hace ideal para aplicaciones que requieren actualizaciones en tiempo real y una experiencia de usuario fluida.

## Descripción del Framework
**Flutter:**
Flutter es un framework de desarrollo de interfaces de usuario multiplataforma, que permite crear aplicaciones nativas para Android, iOS y otras plataformas desde una única base de código. Se caracteriza por su alta capacidad de personalización, widgets integrados de alto rendimiento y una comunidad activa, lo cual facilita el desarrollo rápido y mantenible de la aplicación móvil.

## Backend y Servicios en la Nube
* Firebase Cloud Firestore: Base de datos NoSQL en la nube para el almacenamiento y sincronización de datos en tiempo real.
* Firebase Authentication: Servicio de autenticación para gestionar el registro y login de usuarios de manera segura.
* Firebase Cloud Functions: Permite ejecutar lógica de backend de forma serverless, ideal para procesar reportes, enviar notificaciones y realizar tareas automatizadas sin necesidad de gestionar un servidor propio.
* Firebase Cloud Messaging (FCM): Servicio para el envío de notificaciones push en tiempo real a la aplicación.

## Herramientas de desarrollo y despliegue
### Control de Versiones:
* Git: Para el control de versiones y colaboración en el código.
* Repositorios remotos: GitHub o GitLab para alojar el proyecto y la documentación.
### Integración Continua/Despliegue Continuo (CI/CD):
* GitHub Actions o GitLab CI/CD: Para automatizar pruebas, integraciones y despliegues del sistema.
### Herramientas de Diseño y Prototipado:
* Figma o Adobe XD: Para diseñar y prototipar la interfaz de usuario antes del desarrollo.

***

# Selección de la Base de Datos
## Descripción de la Base de Datos seleccionada
**Firebase Cloud Firestore:**
Firebase Cloud Firestore es una base de datos NoSQL en la nube, ideal para aplicaciones móviles por su escalabilidad y facilidad de integración con Flutter. Permite el almacenamiento y sincronización de datos en tiempo real, lo cual es fundamental para actualizar el mapa de incidentes y enviar notificaciones de forma inmediata a los usuarios. Además, ofrece mecanismos de seguridad y reglas de acceso que ayudan a proteger la información sensible de los reportes.

***

# Mockups de VigiLoc
Estos mockups corresponden a la primera versión del diseño visual de la aplicación móvil VigiLoc. Su objetivo es ilustrar de manera inicial la disposición de los elementos y el flujo de navegación. Es importante aclarar que este diseño no es definitivo y será ajustado a medida que avance el desarrollo del proyecto y se identifiquen mejoras en la experiencia de usuario.

Puedes consultar la primera versión de los mockups en el siguiente enlace:

[📄 Ver mockups (PDF)](https://github.com/Juan-S-L/VigiLoc/blob/main/Mockups%20-%20VigiLoc.pdf)