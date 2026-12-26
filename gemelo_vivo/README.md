# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 08:16 (hora de Ciudad de México).

## Último pronóstico: 26/12 08:16 a 09:16

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.9 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 23 | 1.00 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 1.00 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 0 / 23 | 1.00 | 0.00 | 0-2 |
| 555 Ribera de San Cosme - Insurg | 2 / 32 | 0.92 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 2 / 22 | 0.88 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 2 / 18 | 0.80 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 3 / 16 | 0.69 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 3 / 10 | 0.59 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 3 / 14 | 0.56 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 5 / 23 | 0.45 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 255 (22/34) a 041 (0/30)
2. Llevar **11 bicis** de 116 (20/22) a 555 (2/32)
3. Llevar **10 bicis** de 098 (16/29) a 256 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2790 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
