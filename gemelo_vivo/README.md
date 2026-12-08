# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 09:52 (hora de Ciudad de México).

## Último pronóstico: 08/12 09:52 a 10:52

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.1 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 117 Londres-Nápoles | 31 / 31 | 0.00 | 1.00 | 25-31 |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 1.00 | 13-17 |
| 114 Lucerna-Abraham González | 23 / 23 | 0.00 | 1.00 | 20-23 |
| 048 Independencia - Azueta | 11 / 11 | 0.01 | 1.00 | 5-11 |
| 031 Hamburgo - Insurgentes | 34 / 34 | 0.00 | 0.99 | 29-34 |
| 555 Ribera de San Cosme - Insurg | 0 / 28 | 0.99 | 0.00 | 0-7 |
| 115 Roma-Dinamarca | 25 / 25 | 0.00 | 0.98 | 20-25 |
| 450 Ramos Arizpe- Av México Teno | 0 / 29 | 0.98 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 13 / 14 | 0.00 | 0.98 | 12-14 |
| 020 Reforma- Río Támesis | 20 / 20 | 0.00 | 0.97 | 16-20 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 117 (31/31) a 555 (0/28)
2. Llevar **13 bicis** de 118 (17/17) a 256 (1/20)
3. Llevar **17 bicis** de 114 (23/23) a 041 (1/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1526 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.214 | 0.093 |
| Persistencia | 0.215 | 0.079 |
| Persistencia 0/1 | 0.215 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
