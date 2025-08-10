# Proyecto Final Bases de Datos

**Autores:** Javier Mendoza Guerrero, Bertrán Vidal Campos

---

## Introducción

Proyecto para diseñar, implementar y analizar bases de datos relacionales (MySQL) y no relacionales (MongoDB) con datos de reseñas de productos Amazon. Se incluye análisis en Neo4J, visualización y propuesta de recomendación con machine learning.

---

## Datos y Diseño

- Datos: reseñas de Toys, Video Games, Digital Music, Musical Instruments (JSON).  
- Se asignó un ID único a cada review para relacionar MySQL y MongoDB.  
- MongoDB almacena textos largos y listas; MySQL campos estructurados.  
- Esquema relacional simplificado para evitar costosos JOINs.

---

## Carga de Datos

- Script `load_data.py` conecta y carga en MySQL y MongoDB usando configuración en `configuración.py`.  
- Unificada colección en MongoDB con todas las reviews para facilitar consultas.

---

## Visualización con Dash

- Dashboard interactivo con gráficos (histogramas, nubes de palabras, evolución temporal).  
- Consultas combinadas entre MySQL y MongoDB.  
- Estilos CSS para interfaz clara y profesional.

---

## Neo4J: Análisis y Visualización

### Similitudes Usuarios

- Calcula correlación de Pearson entre usuarios con más reviews (top 30).  
- Crea nodos y relaciones según similitud.

### Enlaces Usuarios-Artículos

- Visualiza relaciones entre usuarios y artículos aleatorios de una categoría.

### Usuarios Multicategoría

- Muestra usuarios que puntuaron 2+ tipos de productos con cantidad por categoría.

### Artículos Populares

- Visualiza top 5 artículos populares (<40 reviews) y usuarios que los puntuaron.  
- Relaciona usuarios con artículos comunes.

---

## Nuevos Datos

- Se agregó archivo `Pet_Supplies_5.json`.  
- Carga ajustada para mantener continuidad en IDs.

---

## Visualización Externa

- Se exploró Tableau y Power BI para métricas clave (reviews por año, popularidad, valoración media, etc).

---

## Machine Learning: Recomendación

- Propuesta: red neuronal MLP para sistema de recomendación.  
- Pasos: preprocesamiento, selección de parámetros, optimización y validación.  
- Ventajas: escalabilidad, modelado complejo.  
- Desventajas: alta computación, interpretación difícil.

---