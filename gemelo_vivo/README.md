# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 09:07 (hora de Ciudad de México).

## Último pronóstico: 04/12 09:07 a 10:07

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.8 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 11 / 11 | 0.00 | 1.00 | 8-11 |
| 086 Sullivan-Insurgentes | 0 / 14 | 0.99 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 0 / 13 | 0.95 | 0.00 | 0-7 |
| 255 José Rosas Moreno-Guillermo  | 1 / 31 | 0.84 | 0.00 | 0-3 |
| 117 Londres-Nápoles | 18 / 24 | 0.00 | 0.74 | 20-24 |
| 263 Sadi Carnot - Gómez Farias | 1 / 27 | 0.73 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 2 / 28 | 0.71 | 0.00 | 0-6 |
| 116 Londres-Roma | 15 / 18 | 0.00 | 0.68 | 10-18 |
| 048 Independencia - Azueta | 1 / 10 | 0.58 | 0.04 | 1-7 |
| 020 Reforma- Río Támesis | 2 / 21 | 0.56 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 113 (11/11) a 086 (0/14)
2. Llevar **14 bicis** de 117 (18/24) a 041 (2/28)
3. Llevar **8 bicis** de 116 (15/18) a 255 (1/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1235 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.043 |
| Sin resincronizar | 0.221 | 0.092 |
| Persistencia | 0.224 | 0.076 |
| Persistencia 0/1 | 0.224 | 0.076 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
