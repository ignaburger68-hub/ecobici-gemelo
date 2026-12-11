# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 21:51 (hora de Ciudad de México).

## Último pronóstico: 10/12 21:51 a 22:51

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.9 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.72** y las **devoluciones por 0.78** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 31 / 31 | 0.00 | 1.00 | 28-31 |
| 450 Ramos Arizpe- Av México Teno | 28 / 28 | 0.00 | 0.99 | 26-28 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.99 | 16-21 |
| 029 Reforma - Bucareli | 34 / 34 | 0.00 | 0.98 | 28-34 |
| 086 Sullivan-Insurgentes | 9 / 10 | 0.01 | 0.90 | 5-10 |
| 118 Liverpool-Dinamarca | 1 / 18 | 0.79 | 0.00 | 0-3 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 26 | 0.00 | 0.74 | 24-26 |
| 115 Roma-Dinamarca | 1 / 22 | 0.73 | 0.00 | 0-3 |
| 255 José Rosas Moreno-Guillermo  | 30 / 32 | 0.00 | 0.67 | 29-32 |
| 026 Reforma - Versalles | 2 / 11 | 0.66 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (31/31) a 031 (4/32)
2. Llevar **12 bicis** de 260 (21/21) a 118 (1/18)
3. Llevar **6 bicis** de 086 (9/10) a 026 (2/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1720 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.047 |
| Sin resincronizar | 0.208 | 0.095 |
| Persistencia | 0.206 | 0.087 |
| Persistencia 0/1 | 0.206 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
