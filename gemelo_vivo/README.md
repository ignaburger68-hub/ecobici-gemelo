# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 22:42 (hora de Ciudad de México).

## Último pronóstico: 27/12 22:42 a 23:42

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.3 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.94** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.99 | 0.00 | 0-2 |
| 085 Rosas Moreno - Sullivan | 0 / 11 | 0.99 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 8-10 |
| 029 Reforma - Bucareli | 32 / 32 | 0.00 | 0.99 | 30-32 |
| 008 Reforma - General Prim | 1 / 16 | 0.63 | 0.00 | 0-2 |
| 115 Roma-Dinamarca | 1 / 24 | 0.59 | 0.00 | 0-2 |
| 260 Av. Juárez-Balderas | 20 / 21 | 0.00 | 0.48 | 17-21 |
| 041 Reforma - Av. de la Repúblic | 19 / 20 | 0.00 | 0.47 | 15-20 |
| 010 Reforma - Ramírez | 3 / 24 | 0.12 | 0.00 | 1-5 |
| 031 Hamburgo - Insurgentes | 6 / 32 | 0.02 | 0.00 | 3-8 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 029 (32/32) a 118 (0/19)
2. Llevar **4 bicis** de 048 (10/10) a 085 (0/11)
3. Llevar **7 bicis** de 041 (19/20) a 008 (1/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2921 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
