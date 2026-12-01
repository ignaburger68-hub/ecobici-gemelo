# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 20:41 (hora de Ciudad de México).

## Último pronóstico: 30/11 20:41 a 21:41

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.3 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.77** y las **devoluciones por 0.81** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 30 / 30 | 0.00 | 0.99 | 27-30 |
| 118 Liverpool-Dinamarca | 0 / 18 | 0.98 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 34 / 34 | 0.00 | 0.94 | 23-34 |
| 115 Roma-Dinamarca | 1 / 22 | 0.87 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 1 / 31 | 0.80 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.75 | 0.00 | 0-4 |
| 107-108 Tolsa-Balderas | 53 / 54 | 0.00 | 0.73 | 48-54 |
| 048 Independencia - Azueta | 8 / 10 | 0.00 | 0.70 | 6-10 |
| 114 Lucerna-Abraham González | 1 / 21 | 0.66 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 3 / 29 | 0.66 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 450 (30/30) a 115 (1/22)
2. Llevar **14 bicis** de 555 (34/34) a 041 (1/31)
3. Llevar **10 bicis** de 260 (17/20) a 117 (3/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

999 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.111 | 0.036 |
| Sin resincronizar | 0.237 | 0.082 |
| Persistencia | 0.240 | 0.059 |
| Persistencia 0/1 | 0.240 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
