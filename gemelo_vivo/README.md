# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 10:59 (hora de Ciudad de México).

## Último pronóstico: 27/12 10:59 a 11:59

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.4 °C** · sin lluvia · viento 4 km/h · día fin de semana

El clima multiplica los **retiros por 0.94** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 0 / 14 | 0.99 | 0.00 | 0-3 |
| 003 Reforma - Insurgentes | 0 / 26 | 0.97 | 0.00 | 0-4 |
| 116 Londres-Roma | 1 / 23 | 0.95 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 1 / 25 | 0.93 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 1 / 23 | 0.90 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 1 / 17 | 0.87 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 2 / 14 | 0.85 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 2 / 19 | 0.82 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 2 / 17 | 0.71 | 0.03 | 0-11 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 555 (33/35) a 010 (1/25)
2. Llevar **14 bicis** de 259 (22/27) a 116 (1/23)
3. Llevar **10 bicis** de 107-108 (28/57) a 020 (2/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2872 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
