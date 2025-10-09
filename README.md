# InsightDom

**InsightDom** es un sistema de gestión de pacientes con análisis de métricas de salud desarrollado en Python.  
Permite registrar, visualizar y analizar datos clínicos, diferenciando entre usuarios tipo **paciente** y **doctor**.  
El sistema emplea **Pandas** y **Matplotlib** para el manejo de datos y generación de gráficos.

---

## Características principales

- Gestión de usuarios (pacientes y doctores)
- Registro y almacenamiento de pacientes en archivos CSV
- Cálculo automático del **IMC** y su clasificación
- Visualización de:
  - Evolución temporal de métricas (peso, altura, IMC)
  - Distribución de clasificaciones de IMC
  - Riesgo cardiovascular y cerebral
- Exportación de reportes personalizados en formato CSV
- Gráficos dinámicos con **Matplotlib**
- Modo interactivo mediante consola

---

## Requisitos

Asegúrate de tener instalado **Python 3.8+** y las siguientes librerías:

```bash
pip install pandas matplotlib
