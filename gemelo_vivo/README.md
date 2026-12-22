# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 11:13 (hora de Ciudad de México).

## Último pronóstico: 22/12 11:13 a 12:13

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.7 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.79** y las **devoluciones por 0.82** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más cálido (> 3 °C) | 0.925 | 0.927 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 32 | 0.99 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.82 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 23 / 24 | 0.00 | 0.72 | 18-24 |
| 260 Av. Juárez-Balderas | 1 / 19 | 0.65 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.59 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 8 / 9 | 0.01 | 0.58 | 3-9 |
| 098 Emilio Dondé-Av. Balderas | 29 / 31 | 0.00 | 0.53 | 27-31 |
| 117 Londres-Nápoles | 27 / 30 | 0.00 | 0.52 | 25-30 |
| 450 Ramos Arizpe- Av México Teno | 2 / 31 | 0.51 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 16 / 19 | 0.00 | 0.41 | 13-19 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 115 (23/24) a 041 (0/32)
2. Llevar **8 bicis** de 117 (27/30) a 086 (1/16)
3. Llevar **7 bicis** de 098 (29/31) a 260 (1/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2518 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.188 | 0.107 |
| Persistencia | 0.185 | 0.095 |
| Persistencia 0/1 | 0.185 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
