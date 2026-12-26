# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 25/12/2026 21:07 (hora de Ciudad de México).

## Último pronóstico: 25/12 21:07 a 22:07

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
| 114 Lucerna-Abraham González | 0 / 23 | 0.97 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 16 / 20 | 0.00 | 0.52 | 16-20 |
| 048 Independencia - Azueta | 1 / 9 | 0.42 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 2 / 14 | 0.35 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 10 / 12 | 0.00 | 0.34 | 8-12 |
| 041 Reforma - Av. de la Repúblic | 2 / 30 | 0.32 | 0.00 | 1-7 |
| 113 General Prim-Versalles | 2 / 14 | 0.31 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 4 / 25 | 0.20 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 3 / 21 | 0.18 | 0.00 | 1-5 |
| 008 Reforma - General Prim | 3 / 16 | 0.09 | 0.00 | 1-5 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 260 (16/20) a 114 (0/23)
2. Llevar **4 bicis** de 085 (10/12) a 041 (2/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2773 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
