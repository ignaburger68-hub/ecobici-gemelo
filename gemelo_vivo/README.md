# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 14:59 (hora de Ciudad de México).

## Último pronóstico: 30/11 14:59 a 15:59

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.3 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 0 / 11 | 0.99 | 0.01 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 1 / 32 | 0.92 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 1 / 30 | 0.85 | 0.00 | 0-5 |
| 255 José Rosas Moreno-Guillermo  | 1 / 33 | 0.85 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 1 / 22 | 0.85 | 0.00 | 0-7 |
| 010 Reforma - Ramírez | 3 / 25 | 0.79 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 13 / 14 | 0.07 | 0.77 | 3-13 |
| 098 Emilio Dondé-Av. Balderas | 2 / 31 | 0.66 | 0.00 | 0-6 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.64 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 4 / 19 | 0.61 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 114 (19/21) a 041 (1/32)
2. Llevar **6 bicis** de 113 (13/14) a 048 (0/11)
3. Llevar **15 bicis** de 107-108 (43/57) a 010 (3/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

975 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.236 | 0.082 |
| Persistencia | 0.238 | 0.058 |
| Persistencia 0/1 | 0.238 | 0.058 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
