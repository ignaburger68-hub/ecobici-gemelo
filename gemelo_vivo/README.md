# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 19:22 (hora de Ciudad de México).

## Último pronóstico: 08/12 19:22 a 20:22

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.5 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 1.00 | 17-20 |
| 115 Roma-Dinamarca | 0 / 21 | 1.00 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 0 / 13 | 0.98 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 12 / 12 | 0.01 | 0.98 | 7-12 |
| 555 Ribera de San Cosme - Insurg | 29 / 31 | 0.00 | 0.96 | 26-31 |
| 117 Londres-Nápoles | 1 / 29 | 0.94 | 0.00 | 0-7 |
| 029 Reforma - Bucareli | 31 / 33 | 0.00 | 0.90 | 22-32 |
| 031 Hamburgo - Insurgentes | 1 / 27 | 0.83 | 0.00 | 1-11 |
| 048 Independencia - Azueta | 9 / 10 | 0.03 | 0.83 | 5-10 |
| 020 Reforma- Río Támesis | 1 / 19 | 0.83 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (29/31) a 117 (1/29)
2. Llevar **15 bicis** de 260 (20/20) a 115 (0/21)
3. Llevar **13 bicis** de 029 (31/33) a 031 (1/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1566 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.045 |
| Sin resincronizar | 0.213 | 0.095 |
| Persistencia | 0.213 | 0.082 |
| Persistencia 0/1 | 0.213 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
