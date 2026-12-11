# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 22:06 (hora de Ciudad de México).

## Último pronóstico: 10/12 22:05 a 23:05

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.9 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.72** y las **devoluciones por 0.78** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 031 Hamburgo - Insurgentes | 0 / 32 | 1.00 | 0.00 | 0-2 |
| 115 Roma-Dinamarca | 0 / 22 | 0.99 | 0.00 | 0-2 |
| 450 Ramos Arizpe- Av México Teno | 28 / 28 | 0.00 | 0.99 | 26-28 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.95 | 14-20 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.95 | 27-33 |
| 555 Ribera de San Cosme - Insurg | 30 / 31 | 0.00 | 0.92 | 27-31 |
| 026 Reforma - Versalles | 1 / 10 | 0.88 | 0.00 | 0-2 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.84 | 0.00 | 0-2 |
| 086 Sullivan-Insurgentes | 9 / 11 | 0.02 | 0.64 | 5-11 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 26 | 0.00 | 0.59 | 23-26 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 555 (30/31) a 031 (0/32)
2. Llevar **11 bicis** de 450 (28/28) a 115 (0/22)
3. Llevar **7 bicis** de 260 (20/20) a 026 (1/10)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1721 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.047 |
| Sin resincronizar | 0.208 | 0.096 |
| Persistencia | 0.206 | 0.087 |
| Persistencia 0/1 | 0.206 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
