# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 22:35 (hora de Ciudad de México).

## Último pronóstico: 30/11 22:35 a 23:35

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
| 026 Reforma - Versalles | 0 / 13 | 1.00 | 0.00 | 0-1 |
| 116 Londres-Roma | 0 / 20 | 1.00 | 0.00 | 0-2 |
| 117 Londres-Nápoles | 0 / 29 | 1.00 | 0.00 | 0-1 |
| 113 General Prim-Versalles | 0 / 15 | 1.00 | 0.00 | 0-1 |
| 115 Roma-Dinamarca | 0 / 25 | 0.99 | 0.00 | 0-2 |
| 114 Lucerna-Abraham González | 0 / 22 | 0.99 | 0.00 | 0-2 |
| 118 Liverpool-Dinamarca | 0 / 18 | 0.99 | 0.00 | 0-2 |
| 107-108 Tolsa-Balderas | 57 / 57 | 0.00 | 0.99 | 52-57 |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.98 | 0.00 | 0-4 |
| 450 Ramos Arizpe- Av México Teno | 29 / 30 | 0.00 | 0.75 | 28-30 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 107-108 (57/57) a 026 (0/13)
2. Llevar **13 bicis** de 450 (29/30) a 116 (0/20)
3. Llevar **13 bicis** de 259 (25/27) a 117 (0/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1007 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.036 |
| Sin resincronizar | 0.236 | 0.083 |
| Persistencia | 0.239 | 0.059 |
| Persistencia 0/1 | 0.239 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
