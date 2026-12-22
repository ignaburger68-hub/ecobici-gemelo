# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 18:47 (hora de Ciudad de México).

## Último pronóstico: 21/12 18:47 a 19:47

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.4 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 28 / 28 | 0.00 | 1.00 | 25-28 |
| 086 Sullivan-Insurgentes | 15 / 15 | 0.00 | 1.00 | 9-15 |
| 270 De la República-Ponciano Arr | 25 / 26 | 0.00 | 0.99 | 25-26 |
| 259 Tómas Alva Edison-Ponciano A | 22 / 22 | 0.00 | 0.99 | 16-22 |
| 048 Independencia - Azueta | 9 / 10 | 0.00 | 0.99 | 8-10 |
| 029 Reforma - Bucareli | 27 / 28 | 0.00 | 0.99 | 25-28 |
| 555 Ribera de San Cosme - Insurg | 27 / 28 | 0.00 | 0.99 | 25-28 |
| 114 Lucerna-Abraham González | 0 / 19 | 0.99 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 17 / 18 | 0.00 | 0.98 | 15-18 |
| 026 Reforma - Versalles | 0 / 15 | 0.97 | 0.01 | 0-7 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 270 (25/26) a 115 (3/23)
2. Llevar **16 bicis** de 555 (27/28) a 114 (0/19)
3. Llevar **10 bicis** de 450 (28/28) a 113 (1/12)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2479 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.190 | 0.107 |
| Persistencia | 0.187 | 0.095 |
| Persistencia 0/1 | 0.187 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
