# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 11:16 (hora de Ciudad de México).

## Último pronóstico: 28/12 11:16 a 12:16

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.2 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 16 | 0.99 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 1 / 28 | 0.85 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 1 / 17 | 0.75 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 1 / 26 | 0.70 | 0.00 | 0-3 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.70 | 26-30 |
| 256 Gómez Farías-Sadi Carnot | 2 / 22 | 0.47 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 8 / 10 | 0.04 | 0.42 | 2-9 |
| 085 Rosas Moreno - Sullivan | 3 / 11 | 0.39 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 15 / 18 | 0.00 | 0.26 | 11-17 |
| 041 Reforma - Av. de la Repúblic | 6 / 26 | 0.11 | 0.00 | 2-9 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 098 (29/30) a 270 (1/28)
2. Llevar **7 bicis** de 118 (15/18) a 008 (0/16)
3. Llevar **9 bicis** de 117 (20/31) a 086 (1/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2945 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.180 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
