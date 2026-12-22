# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 19:46 (hora de Ciudad de México).

## Último pronóstico: 21/12 19:46 a 20:46

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.2 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.97** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 29 / 29 | 0.00 | 1.00 | 25-29 |
| 041 Reforma - Av. de la Repúblic | 31 / 31 | 0.00 | 1.00 | 29-31 |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 8-10 |
| 450 Ramos Arizpe- Av México Teno | 28 / 28 | 0.00 | 0.99 | 23-28 |
| 114 Lucerna-Abraham González | 0 / 19 | 0.97 | 0.00 | 0-6 |
| 117 Londres-Nápoles | 0 / 29 | 0.97 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 0 / 12 | 0.96 | 0.01 | 0-7 |
| 260 Av. Juárez-Balderas | 17 / 18 | 0.00 | 0.96 | 16-18 |
| 086 Sullivan-Insurgentes | 14 / 15 | 0.00 | 0.92 | 11-15 |
| 259 Tómas Alva Edison-Ponciano A | 22 / 23 | 0.00 | 0.85 | 20-23 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 041 (31/31) a 117 (0/29)
2. Llevar **14 bicis** de 029 (29/29) a 118 (1/18)
3. Llevar **12 bicis** de 260 (17/18) a 114 (0/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2483 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
