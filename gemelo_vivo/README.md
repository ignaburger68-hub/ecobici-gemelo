# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 19:30 (hora de Ciudad de México).

## Último pronóstico: 21/12 19:30 a 20:30

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.2 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.95** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 29 / 29 | 0.00 | 1.00 | 26-29 |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 1.00 | 8-10 |
| 260 Av. Juárez-Balderas | 18 / 18 | 0.00 | 1.00 | 16-18 |
| 270 De la República-Ponciano Arr | 25 / 26 | 0.00 | 1.00 | 23-26 |
| 450 Ramos Arizpe- Av México Teno | 28 / 28 | 0.00 | 0.99 | 23-28 |
| 041 Reforma - Av. de la Repúblic | 28 / 30 | 0.00 | 0.99 | 28-30 |
| 086 Sullivan-Insurgentes | 14 / 15 | 0.00 | 0.96 | 13-15 |
| 555 Ribera de San Cosme - Insurg | 24 / 28 | 0.00 | 0.95 | 22-28 |
| 113 General Prim-Versalles | 0 / 12 | 0.90 | 0.07 | 1-10 |
| 259 Tómas Alva Edison-Ponciano A | 23 / 24 | 0.00 | 0.84 | 21-24 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 270 (25/26) a 118 (1/18)
2. Llevar **18 bicis** de 029 (29/29) a 117 (3/30)
3. Llevar **14 bicis** de 041 (28/30) a 114 (1/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2482 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.190 | 0.107 |
| Persistencia | 0.187 | 0.096 |
| Persistencia 0/1 | 0.187 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
