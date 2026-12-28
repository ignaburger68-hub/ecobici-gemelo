# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 12:55 (hora de Ciudad de México).

## Último pronóstico: 28/12 12:55 a 13:55

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.4 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.99 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 6-10 |
| 041 Reforma - Av. de la Repúblic | 0 / 26 | 0.97 | 0.00 | 0-6 |
| 098 Emilio Dondé-Av. Balderas | 29 / 29 | 0.00 | 0.91 | 23-29 |
| 260 Av. Juárez-Balderas | 19 / 21 | 0.00 | 0.74 | 16-21 |
| 113 General Prim-Versalles | 11 / 14 | 0.00 | 0.71 | 11-14 |
| 008 Reforma - General Prim | 1 / 16 | 0.70 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 1 / 28 | 0.64 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 2 / 16 | 0.45 | 0.00 | 0-7 |
| 118 Liverpool-Dinamarca | 15 / 19 | 0.00 | 0.42 | 12-19 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 048 (10/10) a 041 (0/26)
2. Llevar **8 bicis** de 113 (11/14) a 256 (0/22)
3. Llevar **8 bicis** de 260 (19/21) a 008 (1/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2952 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
