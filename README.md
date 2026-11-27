# 🚀 PROYECTO 05 | Motor de Segmentación de Clientes
### Sistema de clasificación de clientes basado en el modelo RFM simplificado

---

## 🎯 OBJETIVO DE NEGOCIO

Desarrollar un motor de segmentación capaz de clasificar automáticamente la cartera de clientes según su comportamiento de compra.

El objetivo es proporcionar al departamento de Marketing información estratégica para diseñar campañas personalizadas, mejorar la fidelización y detectar oportunidades de negocio.

## ⚙️ FUNCIONALIDADES PRINCIPALES

El programa analiza tres indicadores clave del comportamiento de compra:

| Indicador | Descripción |
|---|---|
| **Recencia (R)** | Número de días transcurridos desde la última compra. |
| **Frecuencia (F)** | Número total de compras realizadas por el cliente. |
| **Valor Monetario (M)** | Cantidad total de dinero gastada por el cliente. |

### 1. Definición de reglas de negocio
Evaluación individual de cada cliente mediante sus métricas de recencia, frecuencia y valor monetario.

### 2. Clasificación automática
Asignación de un segmento comercial a cada cliente mediante estructuras condicionales `if / elif / else`.

Los perfiles identificados son:

- 🏆 **VIP:** Clientes de alto valor y comportamiento de compra destacado.
- 💎 **Leal:** Clientes recurrentes con una relación estable con el negocio.
- ⚠️ **En riesgo:** Clientes que llevan tiempo sin comprar y requieren atención.
- 🆕 **Nuevo:** Clientes recientemente incorporados a la cartera.
- 🔴 **Inactivo:** Clientes que presentan una ausencia prolongada de actividad.

### 3. Análisis y resumen de la cartera
Generación de información consolidada para conocer el estado de la cartera:

- Número de clientes por segmento.
- Distribución de clientes según su perfil.
- Ingresos generados por cada categoría.
- Contribución económica de cada grupo al negocio.

---

## 📊 VALOR PARA EL NEGOCIO

La segmentación permite transformar datos de compra en información útil para la toma de decisiones.

| Segmento | Estrategia de Marketing |
|---|---|
| VIP | Recompensas exclusivas y beneficios premium. |
| Leal | Programas de fidelización y promociones especiales. |
| En riesgo | Campañas de recuperación y reactivación. |
| Nuevo | Acciones de bienvenida y captación de confianza. |
| Inactivo | Campañas de reactivación y recuperación. |

## 🛠️ TECNOLOGÍAS Y CONCEPTOS

- **Lenguaje:** Python 3.
- **Estructuras de datos:** Listas y diccionarios.
- **Lógica de programación:** Condicionales `if / elif / else`.
- **Procesamiento:** Bucles e iteración de registros.
- **Funciones:** Organización y reutilización del código.
- **Análisis:** Agregación de datos y cálculos estadísticos básicos.

## 💡 RESULTADO ESPERADO

Un sistema capaz de procesar una cartera de clientes, identificar automáticamente sus perfiles de compra y generar un resumen económico por segmento.

**De los datos a las decisiones: comprender el comportamiento del cliente para impulsar el crecimiento del negocio.**

---

