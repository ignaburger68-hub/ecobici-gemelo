# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 03:04 (hora de Ciudad de México).

## Último pronóstico: 30/11 22:49 a 23:49

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 12 | 1.00 | 0.00 | 0-1 |
| 118 Liverpool-Dinamarca | 0 / 18 | 1.00 | 0.00 | 0-2 |
| 117 Londres-Nápoles | 0 / 29 | 1.00 | 0.00 | 0-2 |
| 113 General Prim-Versalles | 0 / 15 | 0.99 | 0.00 | 0-2 |
| 450 Ramos Arizpe- Av México Teno | 30 / 30 | 0.00 | 0.99 | 28-30 |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.98 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.98 | 14-20 |
| 115 Roma-Dinamarca | 1 / 25 | 0.80 | 0.00 | 0-2 |
| 020 Reforma- Río Támesis | 5 / 15 | 0.74 | 0.00 | 0-3 |
| 116 Londres-Roma | 2 / 20 | 0.71 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 450 (30/30) a 026 (0/12)
2. Llevar **9 bicis** de 260 (20/20) a 020 (5/15)
3. Llevar **13 bicis** de 259 (25/27) a 117 (0/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1012 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.036 |
| Sin resincronizar | 0.236 | 0.083 |
| Persistencia | 0.238 | 0.059 |
| Persistencia 0/1 | 0.238 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
