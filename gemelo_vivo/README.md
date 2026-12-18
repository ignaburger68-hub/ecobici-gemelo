# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 19:51 (hora de Ciudad de México).

## Último pronóstico: 17/12 19:51 a 20:51

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.3 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.72** y las **devoluciones por 0.78** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 29 / 29 | 0.00 | 1.00 | 25-29 |
| 041 Reforma - Av. de la Repúblic | 25 / 25 | 0.00 | 1.00 | 20-25 |
| 029 Reforma - Bucareli | 34 / 34 | 0.00 | 0.99 | 30-34 |
| 118 Liverpool-Dinamarca | 0 / 16 | 0.99 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 8 / 8 | 0.02 | 0.99 | 5-8 |
| 116 Londres-Roma | 23 / 23 | 0.00 | 0.98 | 15-23 |
| 555 Ribera de San Cosme - Insurg | 31 / 33 | 0.00 | 0.96 | 28-33 |
| 270 De la República-Ponciano Arr | 28 / 29 | 0.00 | 0.96 | 26-29 |
| 113 General Prim-Versalles | 0 / 14 | 0.95 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 16 / 19 | 0.00 | 0.93 | 17-19 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 555 (31/33) a 118 (0/16)
2. Llevar **15 bicis** de 041 (25/25) a 115 (1/23)
3. Llevar **11 bicis** de 029 (34/34) a 026 (1/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2198 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.094 | 0.050 |
| Sin resincronizar | 0.196 | 0.105 |
| Persistencia | 0.193 | 0.096 |
| Persistencia 0/1 | 0.193 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
