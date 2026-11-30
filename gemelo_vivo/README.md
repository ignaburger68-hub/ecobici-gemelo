# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 14:03 (hora de Ciudad de México).

## Último pronóstico: 30/11 14:03 a 15:03

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.1 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 25 | 0.99 | 0.00 | 0-5 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 0 / 14 | 0.98 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 23 / 23 | 0.00 | 0.98 | 16-23 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.98 | 0.00 | 0-6 |
| 255 José Rosas Moreno-Guillermo  | 1 / 30 | 0.88 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 1 / 32 | 0.81 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 11 / 14 | 0.00 | 0.77 | 10-14 |
| 029 Reforma - Bucareli | 1 / 32 | 0.73 | 0.00 | 0-8 |
| 555 Ribera de San Cosme - Insurg | 1 / 35 | 0.73 | 0.00 | 0-9 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 113 (11/14) a 010 (0/25)
2. Llevar **9 bicis** de 114 (23/23) a 086 (0/16)
3. Llevar **8 bicis** de 116 (17/22) a 012 (0/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

971 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.235 | 0.082 |
| Persistencia | 0.238 | 0.058 |
| Persistencia 0/1 | 0.238 | 0.058 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
