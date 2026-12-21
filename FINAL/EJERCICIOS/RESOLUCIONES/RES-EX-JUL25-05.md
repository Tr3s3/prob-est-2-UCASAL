---
id: RES-EX-JUL25-05
tipo: "resolucion"
ejercicio: "[[EX-JUL25-05]]"
tags: [pye2, resolucion]
---

# RES-EX-JUL25-05 · Bondad de ajuste: colores de autos en accidentes fatales

> [!success] Resolución completa · **Enunciado:** [[EX-JUL25-05]] · **Teoría:** [[T06-Bondad-de-ajuste-chi-cuadrado|T06]]

## a) Procedimiento del test de bondad de ajuste

1. $H_0$: las frecuencias observadas se ajustan a las proporciones/distribución teórica ($o_i \approx e_i$); $H_1$: no se ajustan.
2. Fijar nivel $\alpha$.
3. Calcular esperadas $e_i = n p_i$.
4. Verificar $e_i \ge 5$.
5. $\chi^{2} = \sum \frac{(o_i-e_i)^{2}}{e_i}$ con $\nu = k - 1 - m$.
6. Comparar con $\chi^{2}_{\alpha,\nu}$ (o p-valor) y decidir.
7. Concluir en el contexto.

## b) Aplicación: ¿las proporciones de color son idénticas?

| Campo | Contenido |
|---|---|
| **Tipo de test** | Bondad de ajuste $\chi^{2}$ (6 categorías equiprobables) |
| **Hipótesis nula** | $H_0$: los colores se distribuyen **por igual** ($p_i = 1/6$) |
| **Hipótesis alternativa** | $H_1$: las proporciones de color **no son idénticas** |
| **Estadístico del test** | $\chi^{2} = \sum_{i=1}^{6}\frac{(o_i-e_i)^{2}}{e_i}$, $\nu = 6-1 = 5$ |
| **El valor p** | $P(\chi^{2}_{5} > 40,00) < 0,001$ |
| **Decisión del test** | **Rechazar $H_0$** al nivel 0,05 |

**Desarrollo:** $n = 600$; esperadas: $e_i = 600/6 = 100$ por color.

| Color | Rojo | Café | Amarillo | Blanco | Gris | Azul |
|---|---|---|---|---|---|---|
| $o_i$ | 75 | 125 | 70 | 80 | 135 | 115 |
| $o_i - e_i$ | −25 | +25 | −30 | −20 | +35 | +15 |
| $(o_i-e_i)^2/e_i$ | 6,25 | 6,25 | 9,00 | 4,00 | 12,25 | 2,25 |

$$\chi^{2} = \frac{625 + 625 + 900 + 400 + 1225 + 225}{100} = \frac{4000}{100} = 40,00$$

**Valor crítico:** $\chi^{2}_{0,05;5} = 11,070$. **Decisión:** $40,00 \gg 11,070$ (p-valor $< 0,001$) → **se rechaza $H_0$**.

**Conclusión:** existe razón suficiente para creer que las proporciones de color **no son idénticas** (sobresalen el gris y el café por sobre lo esperado si todos los colores fueran igualmente probables).

---

**Enunciado:** [[EX-JUL25-05]] · **Volver:** [[00-Indice-de-resoluciones|Índice de resoluciones]]
