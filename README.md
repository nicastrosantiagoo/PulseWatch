# Proyecto

# PulseWatch — Plataforma de Datos para SaaS de Monitoreo y Observabilidad

Plataforma de datos de extremo a extremo que simula la operación y analítica de un SaaS de monitoreo de sistemas (estilo Datadog / Sentry). 

El proyecto integra fundamentos de **Bases de Datos** (modelado relacional 3FN, integridad transaccional, optimización con índices y modelado dimensional/BI) con conceptos de **Diseño de Sistemas** (observabilidad, SLAs, métricas de latencia y confiabilidad).

## Objetivos del proyecto
* Diseñar un modelo **OLTP normalizado** que soporte la operación del SaaS (organizaciones, planes, suscripciones, facturación y servicios monitoreados).
* Construir un modelo **OLAP (esquema estrella / Kimball)** separado para responder preguntas de negocio y producto sin impactar la base transaccional.
* Simular volumen real de **eventos de observabilidad** (latencia, tasas de error, incidentes) y optimizar consultas críticas mediante índices y análisis de planes de ejecución (`EXPLAIN`).

## Stack tecnológico
* **Motor de Base de Datos:** MySQL 8.x (SQL / procedimientos almacenados y vistas)
* **Cliente de modelado y consulta:** MySQL Workbench
* **Generación de datos sintéticos:** Python (opcional, para poblar volumen y simular casos de borde)
* **Documentación:** Markdown + diagramas DER

## Arquitectura / Hoja de ruta
* **V1 — Núcleo transaccional y analítica de negocio:** Gestión de clientes, planes (*Free*, *Pro*, *Enterprise*), suscripciones, facturas/pagos y KPIs SaaS (MRR, ARR, *churn*, conversión de *trial* a pago).
* **V2 — Observabilidad y performance:** Ingesta de logs/métricas de uso, incidentes/alertas, cálculo de SLAs (percentiles p50/p95/p99, tasa de error, MTTR) y *tuning* de consultas con `EXPLAIN`.

## Estructura del repositorio
* `/sql` — Scripts ordenados de creación DDL, carga de datos, modelo dimensional y consultas.
* `/docs` — DERs exportados, diccionario de datos, decisiones técnicas (ADRs) y pruebas de performance.
* `/scripts` — Utilidades para generación de datos sintéticos.
