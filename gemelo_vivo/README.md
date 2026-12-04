# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 20:48 (hora de Ciudad de México).

## Último pronóstico: 03/12 20:48 a 21:48

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.8 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 31 / 31 | 0.00 | 1.00 | 29-31 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 1.00 | 30-33 |
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 0.99 | 9-11 |
| 107-108 Tolsa-Balderas | 9 / 9 | 0.00 | 0.99 | 6-9 |
| 041 Reforma - Av. de la Repúblic | 30 / 30 | 0.00 | 0.98 | 25-30 |
| 116 Londres-Roma | 20 / 20 | 0.00 | 0.96 | 16-20 |
| 270 De la República-Ponciano Arr | 27 / 30 | 0.00 | 0.94 | 26-30 |
| 113 General Prim-Versalles | 0 / 13 | 0.93 | 0.00 | 0-5 |
| 098 Emilio Dondé-Av. Balderas | 28 / 30 | 0.00 | 0.79 | 27-30 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 26 | 0.00 | 0.77 | 23-26 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 029 (33/33) a 010 (3/23)
2. Llevar **9 bicis** de 270 (27/30) a 113 (0/13)
3. Llevar **10 bicis** de 450 (31/31) a 114 (2/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1212 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.104 | 0.042 |
| Sin resincronizar | 0.224 | 0.091 |
| Persistencia | 0.228 | 0.076 |
| Persistencia 0/1 | 0.228 | 0.076 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
