# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 13:48 (hora de Ciudad de México).

## Último pronóstico: 30/11 13:48 a 14:48

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.6 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.99 | 0.00 | 0-5 |
| 029 Reforma - Bucareli | 0 / 32 | 0.98 | 0.00 | 0-8 |
| 260 Av. Juárez-Balderas | 0 / 15 | 0.98 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 0 / 25 | 0.93 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 13 / 15 | 0.00 | 0.88 | 12-15 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.85 | 0.00 | 0-7 |
| 555 Ribera de San Cosme - Insurg | 1 / 35 | 0.83 | 0.00 | 0-9 |
| 114 Lucerna-Abraham González | 22 / 23 | 0.00 | 0.78 | 17-23 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.70 | 0.00 | 0-4 |
| 255 José Rosas Moreno-Guillermo  | 2 / 31 | 0.70 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 113 (13/15) a 041 (0/31)
2. Llevar **8 bicis** de 114 (22/23) a 260 (0/15)
3. Llevar **12 bicis** de 107-108 (48/57) a 029 (0/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

970 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
