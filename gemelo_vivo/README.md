# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 17:57 (hora de Ciudad de México).

## Último pronóstico: 28/12 17:57 a 18:57

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.9 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.85** y las **devoluciones por 0.88** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 15 / 15 | 0.00 | 1.00 | 11-15 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 1.00 | 31-33 |
| 008 Reforma - General Prim | 15 / 15 | 0.00 | 1.00 | 11-15 |
| 031 Hamburgo - Insurgentes | 32 / 33 | 0.00 | 0.96 | 29-33 |
| 098 Emilio Dondé-Av. Balderas | 27 / 28 | 0.00 | 0.93 | 24-28 |
| 116 Londres-Roma | 21 / 22 | 0.00 | 0.85 | 17-22 |
| 260 Av. Juárez-Balderas | 14 / 18 | 0.00 | 0.83 | 15-18 |
| 026 Reforma - Versalles | 11 / 12 | 0.00 | 0.79 | 8-12 |
| 012 Río Lerma - Villalongín | 1 / 15 | 0.64 | 0.00 | 0-6 |
| 270 De la República-Ponciano Arr | 13 / 25 | 0.00 | 0.50 | 17-25 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 029 (33/33) a 114 (2/23)
2. Llevar **10 bicis** de 031 (32/33) a 012 (1/15)
3. Llevar **12 bicis** de 086 (15/15) a 263 (3/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2973 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.179 | 0.107 |
| Persistencia | 0.169 | 0.090 |
| Persistencia 0/1 | 0.169 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
