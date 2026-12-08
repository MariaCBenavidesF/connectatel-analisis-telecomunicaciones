# ConnectaTel: análisis de uso de clientes

Proyecto de análisis exploratorio de una empresa de telecomunicaciones con operaciones en Colombia y México. El objetivo es revisar la calidad de datos, describir el uso observado de llamadas y mensajes, detectar valores atípicos y segmentar clientes para orientar hipótesis comerciales.

## Fuentes

- `plans.csv`: dos planes, beneficios y tarifas.
- `users_latam.csv`: 4.000 clientes, edad, ciudad, plan, fecha de alta y baja.
- `usage.csv`: 40.000 eventos de llamadas y mensajes.

Los archivos se leen desde `/datasets/plans.csv`, `/datasets/users_latam.csv` y `/datasets/usage.csv` en el entorno de TripleTen. Los CSV originales no se incluyen aquí; para reproducir fuera de ese entorno, obtén las fuentes del proyecto y ajusta esas tres rutas al directorio local.

## Pasos del análisis

1. Inspección de estructura, tipos, nulos, categorías y fechas.
2. Limpieza de la edad sentinel `-999`, la ciudad `?` y fechas posteriores al corte de 2024.
3. Agregación de mensajes, llamadas y minutos por `user_id`, con unión a la tabla de clientes.
4. Estadísticas descriptivas, histogramas, boxplots y límites superiores por IQR.
5. Segmentos de uso con umbrales de 5 y 10 eventos; segmentos de edad: menos de 30, 30–59 y 60 o más. Comparación descriptiva por plan y país conocido.
6. Conclusiones ejecutivas y recomendaciones sujetas a validación.

## Reproducción

Abre `S7 Version-Estudiante-Project-ConnectaTel.ipynb` en JupyterLab o Google Colab. Instala `pandas`, `numpy`, `matplotlib` y `seaborn`. Coloca los CSV en `/datasets/` en un entorno compatible o cambia las rutas en la celda de carga. Ejecuta las celdas en orden desde un kernel limpio. Comprueba que las entradas tengan 2 planes, 4.000 clientes y 40.000 eventos antes de interpretar los resultados.

## Hallazgos y alcance

El segmento de uso medio agrupa 2.943 clientes (73,58 %), el bajo 779 (19,48 %) y el alto 278 (6,95 %). La edad mediana tras limpieza es 48 años. El IQR señala 46 casos altos en mensajes, 30 en llamadas y 96 en minutos, conservados como posible actividad legítima. Hay 565 ciudades desconocidas y 50 eventos sin fecha. Los datos no contienen facturación ni consumo de GB y los cupos de los planes son mensuales: el volumen de eventos observado no permite calcular rentabilidad ni excedentes por cliente.
