# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 08:43 (hora de Ciudad de México).

## Último pronóstico: 10/12 08:43 a 09:43

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.6 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.95** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 1.00 | 14-15 |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 0.97 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 0 / 20 | 0.96 | 0.00 | 0-7 |
| 118 Liverpool-Dinamarca | 18 / 19 | 0.00 | 0.95 | 16-19 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.95 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 21 / 24 | 0.00 | 0.93 | 21-24 |
| 116 Londres-Roma | 0 / 8 | 0.85 | 0.91 | 8-8 |
| 086 Sullivan-Insurgentes | 3 / 15 | 0.87 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 2 / 15 | 0.84 | 0.00 | 1-9 |
| 119 Turín-Abraham González | 0 / 15 | 0.83 | 0.10 | 4-15 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 113 (14/15) a 256 (1/21)
2. Llevar **17 bicis** de 115 (21/24) a 041 (0/30)
3. Llevar **10 bicis** de 118 (18/19) a 086 (3/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1665 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.211 | 0.095 |
| Persistencia | 0.209 | 0.083 |
| Persistencia 0/1 | 0.209 | 0.083 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
