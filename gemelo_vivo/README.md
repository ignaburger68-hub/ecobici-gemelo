# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 19:36 (hora de Ciudad de México).

## Último pronóstico: 27/12 19:35 a 20:35

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.7 °C** · sin lluvia · viento 9 km/h · día fin de semana

El clima multiplica los **retiros por 0.96** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.97 | 27-33 |
| 270 De la República-Ponciano Arr | 28 / 29 | 0.00 | 0.82 | 23-29 |
| 048 Independencia - Azueta | 9 / 10 | 0.01 | 0.72 | 5-10 |
| 086 Sullivan-Insurgentes | 13 / 15 | 0.00 | 0.59 | 10-15 |
| 008 Reforma - General Prim | 2 / 15 | 0.46 | 0.02 | 1-9 |
| 116 Londres-Roma | 20 / 23 | 0.00 | 0.44 | 17-23 |
| 041 Reforma - Av. de la Repúblic | 13 / 21 | 0.01 | 0.42 | 10-21 |
| 260 Av. Juárez-Balderas | 15 / 21 | 0.00 | 0.35 | 13-21 |
| 026 Reforma - Versalles | 8 / 13 | 0.01 | 0.34 | 5-13 |
| 031 Hamburgo - Insurgentes | 2 / 32 | 0.21 | 0.00 | 2-12 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 029 (33/33) a 031 (2/32)
2. Llevar **6 bicis** de 270 (28/29) a 008 (2/15)
3. Llevar **7 bicis** de 041 (13/21) a 118 (4/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2908 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
