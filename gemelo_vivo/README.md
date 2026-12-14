# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 19:42 (hora de Ciudad de México).

## Último pronóstico: 13/12 19:42 a 20:42

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.2 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.99 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 31 / 31 | 0.00 | 0.98 | 24-31 |
| 026 Reforma - Versalles | 10 / 11 | 0.01 | 0.86 | 6-11 |
| 029 Reforma - Bucareli | 27 / 28 | 0.00 | 0.83 | 21-28 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.82 | 11-15 |
| 116 Londres-Roma | 19 / 20 | 0.00 | 0.81 | 15-20 |
| 555 Ribera de San Cosme - Insurg | 28 / 30 | 0.00 | 0.77 | 24-30 |
| 048 Independencia - Azueta | 7 / 8 | 0.02 | 0.73 | 3-8 |
| 020 Reforma- Río Támesis | 13 / 17 | 0.00 | 0.52 | 9-17 |
| 031 Hamburgo - Insurgentes | 24 / 33 | 0.00 | 0.29 | 23-33 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 270 (31/31) a 085 (0/14)
2. Llevar **13 bicis** de 029 (27/28) a 255 (5/32)
3. Llevar **6 bicis** de 026 (10/11) a 260 (3/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1913 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.201 | 0.097 |
| Persistencia | 0.200 | 0.088 |
| Persistencia 0/1 | 0.200 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
