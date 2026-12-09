# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 19:08 (hora de Ciudad de México).

## Último pronóstico: 08/12 19:08 a 20:08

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
| 113 General Prim-Versalles | 0 / 12 | 1.00 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 34 / 34 | 0.00 | 0.99 | 25-33 |
| 555 Ribera de San Cosme - Insurg | 28 / 31 | 0.00 | 0.98 | 27-31 |
| 026 Reforma - Versalles | 12 / 12 | 0.01 | 0.97 | 6-12 |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.96 | 17-20 |
| 117 Londres-Nápoles | 3 / 29 | 0.85 | 0.00 | 0-6 |
| 031 Hamburgo - Insurgentes | 1 / 28 | 0.79 | 0.00 | 1-10 |
| 115 Roma-Dinamarca | 3 / 21 | 0.73 | 0.00 | 0-7 |
| 112 Av. Morelos-Abraham González | 1 / 20 | 0.72 | 0.00 | 1-9 |
| 450 Ramos Arizpe- Av México Teno | 20 / 28 | 0.00 | 0.69 | 23-28 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (28/31) a 117 (3/29)
2. Llevar **11 bicis** de 029 (34/34) a 113 (0/12)
3. Llevar **13 bicis** de 260 (19/20) a 115 (3/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1565 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.045 |
| Sin resincronizar | 0.214 | 0.095 |
| Persistencia | 0.212 | 0.082 |
| Persistencia 0/1 | 0.212 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
