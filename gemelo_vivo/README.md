# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 18:24 (hora de Ciudad de México).

## Último pronóstico: 27/12 18:24 a 19:24

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.0 °C** · sin lluvia · viento 11 km/h · día fin de semana

El clima multiplica los **retiros por 1.00** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | 10-15 km/h | 1.000 | 1.000 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 32 / 33 | 0.00 | 0.91 | 27-33 |
| 085 Rosas Moreno - Sullivan | 1 / 11 | 0.77 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 9 / 10 | 0.01 | 0.76 | 4-10 |
| 031 Hamburgo - Insurgentes | 5 / 34 | 0.46 | 0.00 | 1-10 |
| 026 Reforma - Versalles | 12 / 14 | 0.00 | 0.45 | 7-14 |
| 113 General Prim-Versalles | 13 / 15 | 0.00 | 0.38 | 9-15 |
| 041 Reforma - Av. de la Repúblic | 17 / 22 | 0.00 | 0.32 | 11-22 |
| 008 Reforma - General Prim | 3 / 16 | 0.32 | 0.00 | 0-8 |
| 260 Av. Juárez-Balderas | 16 / 21 | 0.00 | 0.18 | 11-20 |
| 116 Londres-Roma | 19 / 23 | 0.00 | 0.18 | 12-22 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 029 (32/33) a 031 (5/34)
2. Llevar **5 bicis** de 048 (9/10) a 085 (1/11)
3. Llevar **5 bicis** de 041 (17/22) a 008 (3/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2903 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
