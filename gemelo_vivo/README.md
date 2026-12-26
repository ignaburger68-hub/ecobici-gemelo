# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 25/12/2026 20:24 (hora de Ciudad de México).

## Último pronóstico: 25/12 20:24 a 21:24

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.1 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 107-108 Tolsa-Balderas | 0 / 53 | 0.99 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 0.97 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 1 / 14 | 0.66 | 0.00 | 0-2 |
| 085 Rosas Moreno - Sullivan | 11 / 12 | 0.00 | 0.47 | 8-12 |
| 260 Av. Juárez-Balderas | 16 / 20 | 0.00 | 0.30 | 15-20 |
| 020 Reforma- Río Támesis | 2 / 21 | 0.26 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 2 / 15 | 0.26 | 0.00 | 1-7 |
| 048 Independencia - Azueta | 2 / 9 | 0.18 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 3 / 16 | 0.15 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 260 (16/20) a 107-108 (0/53)
2. Llevar **5 bicis** de 085 (11/12) a 041 (0/30)
3. Llevar **6 bicis** de 116 (15/22) a 114 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2770 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.088 | 0.048 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.171 | 0.092 |
| Persistencia 0/1 | 0.171 | 0.092 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
