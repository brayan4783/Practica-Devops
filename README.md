# Práctica DevOps - Automatización con GitHub Actions

## ¿Qué es DevOps?

DevOps es una filosofía y conjunto de prácticas que busca unir el desarrollo de software (Development) con la operación de sistemas (Operations). El objetivo principal es automatizar y optimizar el proceso de desarrollo, pruebas y despliegue de aplicaciones, permitiendo entregas más rápidas, confiables y de mejor calidad.

## Conceptos Clave

### Development (Desarrollo)
Es la fase donde los desarrolladores escriben el código de la aplicación. En DevOps, los desarrolladores deben pensar también en cómo se ejecutará su código en producción.

### Operations (Operaciones)
Es la fase donde se mantienen y operan los sistemas en producción. Con DevOps, el equipo de operaciones está involucrado desde el inicio del desarrollo.

## ¿Para Qué Sirve DevOps?

- **Automatizar procesos**: Reducir trabajo manual y errores humanos.
- **Entregar más rápido**: Desplegar cambios con mayor frecuencia y seguridad.
- **Mejorar la calidad**: Detectar problemas antes de que lleguen a producción.
- **Aumentar la confiabilidad**: Monitorear continuamente el funcionamiento de las aplicaciones.
- **Mejor comunicación**: Los equipos de desarrollo y operaciones trabajan juntos.

## Etapas Principales del Proceso DevOps

### 1. Planificación
Se definen los requerimientos del proyecto, se planifican las características a desarrollar y se establecen los objetivos de la aplicación.

### 2. Desarrollo o Codificación
Los desarrolladores escriben el código de la aplicación siguiendo buenas prácticas y estándares de calidad.

### 3. Integración Continua (CI)
El código se integra automáticamente en un repositorio compartido. Se ejecutan pruebas automáticas para verificar que el código nuevo no rompa la aplicación existente.

### 4. Pruebas
Se realizan pruebas automáticas y manuales para garantizar que la aplicación funciona correctamente. Incluye pruebas unitarias, de integración y de aceptación.

### 5. Entrega Continua (CD)
La aplicación se prepara automáticamente para ser enviada a producción. El código pasa por todos los controles de calidad y está listo para ser desplegado en cualquier momento.

### 6. Despliegue
La aplicación se instala en los servidores de producción donde los usuarios finales pueden acceder a ella. En DevOps, este proceso es automático.

### 7. Monitoreo
Se supervisa continuamente el funcionamiento de la aplicación en producción. Se registran errores, se mide el rendimiento y se recopila información para mejoras futuras.

---

## Proyecto: Automatización Sencilla

Este repositorio contiene:

- **index.html**: Una página web simple que representa la aplicación.
- **.github/workflows/main.yml**: Un flujo de trabajo de GitHub Actions que se ejecuta automáticamente cuando se realiza un push a la rama main.

### El Workflow Realiza:

1. Se activa automáticamente cuando hay un push a la rama main.
2. Descarga el código del repositorio.
3. Verifica que los archivos del proyecto existen.
4. Muestra un mensaje de éxito.
5. Lista los archivos del proyecto.

---

## Cómo Ejecutar la Práctica

1. Haz un push a la rama `main`.
2. Ve a la pestaña **Actions** en tu repositorio de GitHub.
3. Observa cómo se ejecuta automáticamente el workflow.
4. Verifica que el proceso se completó exitosamente.

---

**Autor**: Esteban Cornelio de la Rosa Rosario 3-24-6563 
**Fecha**: 2026  
**Objetivo**: Demostrar el concepto de automatización en DevOps usando GitHub Actions.
