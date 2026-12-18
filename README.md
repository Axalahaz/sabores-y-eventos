<p align="center">
  <img src="docs/imagenes/banner.jpg" width="700">
</p>

# 🍽️ Sabores & Eventos

**Sistema de gestión y comercialización de servicios gastronómicos para eventos.**

## 📌 Sobre el proyecto

Sabores & Eventos es un proyecto integrador desarrollado en el marco de la materia **Práctica Profesionalizante** de la Tecnicatura Superior en Análisis de Sistemas del **IFTS N.º 4**, mediante una articulación académica con el **IFTS N.º 2**, correspondiente a la Tecnicatura Superior en Emprendimientos Gastronómicos.

## 🔎 Problemática identificada

A partir del análisis realizado por el equipo, se identificó que la estimación económica de los productos elaborados se basa principalmente en la recuperación del costo de la materia prima utilizada, sin contemplar de manera sistemática otras variables que intervienen en la actividad gastronómica, como mermas de producción, mano de obra, gastos operativos y márgenes de rentabilidad.

Esta situación plantea las siguientes problemáticas potenciales:

- Dificultad para determinar el costo real de producción de un plato o servicio gastronómico.
- Ausencia de criterios unificados para el cálculo de precios y presupuestos.
- Falta de integración entre recetas, insumos y disponibilidad de stock.
- Escasa consideración de variables operativas que impactan en el costo final de un evento.
- Limitaciones para estimar la rentabilidad de los servicios ofrecidos.
- Dependencia de cálculos individuales para la planificación económica de eventos.

En consecuencia, se identificó como problemática principal la falta de herramientas y criterios de gestión que permitan estimar integralmente los costos asociados a la organización de eventos gastronómicos, dificultando la planificación económica y la elaboración de presupuestos consistentes.

## 💡 Solución propuesta

Se propuso desarrollar un sistema web que permita centralizar la información operativa y comercial del emprendimiento.

### 🎯 Objetivos del proyecto

- Centralizar la información necesaria para la gestión de los emprendimientos gastronómicos.
- Mejorar la gestión de costos y presupuestos de los servicios gastronómicos, mediante herramientas que permitan reducir la dependencia de cálculos y registros manuales.
- Facilitar la comercialización de servicios gastronómicos, permitiendo establecer una interacción entre el emprendimiento y sus clientes sin requerir necesariamente un contacto inicial directo.
- Establecer diferentes niveles de responsabilidad dentro del emprendimiento.

## 🔄 Modelado de procesos (BPMN)

Los diagramas BPMN representan los procesos de negocio identificados y permiten visualizar sus actividades, participantes y flujos de trabajo.

<p align="center">
  <img src="./docs/imagenes/bpmn_1_flujo_del_cliente.drawio.png" height="400px" alt="Flujo del cliente">
  <img src="./docs/imagenes/bpmn_2_gestion_comercial.drawio.png" height="400px" alt="Gestión comercial">
</p>

## 👥 Actores del sistema

Se identificaron los actores que interactúan con el sistema, considerando sus responsabilidades y los diferentes niveles de acceso.

<p align="center">
  <img src="./docs/imagenes/actores.jpg" width="500px" alt="actores.jpg">
</p>

## 📋 Diagramas de Casos de Uso

Los diagramas de Casos de Uso representan las funcionalidades contempladas y las interacciones entre los actores y el sistema.

<p align="center">
  <img src="./docs/imagenes/casos-de-uso.png" height="400px" alt="Diagrama de casos de uso">
</p>

## 🔗 Diagramas de Secuencia

Los diagramas de secuencia representan las interacciones entre los componentes del sistema para la ejecución de las principales operaciones.

<p align="center">
  <img src="./docs/imagenes/diagrama_calcular_costo_de_receta.drawio.png" width="600px" alt="diagrama_calcular_costo_de_receta.drawio.png">
</p>
<p align="center">
  <img src="./docs/imagenes/diagrama_generar_presupuesto_de_evento.drawio.png" width="600px" alt="diagrama_generar_presupuesto_de_evento.drawio.png">
</p>
<p align="center">
  <img src="./docs/imagenes/diagrama_generar_lista_de_compras.drawio.png" width="600px" alt="diagrama_generar_lista_de_compras.drawio.png">
</p>

## 🔗 Diagrama de Estado

<p align="center">
  <img src="./docs/imagenes/diagrama_de_estado.drawio.png" height="400px" alt="diagrama_de_estado.drawio.png">
</p>

## 🏗️ Arquitectura y tecnologías seleccionadas

| Capa | Tecnología |
|---|---|
| **Frontend** | React / Next.js |
| **Backend** | Node.js / Express |
| **Base de datos** | Supabase / PostgreSQL |
| **Infraestructura / despliegue** | Vercel |
| **Control de versiones** | GitLab |

## ⚙️ Principales funcionalidades contempladas

- Gestión de usuarios, roles y autenticación.
- Administración de insumos, unidades y precios.
- Gestión de recetas y cálculo de costos.
- Administración de clientes y servicios gastronómicos.
- Gestión de eventos y presupuestos.
- Gestión de contrataciones y listas de compras.
- Dashboard de gestión.

## 🖥️ Interfaces del sistema

A continuación, se presentan algunas capturas de las interfaces desarrolladas.

<p align="center">
  <img src="./docs/imagenes/vista_cliente.jpg" width="600px" alt="vista_cliente.jpg">
</p>
<p align="center">
  <img src="./docs/imagenes/login_backoffice.jpg" width="600px" alt="login_backoffice.jpg">
</p>
<p align="center">
  <img src="./docs/imagenes/presupuestos.jpg" width="600px" alt="presupuestos.jpg">
</p>
<p align="center">
  <img src="./docs/imagenes/eventos.jpg" width="600px" alt="eventos.jpg">
</p>
<p align="center">
  <img src="./docs/imagenes/recetas.jpg" width="600px" alt="recetas.jpg">
</p>
