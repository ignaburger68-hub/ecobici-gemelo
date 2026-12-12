# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 06:46 (hora de Ciudad de México).

## Último pronóstico: 12/12 06:46 a 07:46

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.3 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 15 / 15 | 0.00 | 1.00 | 14-15 |
| 086 Sullivan-Insurgentes | 1 / 14 | 0.71 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 9 / 10 | 0.00 | 0.57 | 7-10 |
| 107-108 Tolsa-Balderas | 57 / 58 | 0.00 | 0.54 | 53-58 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.29 | 27-30 |
| 085 Rosas Moreno - Sullivan | 12 / 14 | 0.00 | 0.28 | 10-14 |
| 026 Reforma - Versalles | 1 / 13 | 0.26 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 2 / 23 | 0.10 | 0.00 | 1-5 |
| 119 Turín-Abraham González | 25 / 27 | 0.00 | 0.10 | 22-26 |
| 031 Hamburgo - Insurgentes | 4 / 36 | 0.04 | 0.00 | 2-6 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 107-108 (57/58) a 086 (1/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1788 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
