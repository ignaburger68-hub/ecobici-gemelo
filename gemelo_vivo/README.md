# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 18:25 (hora de Ciudad de México).

## Último pronóstico: 22/12 18:25 a 19:25

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.7 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.90** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 9 / 9 | 0.00 | 1.00 | 7-9 |
| 555 Ribera de San Cosme - Insurg | 31 / 32 | 0.00 | 1.00 | 29-32 |
| 260 Av. Juárez-Balderas | 17 / 17 | 0.00 | 1.00 | 15-17 |
| 029 Reforma - Bucareli | 29 / 31 | 0.00 | 0.99 | 29-31 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 26 | 0.00 | 0.99 | 23-26 |
| 086 Sullivan-Insurgentes | 14 / 15 | 0.00 | 0.98 | 13-15 |
| 270 De la República-Ponciano Arr | 24 / 28 | 0.00 | 0.98 | 26-28 |
| 031 Hamburgo - Insurgentes | 35 / 35 | 0.00 | 0.96 | 28-35 |
| 450 Ramos Arizpe- Av México Teno | 23 / 31 | 0.00 | 0.90 | 28-31 |
| 113 General Prim-Versalles | 2 / 12 | 0.86 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (31/32) a 255 (2/33)
2. Llevar **20 bicis** de 029 (29/31) a 107-108 (15/53)
3. Llevar **18 bicis** de 270 (24/28) a 098 (5/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2548 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.050 |
| Sin resincronizar | 0.188 | 0.107 |
| Persistencia | 0.184 | 0.095 |
| Persistencia 0/1 | 0.184 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
