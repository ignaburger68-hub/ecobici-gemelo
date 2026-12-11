# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 22:34 (hora de Ciudad de México).

## Último pronóstico: 10/12 22:34 a 23:34

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.7 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.72** y las **devoluciones por 0.78** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 10 | 1.00 | 0.00 | 0-2 |
| 031 Hamburgo - Insurgentes | 0 / 32 | 1.00 | 0.00 | 0-2 |
| 450 Ramos Arizpe- Av México Teno | 28 / 28 | 0.00 | 0.99 | 26-28 |
| 555 Ribera de San Cosme - Insurg | 31 / 31 | 0.00 | 0.99 | 26-31 |
| 048 Independencia - Azueta | 8 / 8 | 0.01 | 0.97 | 4-8 |
| 115 Roma-Dinamarca | 1 / 22 | 0.74 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 1 / 13 | 0.73 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 18 / 19 | 0.00 | 0.68 | 13-19 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 26 | 0.00 | 0.68 | 24-26 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.66 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 555 (31/31) a 031 (0/32)
2. Llevar **8 bicis** de 450 (28/28) a 026 (0/10)
3. Llevar **9 bicis** de 260 (18/19) a 115 (1/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1723 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.047 |
| Sin resincronizar | 0.208 | 0.096 |
| Persistencia | 0.205 | 0.087 |
| Persistencia 0/1 | 0.205 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
