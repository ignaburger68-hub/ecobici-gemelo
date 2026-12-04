# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 15:04 (hora de Ciudad de México).

## Último pronóstico: 04/12 15:03 a 16:03

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.8 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 26 | 0.99 | 0.00 | 0-2 |
| 086 Sullivan-Insurgentes | 14 / 15 | 0.00 | 0.93 | 10-15 |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.91 | 0.00 | 0-9 |
| 113 General Prim-Versalles | 14 / 14 | 0.03 | 0.91 | 6-14 |
| 085 Rosas Moreno - Sullivan | 2 / 13 | 0.85 | 0.00 | 0-5 |
| 116 Londres-Roma | 16 / 17 | 0.00 | 0.82 | 9-17 |
| 256 Gómez Farías-Sadi Carnot | 1 / 20 | 0.82 | 0.00 | 0-8 |
| 048 Independencia - Azueta | 1 / 8 | 0.78 | 0.15 | 0-7 |
| 008 Reforma - General Prim | 3 / 14 | 0.72 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 3 / 14 | 0.68 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 086 (14/15) a 263 (0/26)
2. Llevar **8 bicis** de 116 (16/17) a 085 (2/13)
3. Llevar **6 bicis** de 113 (14/14) a 041 (0/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1260 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.044 |
| Sin resincronizar | 0.220 | 0.094 |
| Persistencia | 0.222 | 0.078 |
| Persistencia 0/1 | 0.222 | 0.078 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
