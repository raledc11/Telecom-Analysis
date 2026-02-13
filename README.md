# 📊 Análisis de Clientes – ConnectaTel (LatAm)

## 🎯 Objetivo del Proyecto
El objetivo de este proyecto es analizar el comportamiento de los clientes de **ConnectaTel**, una empresa de telecomunicaciones en Latinoamérica, utilizando datos históricos hasta el año 2024.

A partir del análisis se busca:
- Evaluar patrones de uso de llamadas y mensajes
- Detectar problemas de calidad en los datos
- Identificar segmentos de clientes por edad y nivel de uso
- Generar insights ejecutivos y recomendaciones de negocio

---

## 📁 Datasets Utilizados

El análisis se basa en tres datasets principales:

### 🔹 `plans.csv`
Contiene información sobre los planes disponibles:
- Precio del plan
- Minutos incluidos
- GB incluidos
- Costos por consumo extra

### 🔹 `users_latam.csv`
Información de los clientes:
- Edad
- Ciudad
- Fecha de registro
- Plan contratado
- Indicador de churn

### 🔹 `usage.csv`
Detalle del uso real de los servicios:
- Tipo de evento (`call` o `text`)
- Duración de llamadas
- Longitud de mensajes
- Fecha del evento
- Identificador del usuario

---

## 🧩 Etapas del Análisis Realizadas

El notebook sigue un flujo estructurado y reproducible:

1. **Carga y exploración inicial de datos**
   - Revisión de estructura, tipos de datos y valores nulos

2. **Limpieza de datos**
   - Corrección de valores sentinela (ej. `age = -999`)
   - Tratamiento de valores nulos
   - Conversión y validación de fechas

3. **Análisis de uso por usuario**
   - Agregación de llamadas, mensajes y minutos
   - Creación de métricas de comportamiento

4. **Análisis exploratorio**
   - Histogramas y boxplots
   - Identificación de outliers

5. **Segmentación de clientes**
   - Segmentación por edad
   - Segmentación por nivel de uso

6. **Insights ejecutivos**
   - Identificación de segmentos valiosos
   - Recomendaciones para mejora de planes

---
✍️ Autora

Rocío Alejandra Domínguez Carballo
Proyecto de análisis de datos – Telecomunicaciones
