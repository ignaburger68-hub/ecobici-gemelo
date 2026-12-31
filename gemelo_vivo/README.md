# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 17:46 (hora de Ciudad de México).

## Último pronóstico: 31/12 17:45 a 18:45

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 26 | 0.99 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 17 / 17 | 0.00 | 0.97 | 10-17 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.94 | 0.00 | 0-2 |
| 115 Roma-Dinamarca | 1 / 22 | 0.91 | 0.00 | 0-6 |
| 114 Lucerna-Abraham González | 1 / 22 | 0.89 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 1 / 25 | 0.86 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 1 / 20 | 0.86 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 1 / 31 | 0.84 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 2 / 12 | 0.84 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 3 / 13 | 0.78 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 086 (17/17) a 041 (0/26)
2. Llevar **14 bicis** de 107-108 (34/54) a 118 (1/19)
3. Llevar **10 bicis** de 003 (20/30) a 020 (1/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3186 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.047 |
| Sin resincronizar | 0.173 | 0.107 |
| Persistencia | 0.162 | 0.089 |
| Persistencia 0/1 | 0.162 | 0.089 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
