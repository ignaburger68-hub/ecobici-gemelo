# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 10:12 (hora de Ciudad de México).

## Último pronóstico: 14/12 10:11 a 11:11

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.1 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 23 / 23 | 0.00 | 0.99 | 18-23 |
| 260 Av. Juárez-Balderas | 0 / 20 | 0.99 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 0 / 28 | 0.99 | 0.00 | 0-4 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 26 | 0.98 | 0.00 | 0-5 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.97 | 23-30 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.89 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 28 / 30 | 0.00 | 0.88 | 24-30 |
| 113 General Prim-Versalles | 12 / 14 | 0.00 | 0.86 | 10-14 |
| 450 Ramos Arizpe- Av México Teno | 1 / 30 | 0.85 | 0.00 | 0-3 |
| 116 Londres-Roma | 20 / 22 | 0.00 | 0.83 | 18-22 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 114 (23/23) a 041 (0/28)
2. Llevar **14 bicis** de 555 (28/30) a 260 (0/20)
3. Llevar **13 bicis** de 116 (20/22) a 256 (1/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1944 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.201 | 0.096 |
| Persistencia | 0.201 | 0.088 |
| Persistencia 0/1 | 0.201 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
