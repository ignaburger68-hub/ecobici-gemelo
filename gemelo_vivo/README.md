# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 20:34 (hora de Ciudad de México).

## Último pronóstico: 17/12 20:34 a 21:34

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.2 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.72** y las **devoluciones por 0.78** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 8 / 8 | 0.00 | 1.00 | 5-8 |
| 026 Reforma - Versalles | 0 / 15 | 0.99 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 18 / 19 | 0.00 | 0.99 | 17-19 |
| 012 Río Lerma - Villalongín | 9 / 9 | 0.00 | 0.99 | 5-9 |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.00 | 0.99 | 10-16 |
| 029 Reforma - Bucareli | 32 / 33 | 0.00 | 0.98 | 29-33 |
| 118 Liverpool-Dinamarca | 0 / 16 | 0.98 | 0.00 | 0-4 |
| 116 Londres-Roma | 22 / 23 | 0.00 | 0.86 | 18-23 |
| 115 Roma-Dinamarca | 1 / 23 | 0.84 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 25 / 26 | 0.00 | 0.83 | 19-26 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 029 (32/33) a 115 (1/23)
2. Llevar **12 bicis** de 260 (18/19) a 026 (0/15)
3. Llevar **10 bicis** de 086 (16/16) a 118 (0/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2201 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.094 | 0.050 |
| Sin resincronizar | 0.195 | 0.105 |
| Persistencia | 0.193 | 0.096 |
| Persistencia 0/1 | 0.193 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
