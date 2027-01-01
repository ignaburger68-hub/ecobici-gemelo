# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/01/2027 17:04 (hora de Ciudad de México).

## Último pronóstico: 01/01 17:04 a 18:04

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.8 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.98 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 1 / 11 | 0.77 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 1 / 10 | 0.65 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 3 / 25 | 0.47 | 0.00 | 0-6 |
| 112 Av. Morelos-Abraham González | 2 / 20 | 0.39 | 0.00 | 0-5 |
| 263 Sadi Carnot - Gómez Farias | 1 / 25 | 0.34 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 11 / 13 | 0.00 | 0.31 | 8-13 |
| 012 Río Lerma - Villalongín | 9 / 12 | 0.00 | 0.30 | 6-12 |
| 041 Reforma - Av. de la Repúblic | 3 / 24 | 0.28 | 0.00 | 1-8 |
| 085 Rosas Moreno - Sullivan | 8 / 11 | 0.00 | 0.25 | 6-11 |

### Plan recomendado del camión

1. Llevar **5 bicis** de 113 (11/13) a 026 (1/11)
2. Llevar **4 bicis** de 085 (8/11) a 256 (0/22)
3. Llevar **5 bicis** de 012 (9/12) a 010 (3/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3255 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.046 |
| Sin resincronizar | 0.172 | 0.106 |
| Persistencia | 0.160 | 0.087 |
| Persistencia 0/1 | 0.160 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
