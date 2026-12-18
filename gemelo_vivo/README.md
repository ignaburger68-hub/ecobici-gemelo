# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 20:20 (hora de Ciudad de México).

## Último pronóstico: 17/12 20:20 a 21:20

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
| 260 Av. Juárez-Balderas | 18 / 18 | 0.00 | 1.00 | 14-18 |
| 048 Independencia - Azueta | 8 / 8 | 0.00 | 1.00 | 5-8 |
| 115 Roma-Dinamarca | 0 / 23 | 0.99 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.00 | 0.99 | 12-16 |
| 555 Ribera de San Cosme - Insurg | 34 / 34 | 0.00 | 0.99 | 28-34 |
| 012 Río Lerma - Villalongín | 9 / 9 | 0.00 | 0.99 | 5-9 |
| 041 Reforma - Av. de la Repúblic | 25 / 25 | 0.00 | 0.98 | 18-25 |
| 029 Reforma - Bucareli | 32 / 33 | 0.00 | 0.95 | 31-33 |
| 270 De la República-Ponciano Arr | 28 / 29 | 0.00 | 0.90 | 23-29 |
| 026 Reforma - Versalles | 1 / 15 | 0.88 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 260 (18/18) a 115 (0/23)
2. Llevar **11 bicis** de 555 (34/34) a 026 (1/15)
3. Llevar **11 bicis** de 029 (32/33) a 118 (2/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2200 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
