# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 22:12 (hora de Ciudad de México).

## Último pronóstico: 27/12 22:12 a 23:12

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.9 °C** · sin lluvia · viento 3 km/h · día fin de semana

El clima multiplica los **retiros por 0.94** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 115 Roma-Dinamarca | 0 / 24 | 0.99 | 0.00 | 0-2 |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.99 | 0.00 | 0-2 |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 8-10 |
| 008 Reforma - General Prim | 1 / 16 | 0.65 | 0.00 | 0-3 |
| 029 Reforma - Bucareli | 31 / 32 | 0.00 | 0.60 | 29-32 |
| 031 Hamburgo - Insurgentes | 3 / 32 | 0.23 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 17 / 20 | 0.00 | 0.14 | 13-19 |
| 098 Emilio Dondé-Av. Balderas | 26 / 31 | 0.00 | 0.08 | 25-30 |
| 260 Av. Juárez-Balderas | 18 / 21 | 0.00 | 0.08 | 16-20 |
| 085 Rosas Moreno - Sullivan | 2 / 11 | 0.07 | 0.00 | 1-4 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 048 (10/10) a 115 (0/24)
2. Llevar **8 bicis** de 029 (31/32) a 118 (0/19)
3. Llevar **6 bicis** de 041 (17/20) a 008 (1/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2919 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
