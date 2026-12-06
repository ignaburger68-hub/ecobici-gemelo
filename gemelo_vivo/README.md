# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 06/12/2026 10:48 (hora de Ciudad de México).

## Último pronóstico: 06/12 10:48 a 11:48

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.8 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 16 | 0.99 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 0 / 24 | 0.99 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 0 / 18 | 0.99 | 0.00 | 0-3 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.99 | 26-30 |
| 010 Reforma - Ramírez | 0 / 25 | 0.99 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 0 / 36 | 0.98 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 0 / 29 | 0.98 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 1 / 29 | 0.92 | 0.00 | 0-9 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.83 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 2 / 22 | 0.81 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 098 (30/30) a 041 (1/29)
2. Llevar **11 bicis** de 260 (19/21) a 010 (0/25)
3. Llevar **13 bicis** de 259 (21/26) a 031 (0/36)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1386 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
