# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 13:41 (hora de Ciudad de México).

## Último pronóstico: 18/12 13:41 a 14:41

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.6 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 0.99 | 8-13 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.99 | 23-30 |
| 041 Reforma - Av. de la Repúblic | 2 / 30 | 0.85 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 4 / 15 | 0.57 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 3 / 13 | 0.54 | 0.00 | 0-7 |
| 118 Liverpool-Dinamarca | 15 / 18 | 0.00 | 0.49 | 11-18 |
| 112 Av. Morelos-Abraham González | 2 / 23 | 0.46 | 0.00 | 1-9 |
| 020 Reforma- Río Támesis | 4 / 18 | 0.38 | 0.00 | 0-7 |
| 116 Londres-Roma | 17 / 23 | 0.00 | 0.37 | 14-23 |
| 086 Sullivan-Insurgentes | 4 / 16 | 0.36 | 0.01 | 1-10 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 113 (13/13) a 041 (2/30)
2. Llevar **7 bicis** de 098 (30/30) a 012 (4/15)
3. Llevar **5 bicis** de 118 (15/18) a 085 (3/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2244 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.193 | 0.106 |
| Persistencia | 0.190 | 0.096 |
| Persistencia 0/1 | 0.190 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
