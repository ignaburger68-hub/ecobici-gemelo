# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 16:24 (hora de Ciudad de México).

## Último pronóstico: 21/12 16:24 a 17:24

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.6 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.90** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 020 Reforma- Río Támesis | 18 / 18 | 0.00 | 0.99 | 13-18 |
| 086 Sullivan-Insurgentes | 14 / 15 | 0.00 | 0.98 | 12-15 |
| 118 Liverpool-Dinamarca | 0 / 18 | 0.98 | 0.00 | 0-8 |
| 029 Reforma - Bucareli | 30 / 30 | 0.00 | 0.98 | 25-30 |
| 115 Roma-Dinamarca | 1 / 22 | 0.90 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 1 / 15 | 0.84 | 0.00 | 0-7 |
| 008 Reforma - General Prim | 1 / 16 | 0.84 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 10 / 12 | 0.00 | 0.74 | 7-12 |
| 085 Rosas Moreno - Sullivan | 2 / 14 | 0.60 | 0.00 | 0-7 |
| 041 Reforma - Av. de la Repúblic | 3 / 31 | 0.59 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 086 (14/15) a 115 (1/22)
2. Llevar **10 bicis** de 029 (30/30) a 118 (0/18)
3. Llevar **8 bicis** de 020 (18/18) a 008 (1/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2469 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.190 | 0.107 |
| Persistencia | 0.187 | 0.095 |
| Persistencia 0/1 | 0.187 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
