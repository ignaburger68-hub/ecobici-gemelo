# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 18:33 (hora de Ciudad de México).

## Último pronóstico: 30/11 18:33 a 19:33

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.5 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 020 Reforma- Río Támesis | 0 / 17 | 0.99 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.99 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 1 / 14 | 0.95 | 0.00 | 0-3 |
| 003 Reforma - Insurgentes | 1 / 28 | 0.92 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 8 / 10 | 0.01 | 0.83 | 5-10 |
| 086 Sullivan-Insurgentes | 3 / 14 | 0.81 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 1 / 31 | 0.81 | 0.00 | 2-14 |
| 113 General Prim-Versalles | 3 / 12 | 0.79 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 27 / 34 | 0.00 | 0.78 | 29-34 |
| 117 Londres-Nápoles | 5 / 28 | 0.76 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 555 (27/34) a 020 (0/17)
2. Llevar **10 bicis** de 260 (14/20) a 012 (1/14)
3. Llevar **7 bicis** de 048 (8/10) a 003 (1/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

990 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.111 | 0.035 |
| Sin resincronizar | 0.237 | 0.082 |
| Persistencia | 0.239 | 0.058 |
| Persistencia 0/1 | 0.239 | 0.058 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
