# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 16:24 (hora de Ciudad de México).

## Último pronóstico: 30/11 16:24 a 17:24

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.1 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 26 | 1.00 | 0.00 | 0-2 |
| 026 Reforma - Versalles | 0 / 12 | 0.99 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 2 / 29 | 0.97 | 0.00 | 0-4 |
| 255 José Rosas Moreno-Guillermo  | 0 / 33 | 0.97 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 1 / 29 | 0.97 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 1 / 19 | 0.89 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 3 / 34 | 0.89 | 0.00 | 0-7 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 24 | 0.82 | 0.00 | 0-6 |
| 270 De la República-Ponciano Arr | 3 / 32 | 0.69 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 4 / 19 | 0.64 | 0.00 | 0-9 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 119 (19/25) a 010 (0/26)
2. Llevar **12 bicis** de 114 (17/21) a 117 (2/29)
3. Llevar **20 bicis** de 107-108 (34/53) a 555 (3/34)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

981 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.236 | 0.082 |
| Persistencia | 0.239 | 0.058 |
| Persistencia 0/1 | 0.239 | 0.058 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
