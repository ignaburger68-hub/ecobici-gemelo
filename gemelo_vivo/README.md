# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 22:10 (hora de Ciudad de México).

## Último pronóstico: 26/12 22:10 a 23:10

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.1 °C** · sin lluvia · viento 8 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 33 / 34 | 0.00 | 0.73 | 31-34 |
| 098 Emilio Dondé-Av. Balderas | 28 / 31 | 0.00 | 0.48 | 28-31 |
| 116 Londres-Roma | 21 / 23 | 0.00 | 0.21 | 17-22 |
| 048 Independencia - Azueta | 8 / 11 | 0.00 | 0.18 | 7-11 |
| 008 Reforma - General Prim | 4 / 17 | 0.09 | 0.00 | 1-6 |
| 113 General Prim-Versalles | 11 / 15 | 0.00 | 0.07 | 10-14 |
| 555 Ribera de San Cosme - Insurg | 5 / 35 | 0.06 | 0.00 | 2-9 |
| 086 Sullivan-Insurgentes | 10 / 16 | 0.00 | 0.04 | 8-14 |
| 118 Liverpool-Dinamarca | 4 / 19 | 0.04 | 0.00 | 2-6 |
| 003 Reforma - Insurgentes | 5 / 28 | 0.04 | 0.00 | 2-8 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 029 (33/34) a 008 (4/17)
2. Llevar **9 bicis** de 098 (28/31) a 555 (5/35)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2848 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
