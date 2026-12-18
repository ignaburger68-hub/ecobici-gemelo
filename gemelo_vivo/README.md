# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 11:18 (hora de Ciudad de México).

## Último pronóstico: 18/12 11:18 a 12:18

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.2 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.99 | 27-30 |
| 020 Reforma- Río Támesis | 0 / 18 | 0.98 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 1 / 31 | 0.86 | 0.00 | 0-7 |
| 450 Ramos Arizpe- Av México Teno | 1 / 30 | 0.77 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 11 / 12 | 0.00 | 0.76 | 6-12 |
| 012 Río Lerma - Villalongín | 1 / 14 | 0.76 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 19 / 21 | 0.00 | 0.71 | 16-21 |
| 041 Reforma - Av. de la Repúblic | 2 / 30 | 0.50 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 8 / 10 | 0.03 | 0.47 | 3-9 |
| 117 Londres-Nápoles | 25 / 30 | 0.00 | 0.45 | 24-30 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 098 (30/30) a 029 (1/31)
2. Llevar **9 bicis** de 114 (19/21) a 020 (0/18)
3. Llevar **5 bicis** de 113 (11/12) a 012 (1/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2234 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.193 | 0.106 |
| Persistencia | 0.191 | 0.096 |
| Persistencia 0/1 | 0.191 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
