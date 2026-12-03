# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 19:19 (hora de Ciudad de México).

## Último pronóstico: 02/12 19:19 a 20:19

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.2 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 25 / 25 | 0.00 | 1.00 | 19-25 |
| 098 Emilio Dondé-Av. Balderas | 28 / 28 | 0.00 | 1.00 | 26-28 |
| 450 Ramos Arizpe- Av México Teno | 28 / 28 | 0.00 | 0.99 | 25-28 |
| 113 General Prim-Versalles | 0 / 13 | 0.99 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 0 / 9 | 0.98 | 0.03 | 0-6 |
| 029 Reforma - Bucareli | 29 / 29 | 0.00 | 0.98 | 18-27 |
| 270 De la República-Ponciano Arr | 21 / 21 | 0.00 | 0.98 | 16-21 |
| 259 Tómas Alva Edison-Ponciano A | 23 / 24 | 0.00 | 0.96 | 21-24 |
| 008 Reforma - General Prim | 0 / 13 | 0.96 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 0 / 16 | 0.96 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 555 (25/25) a 031 (1/27)
2. Llevar **17 bicis** de 450 (28/28) a 003 (2/27)
3. Llevar **10 bicis** de 260 (12/14) a 115 (1/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1135 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.038 |
| Sin resincronizar | 0.237 | 0.085 |
| Persistencia | 0.240 | 0.063 |
| Persistencia 0/1 | 0.240 | 0.063 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
