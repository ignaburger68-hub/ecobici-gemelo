# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 06:27 (hora de Ciudad de México).

## Último pronóstico: 03/12 06:27 a 07:27

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**6.2 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 0 / 13 | 1.00 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 0 / 4 | 0.99 | 0.03 | 0-3 |
| 020 Reforma- Río Támesis | 16 / 17 | 0.00 | 0.71 | 13-17 |
| 086 Sullivan-Insurgentes | 2 / 8 | 0.63 | 0.08 | 0-5 |
| 010 Reforma - Ramírez | 16 / 24 | 0.00 | 0.63 | 19-24 |
| 003 Reforma - Insurgentes | 25 / 26 | 0.00 | 0.62 | 23-26 |
| 012 Río Lerma - Villalongín | 8 / 10 | 0.00 | 0.59 | 7-10 |
| 085 Rosas Moreno - Sullivan | 11 / 14 | 0.00 | 0.42 | 9-14 |
| 116 Londres-Roma | 2 / 21 | 0.25 | 0.00 | 1-7 |
| 118 Liverpool-Dinamarca | 1 / 18 | 0.25 | 0.06 | 4-15 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 010 (16/24) a 113 (0/13)
2. Llevar **3 bicis** de 012 (8/10) a 086 (2/8)
3. Llevar **8 bicis** de 020 (16/17) a 114 (5/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1154 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.108 | 0.039 |
| Sin resincronizar | 0.235 | 0.087 |
| Persistencia | 0.238 | 0.066 |
| Persistencia 0/1 | 0.238 | 0.066 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
