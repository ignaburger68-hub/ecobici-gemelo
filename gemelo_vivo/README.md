# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 10:16 (hora de Ciudad de México).

## Último pronóstico: 22/12 10:16 a 11:16

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.1 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.85** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 32 | 1.00 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 0.99 | 11-14 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.99 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 0 / 15 | 0.98 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 0.97 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 12 / 13 | 0.00 | 0.77 | 9-13 |
| 117 Londres-Nápoles | 28 / 30 | 0.00 | 0.71 | 26-30 |
| 450 Ramos Arizpe- Av México Teno | 1 / 31 | 0.63 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 16 / 19 | 0.00 | 0.54 | 15-19 |
| 115 Roma-Dinamarca | 23 / 25 | 0.00 | 0.49 | 19-25 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (14/14) a 041 (0/32)
2. Llevar **9 bicis** de 117 (28/30) a 086 (0/16)
3. Llevar **7 bicis** de 026 (12/13) a 012 (0/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2514 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.049 |
| Sin resincronizar | 0.188 | 0.107 |
| Persistencia | 0.185 | 0.095 |
| Persistencia 0/1 | 0.185 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
