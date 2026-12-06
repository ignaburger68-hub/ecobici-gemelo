# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 06/12/2026 10:04 (hora de Ciudad de México).

## Último pronóstico: 06/12 10:04 a 11:04

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.0 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.98 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 0 / 25 | 0.96 | 0.00 | 0-7 |
| 260 Av. Juárez-Balderas | 20 / 21 | 0.00 | 0.81 | 14-21 |
| 020 Reforma- Río Támesis | 1 / 22 | 0.81 | 0.00 | 0-7 |
| 026 Reforma - Versalles | 1 / 15 | 0.77 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 2 / 29 | 0.71 | 0.00 | 0-10 |
| 003 Reforma - Insurgentes | 1 / 28 | 0.65 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 1 / 18 | 0.64 | 0.00 | 0-4 |
| 098 Emilio Dondé-Av. Balderas | 28 / 30 | 0.00 | 0.60 | 26-30 |
| 008 Reforma - General Prim | 2 / 15 | 0.48 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 260 (20/21) a 041 (2/29)
2. Llevar **12 bicis** de 098 (28/30) a 010 (0/25)
3. Llevar **9 bicis** de 259 (20/27) a 020 (1/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1383 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
