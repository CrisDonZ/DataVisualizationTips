# 📊 TipsCharts

Notebook de práctica de visualización de datos usando el dataset **Tips** de Seaborn, comparando la sintaxis y opciones de **Matplotlib** y **Seaborn**.

---

##  Descripción

Se construyen los mismos gráficos en ambas librerías para entender las diferencias entre ellas, cuándo usar cada una y cómo personalizar el aspecto visual de las gráficas ejercicio tomado de https://roadmap.sh/projects/data-visualization-tutorial.

---

## 📈 Gráficos realizados

| Gráfico | Variable(s) |
|---|---|
| Histograma | `total_bill` |
| Bar Chart | Promedio de `tip` por `day` |
| Box Plot | Distribución de `tip` por `day` |
| Scatter Plot | `total_bill` vs `tip` por `time` |
| Heatmap | Correlación entre `total_bill`, `tip` y `size` |

Cada gráfico está construido dos veces: una con **Matplotlib** y otra con **Seaborn**.

---

# Tecnologías usadas

- Python 3.x
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook / VS Code

---

# Cómo ejecutar

```bash
pip install pandas matplotlib seaborn jupyter
jupyter notebook tips_charts.ipynb
```

---

# Dataset

Dataset `tips` integrado en Seaborn. Se carga directamente con:

```python
tips = sns.load_dataset("tips")
```

No requiere descarga externa.
