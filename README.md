# 🧪 Test A/B y Priorización de Hipótesis para Aumentar la Tasa de Conversión

## 🎯 Objetivo de Negocio
Validar estadísticamente si una nueva versión de la página (Grupo B) genera un aumento significativo en la tasa de conversión y en los ingresos, en comparación con la versión actual (Grupo A).

## 💡 Resumen y Solución de Negocio
Se implementó un **Test A/B** después de una priorización de hipótesis (marco ICE/RICE implícito) para evaluar el impacto de un cambio en la plataforma. Se utilizó la **Inferencia Estadística (Pruebas T de Student)** y la **normalización de datos** (eliminación de outliers) para asegurar la validez de los resultados. El análisis confirmó un aumento robusto en el **ratio de conversión**.

---

## 📊 Impacto y Conclusiones
* **Aumento Directo en Ingresos:** El Grupo B demostró un **aumento estadísticamente significativo en la conversión** de usuarios, lo que se traduce directamente en mayores ingresos para la empresa sin afectar el valor promedio del pedido.
* **Toma de Decisiones basada en Datos:** Se concluyó que el test podía detenerse prematuramente, ya que los resultados eran claros y estables, permitiendo una rápida implementación de la versión ganadora.
* **Habilidad Clave:** Dominio del **A/B Testing** y de la **Estadística Inferencial**, demostrando la capacidad de transformar una idea de negocio en una decisión probada y rentable.

---

## 🛠️ Stack Tecnológico
* **Lenguaje:** Python
* **Librerías Clave:** `SciPy (st.mannwhitneyu, pruebas t)`, `Pandas`, `Matplotlib` (Gráficos acumulativos).
* **Metodología:** **A/B Testing**, Inferencia Estadística, Manejo y Filtrado de Outliers (para datos de ingresos).
