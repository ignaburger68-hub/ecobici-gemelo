# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 07:10 (hora de Ciudad de México).

## Último pronóstico: 16/12 07:10 a 08:10

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.4 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 13 / 13 | 0.00 | 1.00 | 11-13 |
| 041 Reforma - Av. de la Repúblic | 0 / 27 | 1.00 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 0 / 17 | 0.98 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 0.98 | 7-11 |
| 012 Río Lerma - Villalongín | 13 / 14 | 0.01 | 0.89 | 6-14 |
| 086 Sullivan-Insurgentes | 3 / 13 | 0.71 | 0.02 | 0-6 |
| 255 José Rosas Moreno-Guillermo  | 31 / 32 | 0.00 | 0.68 | 19-30 |
| 270 De la República-Ponciano Arr | 28 / 31 | 0.00 | 0.42 | 21-30 |
| 113 General Prim-Versalles | 6 / 11 | 0.00 | 0.42 | 6-11 |
| 031 Hamburgo - Insurgentes | 2 / 34 | 0.31 | 0.00 | 1-11 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 026 (13/13) a 041 (0/27)
2. Llevar **6 bicis** de 012 (13/14) a 086 (3/13)
3. Llevar **5 bicis** de 048 (11/11) a 008 (0/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2073 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.199 | 0.103 |
| Persistencia | 0.198 | 0.093 |
| Persistencia 0/1 | 0.198 | 0.093 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
