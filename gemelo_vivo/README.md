# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 17:44 (hora de Ciudad de México).

## Último pronóstico: 18/12 17:44 a 18:44

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.6 °C** · sin lluvia · viento 10 km/h · día hábil

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 1.00 | 17-20 |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 7-10 |
| 450 Ramos Arizpe- Av México Teno | 27 / 28 | 0.00 | 0.98 | 26-28 |
| 086 Sullivan-Insurgentes | 13 / 16 | 0.00 | 0.92 | 11-16 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 27 | 0.00 | 0.89 | 24-27 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.89 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 11 / 12 | 0.01 | 0.81 | 5-12 |
| 113 General Prim-Versalles | 10 / 11 | 0.07 | 0.78 | 2-10 |
| 118 Liverpool-Dinamarca | 17 / 18 | 0.00 | 0.78 | 10-18 |
| 555 Ribera de San Cosme - Insurg | 20 / 31 | 0.00 | 0.75 | 26-31 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 260 (19/20) a 263 (1/29)
2. Llevar **10 bicis** de 450 (27/28) a 085 (1/13)
3. Llevar **10 bicis** de 086 (13/16) a 041 (3/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2261 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.192 | 0.107 |
| Persistencia | 0.189 | 0.096 |
| Persistencia 0/1 | 0.189 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
