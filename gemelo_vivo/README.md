# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 20:46 (hora de Ciudad de México).

## Último pronóstico: 01/12 20:46 a 21:46

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.1 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 13 | 0.99 | 0.00 | 0-3 |
| 450 Ramos Arizpe- Av México Teno | 26 / 26 | 0.00 | 0.99 | 23-26 |
| 118 Liverpool-Dinamarca | 0 / 14 | 0.98 | 0.00 | 0-3 |
| 116 Londres-Roma | 0 / 20 | 0.98 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 0 / 28 | 0.98 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 0 / 13 | 0.98 | 0.00 | 0-3 |
| 117 Londres-Nápoles | 0 / 26 | 0.97 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 0 / 8 | 0.97 | 0.04 | 0-6 |
| 119 Turín-Abraham González | 0 / 21 | 0.97 | 0.00 | 0-7 |
| 113 General Prim-Versalles | 0 / 14 | 0.97 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 450 (26/26) a 115 (1/23)
2. Llevar **9 bicis** de 029 (26/28) a 026 (0/13)
3. Llevar **15 bicis** de 270 (25/27) a 117 (0/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1070 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.237 | 0.081 |
| Persistencia | 0.240 | 0.060 |
| Persistencia 0/1 | 0.240 | 0.060 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
