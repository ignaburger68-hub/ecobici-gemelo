# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 17:58 (hora de Ciudad de México).

## Último pronóstico: 18/12 17:58 a 18:58

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.6 °C** · sin lluvia · viento 10 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 28 / 28 | 0.00 | 1.00 | 27-28 |
| 555 Ribera de San Cosme - Insurg | 32 / 32 | 0.00 | 1.00 | 30-32 |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.99 | 18-20 |
| 086 Sullivan-Insurgentes | 14 / 16 | 0.00 | 0.99 | 12-16 |
| 113 General Prim-Versalles | 11 / 11 | 0.07 | 0.98 | 2-11 |
| 026 Reforma - Versalles | 12 / 12 | 0.01 | 0.97 | 6-12 |
| 098 Emilio Dondé-Av. Balderas | 26 / 27 | 0.00 | 0.96 | 24-27 |
| 259 Tómas Alva Edison-Ponciano A | 26 / 27 | 0.00 | 0.95 | 25-27 |
| 270 De la República-Ponciano Arr | 26 / 30 | 0.00 | 0.91 | 28-30 |
| 031 Hamburgo - Insurgentes | 31 / 32 | 0.00 | 0.90 | 19-31 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (32/32) a 263 (2/29)
2. Llevar **19 bicis** de 450 (28/28) a 255 (9/34)
3. Llevar **15 bicis** de 260 (19/20) a 041 (5/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2262 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
