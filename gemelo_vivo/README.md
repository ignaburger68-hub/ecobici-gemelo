# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 10:19 (hora de Ciudad de México).

## Último pronóstico: 09/12 10:19 a 11:19

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.4 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 0.99 | 9-13 |
| 098 Emilio Dondé-Av. Balderas | 0 / 26 | 0.99 | 0.00 | 0-6 |
| 263 Sadi Carnot - Gómez Farias | 0 / 27 | 0.98 | 0.00 | 0-3 |
| 555 Ribera de San Cosme - Insurg | 0 / 31 | 0.97 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 26 / 28 | 0.00 | 0.87 | 24-28 |
| 118 Liverpool-Dinamarca | 16 / 17 | 0.00 | 0.87 | 13-17 |
| 107-108 Tolsa-Balderas | 0 / 53 | 0.86 | 0.00 | 3-13 |
| 026 Reforma - Versalles | 10 / 11 | 0.00 | 0.85 | 6-11 |
| 256 Gómez Farías-Sadi Carnot | 1 / 19 | 0.84 | 0.00 | 0-4 |
| 450 Ramos Arizpe- Av México Teno | 1 / 28 | 0.81 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 117 (26/28) a 555 (0/31)
2. Llevar **8 bicis** de 113 (13/13) a 098 (0/26)
3. Llevar **10 bicis** de 118 (16/17) a 256 (1/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1600 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.046 |
| Sin resincronizar | 0.213 | 0.095 |
| Persistencia | 0.212 | 0.082 |
| Persistencia 0/1 | 0.212 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
