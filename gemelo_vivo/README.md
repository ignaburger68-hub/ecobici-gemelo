# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 19:32 (hora de Ciudad de México).

## Último pronóstico: 26/12 19:32 a 20:32

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.3 °C** · sin lluvia · viento 11 km/h · día fin de semana

El clima multiplica los **retiros por 0.97** y las **devoluciones por 0.99** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 10-15 km/h | 1.000 | 1.000 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 25 | 0.99 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.98 | 15-21 |
| 555 Ribera de San Cosme - Insurg | 0 / 34 | 0.97 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 0 / 16 | 0.96 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 0 / 24 | 0.96 | 0.00 | 0-8 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.79 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 3 / 15 | 0.49 | 0.00 | 0-7 |
| 098 Emilio Dondé-Av. Balderas | 29 / 31 | 0.00 | 0.47 | 27-31 |
| 026 Reforma - Versalles | 11 / 14 | 0.01 | 0.47 | 7-14 |
| 041 Reforma - Av. de la Repúblic | 4 / 29 | 0.44 | 0.00 | 1-13 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 260 (21/21) a 010 (0/25)
2. Llevar **6 bicis** de 026 (11/14) a 008 (0/16)
3. Llevar **11 bicis** de 098 (29/31) a 115 (0/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2837 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
