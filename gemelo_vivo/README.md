# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 10:59 (hora de Ciudad de México).

## Último pronóstico: 22/12 10:59 a 11:59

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
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 0.98 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 0 / 20 | 0.98 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.72 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 1 / 31 | 0.69 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 1 / 14 | 0.62 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 12 / 14 | 0.00 | 0.47 | 8-14 |
| 115 Roma-Dinamarca | 22 / 24 | 0.00 | 0.43 | 18-23 |
| 118 Liverpool-Dinamarca | 15 / 19 | 0.00 | 0.35 | 13-19 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 117 (30/30) a 041 (0/32)
2. Llevar **9 bicis** de 115 (22/24) a 260 (0/20)
3. Llevar **6 bicis** de 113 (12/14) a 256 (0/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2517 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.188 | 0.107 |
| Persistencia | 0.185 | 0.095 |
| Persistencia 0/1 | 0.185 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
