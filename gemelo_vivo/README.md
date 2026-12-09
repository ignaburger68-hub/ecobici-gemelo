# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 18:11 (hora de Ciudad de México).

## Último pronóstico: 08/12 18:11 a 19:11

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.4 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 0 / 12 | 0.99 | 0.01 | 0-5 |
| 260 Av. Juárez-Balderas | 16 / 19 | 0.00 | 0.96 | 16-19 |
| 010 Reforma - Ramírez | 0 / 23 | 0.96 | 0.00 | 1-9 |
| 048 Independencia - Azueta | 0 / 9 | 0.92 | 0.27 | 1-9 |
| 029 Reforma - Bucareli | 29 / 33 | 0.00 | 0.81 | 30-33 |
| 116 Londres-Roma | 17 / 19 | 0.00 | 0.67 | 12-19 |
| 119 Turín-Abraham González | 20 / 22 | 0.00 | 0.59 | 14-22 |
| 117 Londres-Nápoles | 4 / 28 | 0.58 | 0.00 | 1-10 |
| 113 General Prim-Versalles | 12 / 13 | 0.04 | 0.57 | 4-13 |
| 118 Liverpool-Dinamarca | 4 / 16 | 0.50 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 260 (16/19) a 012 (0/12)
2. Llevar **14 bicis** de 029 (29/33) a 010 (0/23)
3. Llevar **9 bicis** de 116 (17/19) a 117 (4/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1561 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.045 |
| Sin resincronizar | 0.214 | 0.095 |
| Persistencia | 0.213 | 0.082 |
| Persistencia 0/1 | 0.213 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
