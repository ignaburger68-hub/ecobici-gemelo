# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 11:35 (hora de Ciudad de México).

## Último pronóstico: 30/12 11:35 a 12:35

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.6 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 18 / 18 | 0.00 | 0.99 | 13-18 |
| 048 Independencia - Azueta | 0 / 11 | 0.98 | 0.00 | 0-4 |
| 031 Hamburgo - Insurgentes | 34 / 35 | 0.00 | 0.82 | 30-35 |
| 086 Sullivan-Insurgentes | 1 / 17 | 0.76 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 28 / 29 | 0.00 | 0.72 | 25-29 |
| 026 Reforma - Versalles | 2 / 14 | 0.49 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 13 / 15 | 0.00 | 0.48 | 11-15 |
| 012 Río Lerma - Villalongín | 12 / 14 | 0.00 | 0.38 | 8-14 |
| 041 Reforma - Av. de la Repúblic | 4 / 26 | 0.33 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 2 / 21 | 0.33 | 0.00 | 1-7 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 031 (34/35) a 048 (0/11)
2. Llevar **8 bicis** de 118 (18/18) a 086 (1/17)
3. Llevar **7 bicis** de 117 (28/29) a 026 (2/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3089 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.085 | 0.047 |
| Sin resincronizar | 0.175 | 0.107 |
| Persistencia | 0.165 | 0.089 |
| Persistencia 0/1 | 0.165 | 0.089 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
