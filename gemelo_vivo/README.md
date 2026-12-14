# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 20:25 (hora de Ciudad de México).

## Último pronóstico: 13/12 20:25 a 21:25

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
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.98 | 12-15 |
| 029 Reforma - Bucareli | 28 / 28 | 0.00 | 0.97 | 22-28 |
| 270 De la República-Ponciano Arr | 30 / 31 | 0.00 | 0.75 | 24-31 |
| 012 Río Lerma - Villalongín | 12 / 13 | 0.00 | 0.74 | 9-13 |
| 026 Reforma - Versalles | 9 / 11 | 0.01 | 0.73 | 5-11 |
| 555 Ribera de San Cosme - Insurg | 28 / 30 | 0.00 | 0.58 | 24-30 |
| 048 Independencia - Azueta | 6 / 8 | 0.02 | 0.49 | 3-8 |
| 116 Londres-Roma | 17 / 20 | 0.00 | 0.45 | 15-20 |
| 115 Roma-Dinamarca | 20 / 25 | 0.00 | 0.32 | 16-25 |
| 260 Av. Juárez-Balderas | 3 / 18 | 0.32 | 0.01 | 1-11 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 029 (28/28) a 107-108 (20/53)
2. Llevar **6 bicis** de 270 (30/31) a 260 (3/18)
3. Llevar **4 bicis** de 026 (9/11) a 086 (3/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1916 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
