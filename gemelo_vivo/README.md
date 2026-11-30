# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 08:07 (hora de Ciudad de México).

## Último pronóstico: 30/11 08:07 a 09:07

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**7.3 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 1.00 | 0.00 | 0-1 |
| 255 José Rosas Moreno-Guillermo  | 0 / 32 | 0.99 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 0 / 27 | 0.99 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 1 / 24 | 0.95 | 0.00 | 2-13 |
| 256 Gómez Farías-Sadi Carnot | 0 / 12 | 0.93 | 0.01 | 1-8 |
| 086 Sullivan-Insurgentes | 1 / 14 | 0.93 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 1 / 10 | 0.90 | 0.00 | 0-3 |
| 098 Emilio Dondé-Av. Balderas | 2 / 29 | 0.86 | 0.00 | 0-2 |
| 450 Ramos Arizpe- Av México Teno | 8 / 27 | 0.83 | 0.00 | 0-2 |
| 555 Ribera de San Cosme - Insurg | 7 / 29 | 0.69 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 115 (13/21) a 263 (0/29)
2. Llevar **13 bicis** de 117 (15/28) a 041 (0/27)
3. Llevar **12 bicis** de 107-108 (37/58) a 255 (0/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

946 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.035 |
| Sin resincronizar | 0.235 | 0.082 |
| Persistencia | 0.237 | 0.058 |
| Persistencia 0/1 | 0.237 | 0.058 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
