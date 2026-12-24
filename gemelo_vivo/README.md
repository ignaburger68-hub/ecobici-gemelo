# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 06:21 (hora de Ciudad de México).

## Último pronóstico: 24/12 06:21 a 07:21

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.2 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más cálido (> 3 °C) | 0.925 | 0.927 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 112 Av. Morelos-Abraham González | 0 / 22 | 0.99 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 0 / 12 | 0.99 | 0.00 | 0-4 |
| 450 Ramos Arizpe- Av México Teno | 29 / 29 | 0.00 | 0.98 | 24-29 |
| 116 Londres-Roma | 1 / 23 | 0.50 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 1 / 15 | 0.47 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 15 / 16 | 0.00 | 0.47 | 13-16 |
| 270 De la República-Ponciano Arr | 28 / 30 | 0.00 | 0.40 | 26-30 |
| 118 Liverpool-Dinamarca | 1 / 18 | 0.38 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 7 / 9 | 0.00 | 0.14 | 4-8 |
| 041 Reforma - Av. de la Repúblic | 5 / 27 | 0.05 | 0.00 | 2-7 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 450 (29/29) a 112 (0/22)
2. Llevar **8 bicis** de 270 (28/30) a 116 (1/23)
3. Llevar **5 bicis** de 008 (15/16) a 113 (1/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2642 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.090 | 0.049 |
| Sin resincronizar | 0.184 | 0.108 |
| Persistencia | 0.179 | 0.095 |
| Persistencia 0/1 | 0.179 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
