# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 11:04 (hora de Ciudad de México).

## Último pronóstico: 18/12 11:04 a 12:04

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
| 086 Sullivan-Insurgentes | 0 / 16 | 0.99 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 0.98 | 8-13 |
| 020 Reforma- Río Támesis | 0 / 18 | 0.97 | 0.00 | 0-5 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.80 | 27-30 |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.77 | 0.00 | 0-6 |
| 450 Ramos Arizpe- Av México Teno | 2 / 30 | 0.62 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 18 / 21 | 0.00 | 0.48 | 15-21 |
| 026 Reforma - Versalles | 11 / 13 | 0.00 | 0.46 | 6-13 |
| 116 Londres-Roma | 18 / 23 | 0.00 | 0.45 | 16-23 |
| 048 Independencia - Azueta | 8 / 10 | 0.03 | 0.43 | 3-10 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 113 (13/13) a 086 (0/16)
2. Llevar **11 bicis** de 098 (29/30) a 041 (1/30)
3. Llevar **9 bicis** de 116 (18/23) a 020 (0/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2233 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
