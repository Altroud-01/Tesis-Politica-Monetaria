# Blindaje, atrapamiento y madurez de la deuda: la respuesta dinámica de las firmas a los shocks monetarios

**Tesis de Maestría en Economía · Universidad del Norte (Barranquilla, Colombia)**
Autor: José David Mendoza Pérez

*[English summary below](#english-summary)*

---

## Resumen

Este proyecto estudia cómo los shocks de política monetaria afectan la **estructura de vencimientos de la deuda** de las empresas no financieras en Colombia. Con datos de la Superintendencia de Sociedades (2015-2024) y un enfoque de **proyecciones locales**, se encuentra un patrón no lineal de "blindaje y atrapamiento": en el corto plazo las firmas sostienen su estructura de deuda preexistente, pero a mediano plazo aumenta su dependencia del financiamiento de corto plazo. Los efectos son heterogéneos entre sectores y tamaños de firma, y la transmisión es asimétrica: los shocks contractivos tienen efectos de mayor magnitud que los expansivos, un resultado consistente con un mecanismo de *pushing on a string* en la estructura de vencimientos. El trabajo aporta evidencia sobre un canal de transmisión microeconómico poco explorado en el contexto colombiano.

## Pregunta de investigación

¿Cómo cambia la composición plazo corto / plazo largo de la deuda corporativa colombiana ante shocks monetarios, y para qué tipo de firmas y sectores es más fuerte el efecto?

## Datos

- **Balances de las empresas:** estados financieros NIIF (estado de situación financiera) de la Superintendencia de Sociedades, vía datos abiertos ([datos.gov.co](https://www.datos.gov.co)).
- **Expectativas de tasa de política:** Encuesta Mensual de Expectativas de Analistas Económicos del Banco de la República ([SUAMECA](https://suameca.banrep.gov.co/estadisticas-economicas/encuestas)).
- **Panel balanceado 2015-2024:** de 43.025 firmas iniciales quedan **13.204** con información completa (12.654 del sector real).
- **Variable dependiente:** proporción de deuda financiera de corto plazo sobre la deuda financiera total, construida con los criterios de la NIC 1.

## Metodología

1. **Shock monetario:** sorpresa de política al estilo Romer y Romer (2004), calculada como la diferencia entre la tasa observada y la expectativa del mercado del mes anterior. Se suman las sorpresas mensuales para obtener un shock anual, ortogonalizado respecto al período COVID-19.
2. **Estimación:** proyecciones locales (Jordà, 2005) para los horizontes h = 0, …, 4 años, con efectos fijos de firma y controles rezagados (log de activos, log de liquidez y proporción de deuda de corto plazo). Errores estándar agrupados por firma y año.
3. **Asimetría:** los shocks mensuales se clasifican como contractivos (por encima del percentil 75) o expansivos (por debajo del percentil 25) antes de agregarse a nivel anual.
4. **Heterogeneidad:** por sector (según intensidad de colateral tangible) y por tamaño de firma (NIIF Plenas frente a NIIF Pymes).

## Resultados principales

Efecto sobre la proporción de deuda de corto plazo, en puntos porcentuales. \*\*\* p<0,01 · \*\* p<0,05 · \* p<0,10.

| Resultado | Coeficiente |
|---|---|
| Shock agregado, h = 3 | +0,98\*\* |
| Shock agregado, h = 4 | +2,50\*\*\* |
| Shock contractivo, h = 2 | +1,55\*\*\* |
| Shock expansivo, h = 2 | −0,65\*\*\* |
| Pymes, shock contractivo, h = 0 | +0,32\*\*\* |
| Pymes, shock contractivo, h = 2 | +1,74\*\*\* |
| NIIF Plenas, shock contractivo, h = 2 | +1,24\* |
| NIIF Plenas, shock expansivo, h = 4 | +1,19\*\* |

- **Asimetría:** a dos años, el efecto de un shock contractivo es aproximadamente 2,4 veces el de uno expansivo (1,55 frente a 0,65 en valor absoluto).
- **Tamaño:** las Pymes responden desde el primer año; las empresas bajo NIIF Plenas muestran una resistencia inicial mayor.
- **Sectores:** a h = 2, con shocks contractivos, los aumentos más grandes se observan en Alojamiento y Comida (+4,39\*\*\*), Arte y Otros (+4,09\*\*\*), Comercio (+2,00\*\*\*), Construcción (+1,57\*\*) y Manufactura (+1,14\*\*).

## Robustez

- **Muestra hasta 2023:** el efecto agregado en h = 4 se mantiene (+2,35\*\*\*).
- **Panel no balanceado:** a h = 2 los efectos se atenúan pero conservan signo y significancia (contractivo +1,05\*\*\*; expansivo −0,42\*\*\*).
- **Umbral de clasificación:** a h = 2, el efecto contractivo es significativo con los umbrales p90/p10, p80/p20 y p75/p25 (de +1,55 a +1,84).
- **Prueba de falsificación:** la tangibilidad de activos no responde de forma económicamente relevante al shock.
- **Prueba de placebo temporal** y **medida alternativa del shock** (tasa de política): ver la tesis.

## Limitaciones

- El panel balanceado excluye firmas que salen de la muestra. La comparación con el panel no balanceado sugiere que los coeficientes del panel balanceado son una cota superior del efecto para la población general.
- Las partidas de deuda faltantes se reemplazaron por cero, un supuesto que puede sesgar hacia cero las variables con reporte irregular.
- A h = 4, el efecto contractivo solo es significativo con el umbral más restrictivo (p90/p10).
- La prueba de placebo muestra coeficientes significativos en h = −2 para el shock agregado y el contractivo, lo que se interpreta en la tesis como posible reversión de tendencia.
- La tasa de política como medida alternativa del shock arroja una dinámica distinta, coherente con su posible endogeneidad.
- La segmentación NIIF Plenas / Pymes es una aproximación al acceso a mercados de capitales.

## Herramientas

Python (limpieza de datos, construcción del panel y estimación).

## Replicación

<!-- TODO: describir aquí la estructura real del repositorio (carpetas de código, orden de ejecución, dependencias) y cómo obtener los datos desde las fuentes públicas enlazadas arriba. -->

## Documento completo

[Tesis de Maestría.pdf](https://github.com/Altroud-01/Tesis-Politica-Monetaria/blob/d0522f5a7ae2efb60de2b89ba56e099b640def09/tesis_es.pdf)

---

## English summary

This project studies how monetary policy shocks affect the **debt maturity structure** of non-financial firms in Colombia. Using Superintendencia de Sociedades data (2015-2024) and **local projections**, it finds a non-linear "shielding and trapping" pattern: in the short run firms keep their pre-existing debt structure, while in the medium run their reliance on short-term debt increases. Effects are heterogeneous across sectors and firm sizes, and transmission is asymmetric: contractionary shocks have larger effects than expansionary ones, consistent with a *pushing on a string* mechanism in corporate debt maturity.

**Data:** balanced panel of 13,204 Colombian firms (2015-2024) built from IFRS balance sheets; monetary shocks constructed Romer-Romer style from the Banco de la República's monthly analyst expectations survey.

**Key results:** at two years, contractionary shocks raise the short-term debt share by 1.55 pp (p<0.01) versus a 0.65 pp decrease for expansionary shocks (p<0.01), a ratio of about 2.4. SMEs respond from year 0 (+0.32 pp, p<0.01), and the aggregate effect reaches +2.50 pp at year 4 (p<0.01). Results hold with a sample ending in 2023, an unbalanced panel, and alternative classification thresholds.

*Full thesis in Spanish.*
