# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 10:45 (hora de Ciudad de México).

## Último pronóstico: 22/12 10:45 a 11:45

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.7 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.85** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más cálido (> 3 °C) | 0.925 | 0.927 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 117 Londres-Nápoles | 30 / 30 | 0.00 | 0.99 | 27-30 |
| 041 Reforma - Av. de la Repúblic | 0 / 32 | 0.99 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 13 / 13 | 0.00 | 0.98 | 9-13 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.98 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 13 / 14 | 0.00 | 0.72 | 9-14 |
| 450 Ramos Arizpe- Av México Teno | 1 / 31 | 0.68 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 1 / 14 | 0.62 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 8 / 9 | 0.02 | 0.62 | 3-9 |
| 555 Ribera de San Cosme - Insurg | 2 / 31 | 0.51 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 2 / 20 | 0.36 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 117 (30/30) a 041 (0/32)
2. Llevar **7 bicis** de 026 (13/13) a 086 (0/16)
3. Llevar **6 bicis** de 113 (13/14) a 450 (1/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2516 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.049 |
| Sin resincronizar | 0.188 | 0.107 |
| Persistencia | 0.185 | 0.095 |
| Persistencia 0/1 | 0.185 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
