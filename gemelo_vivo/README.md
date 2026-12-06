# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 06/12/2026 07:13 (hora de Ciudad de México).

## Último pronóstico: 06/12 07:13 a 08:13

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**7.8 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 003 Reforma - Insurgentes | 0 / 29 | 1.00 | 0.00 | 0-1 |
| 010 Reforma - Ramírez | 0 / 25 | 0.99 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.99 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 1 / 17 | 0.52 | 0.00 | 0-2 |
| 026 Reforma - Versalles | 1 / 15 | 0.42 | 0.00 | 0-4 |
| 116 Londres-Roma | 3 / 23 | 0.41 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 2 / 22 | 0.34 | 0.00 | 0-3 |
| 031 Hamburgo - Insurgentes | 2 / 36 | 0.34 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 2 / 26 | 0.27 | 0.00 | 0-4 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.26 | 26-30 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 098 (29/30) a 086 (0/16)
2. Llevar **8 bicis** de 260 (19/21) a 010 (0/25)
3. Llevar **6 bicis** de 012 (11/15) a 003 (0/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1371 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
