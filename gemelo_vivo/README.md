# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 18:44 (hora de Ciudad de México).

## Último pronóstico: 12/12 18:44 a 19:44

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.1 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.99 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 0 / 28 | 0.98 | 0.00 | 1-11 |
| 012 Río Lerma - Villalongín | 0 / 14 | 0.98 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 0 / 25 | 0.97 | 0.00 | 0-9 |
| 086 Sullivan-Insurgentes | 1 / 14 | 0.81 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 1 / 19 | 0.80 | 0.00 | 0-7 |
| 450 Ramos Arizpe- Av México Teno | 1 / 31 | 0.77 | 0.00 | 0-4 |
| 116 Londres-Roma | 19 / 20 | 0.00 | 0.62 | 12-20 |
| 020 Reforma- Río Támesis | 2 / 21 | 0.60 | 0.00 | 0-10 |
| 026 Reforma - Versalles | 12 / 14 | 0.00 | 0.48 | 8-14 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 116 (19/20) a 041 (0/28)
2. Llevar **7 bicis** de 113 (12/14) a 115 (0/25)
3. Llevar **5 bicis** de 026 (12/14) a 085 (0/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1838 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.201 | 0.097 |
| Persistencia | 0.200 | 0.088 |
| Persistencia 0/1 | 0.200 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).
