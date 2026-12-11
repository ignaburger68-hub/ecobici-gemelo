# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 19:14 (hora de Ciudad de México).

## Último pronóstico: 10/12 19:14 a 20:14

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.2 °C** · sin lluvia · viento 11 km/h · día hábil

El clima multiplica los **retiros por 0.71** y las **devoluciones por 0.78** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 30 / 31 | 0.00 | 1.00 | 28-31 |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.99 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 1 / 12 | 0.98 | 0.00 | 0-4 |
| 450 Ramos Arizpe- Av México Teno | 26 / 27 | 0.00 | 0.98 | 24-27 |
| 115 Roma-Dinamarca | 0 / 21 | 0.98 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 10 / 10 | 0.09 | 0.97 | 2-10 |
| 270 De la República-Ponciano Arr | 27 / 28 | 0.00 | 0.96 | 22-28 |
| 048 Independencia - Azueta | 7 / 8 | 0.03 | 0.95 | 3-8 |
| 029 Reforma - Bucareli | 30 / 33 | 0.00 | 0.94 | 28-33 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 26 | 0.00 | 0.93 | 22-26 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 555 (30/31) a 115 (0/21)
2. Llevar **10 bicis** de 450 (26/27) a 113 (1/12)
3. Llevar **15 bicis** de 029 (30/33) a 118 (0/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1709 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.047 |
| Sin resincronizar | 0.209 | 0.095 |
| Persistencia | 0.206 | 0.085 |
| Persistencia 0/1 | 0.206 | 0.085 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
