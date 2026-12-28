# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 08:24 (hora de Ciudad de México).

## Último pronóstico: 28/12 08:24 a 09:24

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.7 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 1.00 | 0.00 | 0-2 |
| 026 Reforma - Versalles | 13 / 13 | 0.00 | 0.99 | 9-13 |
| 041 Reforma - Av. de la Repúblic | 1 / 21 | 0.93 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 1 / 10 | 0.88 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 1 / 23 | 0.77 | 0.00 | 0-4 |
| 450 Ramos Arizpe- Av México Teno | 4 / 29 | 0.77 | 0.00 | 0-3 |
| 263 Sadi Carnot - Gómez Farias | 3 / 29 | 0.75 | 0.00 | 0-2 |
| 255 José Rosas Moreno-Guillermo  | 2 / 35 | 0.74 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 4 / 16 | 0.61 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 11 / 14 | 0.00 | 0.54 | 9-14 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 026 (13/13) a 256 (0/21)
2. Llevar **8 bicis** de 113 (11/14) a 041 (1/21)
3. Llevar **20 bicis** de 098 (29/31) a 450 (4/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2933 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
