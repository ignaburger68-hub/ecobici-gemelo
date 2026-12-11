# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 18:58 (hora de Ciudad de México).

## Último pronóstico: 10/12 18:58 a 19:58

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
| 555 Ribera de San Cosme - Insurg | 31 / 31 | 0.00 | 1.00 | 28-31 |
| 450 Ramos Arizpe- Av México Teno | 28 / 28 | 0.00 | 1.00 | 26-28 |
| 048 Independencia - Azueta | 9 / 9 | 0.01 | 0.99 | 5-9 |
| 113 General Prim-Versalles | 0 / 12 | 0.98 | 0.00 | 0-3 |
| 029 Reforma - Bucareli | 29 / 32 | 0.00 | 0.97 | 27-32 |
| 116 Londres-Roma | 20 / 20 | 0.01 | 0.96 | 9-19 |
| 086 Sullivan-Insurgentes | 10 / 10 | 0.18 | 0.92 | 1-10 |
| 115 Roma-Dinamarca | 1 / 21 | 0.91 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 2 / 29 | 0.84 | 0.00 | 0-6 |
| 031 Hamburgo - Insurgentes | 1 / 30 | 0.79 | 0.00 | 1-13 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (31/31) a 117 (2/29)
2. Llevar **15 bicis** de 450 (28/28) a 115 (1/21)
3. Llevar **18 bicis** de 029 (29/32) a 031 (1/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1708 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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
