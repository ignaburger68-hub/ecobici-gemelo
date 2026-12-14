# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 20:39 (hora de Ciudad de México).

## Último pronóstico: 13/12 20:39 a 21:39

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.1 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.99 | 12-15 |
| 012 Río Lerma - Villalongín | 13 / 13 | 0.00 | 0.99 | 10-13 |
| 270 De la República-Ponciano Arr | 31 / 31 | 0.00 | 0.98 | 26-31 |
| 029 Reforma - Bucareli | 27 / 28 | 0.00 | 0.88 | 23-28 |
| 026 Reforma - Versalles | 10 / 11 | 0.00 | 0.87 | 6-11 |
| 048 Independencia - Azueta | 7 / 8 | 0.01 | 0.74 | 4-8 |
| 116 Londres-Roma | 16 / 20 | 0.00 | 0.34 | 15-20 |
| 115 Roma-Dinamarca | 20 / 25 | 0.00 | 0.29 | 16-25 |
| 085 Rosas Moreno - Sullivan | 10 / 14 | 0.00 | 0.23 | 8-14 |
| 086 Sullivan-Insurgentes | 3 / 14 | 0.22 | 0.01 | 1-9 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 029 (27/28) a 107-108 (18/53)
2. Llevar **10 bicis** de 270 (31/31) a 263 (13/27)
3. Llevar **6 bicis** de 026 (10/11) a 255 (16/33)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1917 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
