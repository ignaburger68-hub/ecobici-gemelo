# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 12:10 (hora de Ciudad de México).

## Último pronóstico: 03/12 12:10 a 13:10

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.9 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 020 Reforma- Río Támesis | 18 / 18 | 0.00 | 1.00 | 14-18 |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 0.99 | 11-14 |
| 026 Reforma - Versalles | 12 / 12 | 0.00 | 0.99 | 8-12 |
| 107-108 Tolsa-Balderas | 11 / 11 | 0.01 | 0.98 | 6-11 |
| 048 Independencia - Azueta | 0 / 7 | 0.97 | 0.08 | 0-6 |
| 116 Londres-Roma | 16 / 18 | 0.00 | 0.97 | 14-18 |
| 010 Reforma - Ramírez | 21 / 21 | 0.00 | 0.97 | 12-21 |
| 260 Av. Juárez-Balderas | 0 / 17 | 0.90 | 0.00 | 1-10 |
| 115 Roma-Dinamarca | 21 / 22 | 0.00 | 0.81 | 14-22 |
| 114 Lucerna-Abraham González | 17 / 19 | 0.00 | 0.81 | 16-19 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 116 (16/18) a 256 (2/21)
2. Llevar **10 bicis** de 113 (14/14) a 041 (1/29)
3. Llevar **6 bicis** de 107-108 (11/11) a 085 (1/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1176 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.106 | 0.040 |
| Sin resincronizar | 0.230 | 0.088 |
| Persistencia | 0.234 | 0.069 |
| Persistencia 0/1 | 0.234 | 0.069 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
