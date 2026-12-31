# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 11:20 (hora de Ciudad de México).

## Último pronóstico: 31/12 11:20 a 12:20

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.3 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 0 / 11 | 0.99 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 0 / 23 | 0.98 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 0 / 17 | 0.97 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 13 / 14 | 0.00 | 0.83 | 8-14 |
| 113 General Prim-Versalles | 2 / 13 | 0.59 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 4 / 29 | 0.54 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 4 / 24 | 0.46 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 4 / 27 | 0.43 | 0.00 | 0-6 |
| 112 Av. Morelos-Abraham González | 3 / 23 | 0.37 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 27 / 29 | 0.00 | 0.34 | 23-29 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 012 (13/14) a 048 (0/11)
2. Llevar **9 bicis** de 031 (30/35) a 086 (0/17)
3. Llevar **12 bicis** de 003 (27/29) a 114 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3159 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.047 |
| Sin resincronizar | 0.173 | 0.107 |
| Persistencia | 0.162 | 0.090 |
| Persistencia 0/1 | 0.162 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
