# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 25/12/2026 20:53 (hora de Ciudad de México).

## Último pronóstico: 25/12 20:53 a 21:53

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.8 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 23 | 0.98 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.68 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 17 / 20 | 0.00 | 0.62 | 17-20 |
| 026 Reforma - Versalles | 1 / 14 | 0.59 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 1 / 9 | 0.49 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 2 / 21 | 0.36 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 10 / 12 | 0.00 | 0.34 | 8-12 |
| 113 General Prim-Versalles | 2 / 14 | 0.26 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 3 / 16 | 0.08 | 0.00 | 1-5 |
| 010 Reforma - Ramírez | 5 / 25 | 0.06 | 0.00 | 2-7 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 260 (17/20) a 041 (1/30)
2. Llevar **5 bicis** de 085 (10/12) a 114 (0/23)
3. Llevar **6 bicis** de 116 (14/22) a 026 (1/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2772 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
