# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 06/12/2026 06:02 (hora de Ciudad de México).

## Último pronóstico: 06/12 06:02 a 07:02

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**6.8 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 1.00 | 19-21 |
| 086 Sullivan-Insurgentes | 2 / 16 | 0.51 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 1 / 26 | 0.13 | 0.00 | 2-7 |
| 098 Emilio Dondé-Av. Balderas | 28 / 30 | 0.00 | 0.08 | 26-29 |
| 020 Reforma- Río Támesis | 3 / 22 | 0.07 | 0.00 | 1-5 |
| 116 Londres-Roma | 3 / 23 | 0.04 | 0.00 | 2-6 |
| 270 De la República-Ponciano Arr | 20 / 32 | 0.00 | 0.02 | 21-29 |
| 115 Roma-Dinamarca | 2 / 26 | 0.02 | 0.00 | 2-6 |
| 026 Reforma - Versalles | 2 / 15 | 0.01 | 0.00 | 2-5 |
| 008 Reforma - General Prim | 2 / 17 | 0.01 | 0.00 | 2-3 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 260 (21/21) a 086 (2/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1369 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.218 | 0.096 |
| Persistencia | 0.219 | 0.080 |
| Persistencia 0/1 | 0.219 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
