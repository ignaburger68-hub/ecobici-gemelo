# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 12:16 (hora de Ciudad de México).

## Último pronóstico: 10/12 12:16 a 13:16

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.8 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 23 / 23 | 0.00 | 0.99 | 20-23 |
| 116 Londres-Roma | 20 / 20 | 0.00 | 0.99 | 14-20 |
| 031 Hamburgo - Insurgentes | 34 / 34 | 0.00 | 0.97 | 27-34 |
| 048 Independencia - Azueta | 1 / 10 | 0.77 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 29 / 30 | 0.00 | 0.71 | 22-29 |
| 041 Reforma - Av. de la Repúblic | 3 / 31 | 0.53 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 12 / 14 | 0.00 | 0.51 | 8-14 |
| 119 Turín-Abraham González | 24 / 27 | 0.00 | 0.43 | 20-27 |
| 256 Gómez Farías-Sadi Carnot | 4 / 19 | 0.36 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 10 / 14 | 0.00 | 0.31 | 7-14 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 114 (23/23) a 041 (3/31)
2. Llevar **5 bicis** de 116 (20/20) a 048 (1/10)
3. Llevar **10 bicis** de 031 (34/34) a 256 (4/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1680 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.046 |
| Sin resincronizar | 0.210 | 0.095 |
| Persistencia | 0.208 | 0.084 |
| Persistencia 0/1 | 0.208 | 0.084 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
