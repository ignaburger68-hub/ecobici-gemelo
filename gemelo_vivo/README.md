# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 13:09 (hora de Ciudad de México).

## Último pronóstico: 28/12 13:09 a 14:09

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.4 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 26 | 0.98 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 20 / 21 | 0.00 | 0.86 | 17-21 |
| 113 General Prim-Versalles | 12 / 14 | 0.00 | 0.84 | 11-14 |
| 098 Emilio Dondé-Av. Balderas | 28 / 29 | 0.00 | 0.82 | 25-29 |
| 008 Reforma - General Prim | 1 / 16 | 0.69 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 17 / 19 | 0.00 | 0.66 | 14-19 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.65 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 1 / 22 | 0.57 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 2 / 28 | 0.46 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 7 / 10 | 0.02 | 0.43 | 4-10 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (12/14) a 041 (0/26)
2. Llevar **9 bicis** de 260 (20/21) a 008 (1/16)
3. Llevar **7 bicis** de 098 (28/29) a 086 (1/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2953 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.180 | 0.107 |
| Persistencia | 0.169 | 0.091 |
| Persistencia 0/1 | 0.169 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
