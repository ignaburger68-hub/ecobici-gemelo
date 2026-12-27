# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 12:13 (hora de Ciudad de México).

## Último pronóstico: 27/12 12:12 a 13:12

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.1 °C** · sin lluvia · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 16 | 0.99 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 0 / 13 | 0.99 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 0 / 18 | 0.99 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 0 / 24 | 0.98 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.98 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 0 / 13 | 0.97 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.95 | 10-20 |
| 112 Av. Morelos-Abraham González | 0 / 23 | 0.94 | 0.00 | 1-7 |
| 116 Londres-Roma | 1 / 23 | 0.91 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 260 (21/21) a 020 (0/18)
2. Llevar **9 bicis** de 107-108 (26/56) a 026 (0/13)
3. Llevar **10 bicis** de 555 (24/35) a 008 (0/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2877 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
