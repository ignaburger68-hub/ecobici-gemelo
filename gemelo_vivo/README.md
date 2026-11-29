# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 11:43 (hora de Ciudad de México).

## Último pronóstico: 29/11 11:42 a 12:42

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.6 °C** · sin lluvia · viento 4 km/h · día fin de semana

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 255 José Rosas Moreno-Guillermo  | 0 / 34 | 1.00 | 0.00 | 0-2 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-2 |
| 012 Río Lerma - Villalongín | 0 / 12 | 0.99 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.99 | 0.00 | 0-3 |
| 003 Reforma - Insurgentes | 0 / 30 | 0.99 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 33 / 33 | 0.00 | 0.97 | 26-33 |
| 260 Av. Juárez-Balderas | 17 / 18 | 0.00 | 0.89 | 10-18 |
| 026 Reforma - Versalles | 1 / 13 | 0.88 | 0.01 | 0-6 |
| 270 De la República-Ponciano Arr | 31 / 32 | 0.00 | 0.86 | 23-32 |
| 086 Sullivan-Insurgentes | 1 / 13 | 0.81 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 260 (17/18) a 003 (0/30)
2. Llevar **14 bicis** de 270 (31/32) a 010 (3/26)
3. Llevar **14 bicis** de 555 (33/33) a 255 (0/34)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

890 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.236 | 0.082 |
| Persistencia | 0.238 | 0.059 |
| Persistencia 0/1 | 0.238 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
