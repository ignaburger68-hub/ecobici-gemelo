# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 09:48 (hora de Ciudad de México).

## Último pronóstico: 27/12 09:48 a 10:48

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.4 °C** · sin lluvia · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.94** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 17 | 0.99 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-2 |
| 029 Reforma - Bucareli | 0 / 33 | 0.99 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 2 / 27 | 0.96 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 11 / 11 | 0.01 | 0.95 | 5-11 |
| 010 Reforma - Ramírez | 2 / 26 | 0.84 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 1 / 31 | 0.76 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 4 / 21 | 0.71 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 6 / 19 | 0.69 | 0.00 | 0-5 |
| 116 Londres-Roma | 5 / 23 | 0.62 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 555 (30/35) a 041 (2/27)
2. Llevar **16 bicis** de 107-108 (25/58) a 029 (0/33)
3. Llevar **6 bicis** de 048 (11/11) a 008 (0/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2867 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
