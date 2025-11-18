
Integrante | Actividad Realizada

Mónica Gómez (Product Owner)= Implementó y validó la configuración completa de Docker, logrando que el entorno sea reproducible y funcional para todos los miembros del equipo. Supervisó además la integración con el entorno de ejecución del proyecto.

Aroa (Scrum Master)= Se descartó el modelo LightGBM previamente entrenado, ya que no mostraba mejora en las métricas de precisión. Coordinó la revisión de resultados y la decisión de abandonar esta línea de trabajo.

Noe (Developer)= Investigó y comenzó a probar la implementación de un doble filtro para el proceso de entrenamiento, buscando mejorar la calidad del dataset y el rendimiento del modelo.

María (Developer)= Inició el entrenamiento con datos de imágenes, abriendo una nueva línea experimental en el proyecto para evaluar si el enfoque visual puede ofrecer mejores resultados.

<h2 data-start="1341" data-end="1370"><strong data-start="1344" data-end="1370">Observaciones Técnicas</strong></h2>
<ul data-start="1371" data-end="1917">
<li data-start="1371" data-end="1481">
<p data-start="1373" data-end="1481"><strong data-start="1373" data-end="1384">Docker:</strong> ya se encuentra configurado y operativo, permitiendo ejecución uniforme entre desarrolladores.</p>
</li>
<li data-start="1482" data-end="1634">
<p data-start="1484" data-end="1634"><strong data-start="1484" data-end="1504">Modelo LightGBM:</strong> se decidió <strong data-start="1516" data-end="1529">descartar</strong> definitivamente esta aproximación, ya que las métricas permanecían bajas y sin mejoras significativas.</p>
</li>
<li data-start="1635" data-end="1917">
<p data-start="1637" data-end="1662"><strong data-start="1637" data-end="1660">Nuevas estrategias:</strong></p>
<ul data-start="1665" data-end="1917">
<li data-start="1665" data-end="1800">
<p data-start="1667" data-end="1800">Noe comenzó pruebas con <strong data-start="1691" data-end="1724">doble filtro de entrenamiento</strong> (posiblemente basado en preprocesamiento o selección de características).</p>
</li>
<li data-start="1803" data-end="1917">
<p data-start="1805" data-end="1917">María inicia la <strong data-start="1821" data-end="1869">fase de entrenamiento de modelos de imágenes</strong>, explorando técnicas de clasificación visual.</p>
</li>
</ul>
</li>
</ul>
<hr data-start="1919" data-end="1922">
<h2 data-start="1924" data-end="1947"><strong data-start="1927" data-end="1947">Siguientes Pasos</strong></h2>
<ul data-start="1948" data-end="2317">
<li data-start="1948" data-end="2016">
<p data-start="1950" data-end="2016">Verificar la efectividad del <strong data-start="1979" data-end="1995">doble filtro</strong> propuesto por Noe.</p>
</li>
<li data-start="2017" data-end="2096">
<p data-start="2019" data-end="2096">Continuar la configuración del <strong data-start="2050" data-end="2074">pipeline de imágenes</strong> iniciado por María.</p>
</li>
<li data-start="2097" data-end="2170">
<p data-start="2099" data-end="2170">Evaluar posibles modelos base para imágenes (ej. CNNs preentrenadas).</p>
</li>
<li data-start="2171" data-end="2247">
<p data-start="2173" data-end="2247">Realizar integración de los nuevos resultados dentro del entorno Docker.</p>
</li>
<li data-start="2248" data-end="2317">
<p data-start="2250" data-end="2317">Preparar avance para revisión en la próxima reunión de seguimiento.</p>
</li>
</ul>
