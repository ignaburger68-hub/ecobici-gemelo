# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 11:57 (hora de Ciudad de México).

## Último pronóstico: 29/11 11:57 a 12:57

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.6 °C** · sin lluvia · viento 4 km/h · día fin de semana

El clima multiplica los **retiros por 0.90** y las **devoluciones por 0.93** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-2 |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.99 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 0 / 15 | 0.98 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 0 / 12 | 0.98 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.87 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 16 / 17 | 0.00 | 0.85 | 9-17 |
| 255 José Rosas Moreno-Guillermo  | 1 / 34 | 0.83 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 1 / 17 | 0.80 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 1 / 14 | 0.77 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 2 / 30 | 0.67 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 260 (16/17) a 026 (0/15)
2. Llevar **13 bicis** de 270 (30/32) a 010 (4/26)
3. Llevar **10 bicis** de 555 (30/32) a 118 (0/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

891 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
