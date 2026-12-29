# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 13:01 (hora de Ciudad de México).

## Último pronóstico: 29/12 13:00 a 14:00

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.1 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 28 | 0.99 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 0 / 10 | 0.99 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 0 / 20 | 0.98 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.74 | 0.00 | 0-5 |
| 098 Emilio Dondé-Av. Balderas | 28 / 29 | 0.00 | 0.71 | 24-29 |
| 012 Río Lerma - Villalongín | 1 / 15 | 0.70 | 0.00 | 0-4 |
| 450 Ramos Arizpe- Av México Teno | 1 / 29 | 0.68 | 0.00 | 0-5 |
| 119 Turín-Abraham González | 2 / 28 | 0.63 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 2 / 14 | 0.52 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 2 / 23 | 0.40 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 098 (28/29) a 041 (0/28)
2. Llevar **6 bicis** de 029 (29/33) a 048 (0/10)
3. Llevar **8 bicis** de 031 (32/37) a 020 (0/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3024 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.086 | 0.047 |
| Sin resincronizar | 0.177 | 0.107 |
| Persistencia | 0.167 | 0.090 |
| Persistencia 0/1 | 0.167 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
