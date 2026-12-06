# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 06/12/2026 09:07 (hora de Ciudad de México).

## Último pronóstico: 06/12 09:07 a 10:07

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.0 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 020 Reforma- Río Támesis | 0 / 22 | 0.99 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 0 / 15 | 0.99 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 0 / 25 | 0.97 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.81 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 20 / 21 | 0.00 | 0.73 | 15-21 |
| 041 Reforma - Av. de la Repúblic | 3 / 29 | 0.71 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 1 / 18 | 0.64 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 3 / 15 | 0.63 | 0.00 | 0-3 |
| 003 Reforma - Insurgentes | 2 / 28 | 0.51 | 0.00 | 0-4 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.46 | 26-30 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 260 (20/21) a 020 (0/22)
2. Llevar **16 bicis** de 098 (29/30) a 041 (3/29)
3. Llevar **11 bicis** de 259 (19/27) a 010 (0/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1379 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.218 | 0.096 |
| Persistencia | 0.219 | 0.080 |
| Persistencia 0/1 | 0.219 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
