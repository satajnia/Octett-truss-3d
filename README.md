# Simulador 3D de Octet Truss (Buckminster Fuller)

Visualización interactiva en 3D de la **cercha de octaedro-tetraedro** (*Octet Truss*), la geometría espacial patentada por Buckminster Fuller en 1961 que permite rellenar el espacio tridimensional mediante barras de igual longitud sin dejar huecos.

## Características de la simulación

* **Exploración orbital libre:** Rota, haz zoom y desplázate alrededor de la estructura en tiempo real.
* **Vista explosiva interactiva:** Separa radialmente los **8 tetraedros** que rodean al **octaedro central** para visualizar cómo encajan sus caras triangulares sin solapamientos.
* **Niveles de escala:** Alterna entre la celda unitaria mínima y mallas espaciales extendidas.
* **Inspección de nodos (12 conexiones):** Resalta un nodo interior para comprobar cómo convergen exactamente **12 barras idénticas** en las 12 direcciones del espacio, repartiendo esfuerzos de forma omnidireccional.

## Fundamento geométrico

Un tetraedro regular por sí solo no puede teselar el espacio tridimensional. Sin embargo, los huecos que quedan al unir tetraedros por sus aristas tienen exactamente forma de **octaedros regulares**:

* **Proporción volumétrica:** 2 tetraedros por cada 1 octaedro.
* **Longitud uniforme:** Todas las aristas de ambos poliedros miden exactamente lo mismo, facilitando la fabricación modular en serie.
* **Estabilidad estructural:** Mientras que un octaedro aislado puede deformarse, al estar rodeado por tetraedros en sus 8 caras queda completamente triangulado y rígido en las tres dimensiones.

## Uso y ejecución

El proyecto está contenido en un único archivo autocontenido (`octet_truss_3d.html`) sin necesidad de compilación previa:

1. Clona o descarga este repositorio:
   ```bash
   git clone [https://github.com/tu-usuario/octet-truss-3d.git](https://github.com/tu-usuario/octet-truss-3d.git)
