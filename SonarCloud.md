### Informe de Trabajo Realizado para Configurar SonarCloud y Resolver Incidencias

---

#### **1. Fork del Repositorio de Funcionalidades Extra**
El primer paso consistió en realizar un **fork** del repositorio principal de "Funcionalidades Extra". Esto permitió trabajar en un entorno separado del proyecto original, facilitando la implementación de configuraciones y correcciones sin interferir en el desarrollo principal. 

#### **2. Configuración de SonarCloud**
Se configuró **SonarCloud** para habilitar el análisis de calidad de código en el proyecto. Las acciones realizadas fueron:
- Creación de un proyecto en la plataforma SonarCloud vinculado al repositorio fork.
- Configuración del archivo `sonar-project.properties` en el repositorio para definir las propiedades necesarias como:
  - Clave del proyecto.
  - Clave de la organización.
  - URL del servidor de análisis.
  - Rutas de los archivos fuente.

#### **3. Integración de GitHub Actions**
Para automatizar el análisis del código, se añadió una **GitHub Action** al repositorio:
- Configuración de un flujo de trabajo en el archivo `.github/workflows/sonarcloud.yml` para ejecutar SonarCloud en cada push y pull request.
- Se incluyeron credenciales de acceso seguras mediante **GitHub Secrets** para autenticar la integración con SonarCloud.

#### **4. Resolución de Incidencias**
Se corrigieron cuatro problemas detectados por SonarCloud durante el análisis inicial:

##### **4.1. Clone Implementation**
- **Problema:** Un método `clone` en el código autogenerado por Swagger presentaba un fallo, sugiriendo el uso de un constructor de copia o una fábrica en su lugar.
- **Solución:** Se verificó que el método no se utilizaba en ninguna parte del código. Por lo tanto, se eliminó el método sin afectar la funcionalidad de la aplicación.

##### **4.2. Ciclo entre Clases: Etiqueta y EtiquetaDB**
- **Problema:** Existía una dependencia cíclica entre las clases `Etiqueta` y `EtiquetaDB`, ya que ambas se llamaban mutuamente en sus constructores.
- **Solución:** Se creó una nueva interfaz llamada `EtiquetaInterface`, que define el método compartido por ambas clases. Esto permitió eliminar la dependencia directa entre ellas.

##### **4.3. Ciclo entre Clases: Contenido y ContenidoDB**
- **Problema:** Un problema similar al anterior se presentó entre las clases `Contenido` y `ContenidoDB`.
- **Solución:** Se diseñó una interfaz llamada `ContenidoInterface` que abstrae el método común, resolviendo la dependencia cíclica entre ambas clases.

##### **4.4. Ciclo entre Clases: Like y LikeDB**
- **Problema:** La misma dependencia cíclica existía entre las clases `Like` y `LikeDB`.
- **Solución:** Se implementó una interfaz denominada `LikeInterface`, siguiendo el mismo enfoque que en los casos anteriores, para romper la relación cíclica.

#### **5. Merge y Validación en SonarCloud**
- Una vez implementadas las soluciones, se realizaron las pruebas necesarias para confirmar que no se introdujeron nuevos fallos en el sistema.
- Se ejecutaron los **merge** correspondientes hacia la rama `main`. Esto activó automáticamente el análisis de SonarCloud a través de la GitHub Action configurada, confirmando que las correcciones eliminaron los fallos reportados inicialmente.

---

### **Resultados**
- El análisis de SonarCloud muestra un código más limpio, sin las incidencias críticas inicialmente detectadas.
- La integración de GitHub Actions asegura que futuros cambios en el repositorio sean evaluados automáticamente, mejorando la mantenibilidad y calidad del proyecto. 