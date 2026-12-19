# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 10:52 (hora de Ciudad de México).

## Último pronóstico: 19/12 10:52 a 11:52

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.6 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 112 Av. Morelos-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 12 / 12 | 0.00 | 0.98 | 7-12 |
| 026 Reforma - Versalles | 14 / 14 | 0.00 | 0.98 | 8-14 |
| 270 De la República-Ponciano Arr | 32 / 33 | 0.00 | 0.90 | 29-33 |
| 041 Reforma - Av. de la Repúblic | 26 / 30 | 0.00 | 0.74 | 21-30 |
| 012 Río Lerma - Villalongín | 13 / 15 | 0.00 | 0.48 | 9-15 |
| 031 Hamburgo - Insurgentes | 30 / 33 | 0.00 | 0.48 | 25-33 |
| 450 Ramos Arizpe- Av México Teno | 28 / 30 | 0.00 | 0.47 | 25-30 |
| 010 Reforma - Ramírez | 3 / 25 | 0.47 | 0.00 | 0-9 |
| 116 Londres-Roma | 5 / 21 | 0.26 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 270 (32/33) a 112 (0/23)
2. Llevar **12 bicis** de 041 (26/30) a 010 (3/25)
3. Llevar **7 bicis** de 026 (14/14) a 116 (5/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2304 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
