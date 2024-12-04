# Informe de Trabajo Realizado para Configurar SonarCloud y Resolver Incidencias

---

## **1. Fork del Repositorio de Funcionalidades Extra**
El primer paso consistió en realizar un **fork** del repositorio principal de "Funcionalidades Extra". Esto permitió trabajar en un entorno separado del proyecto original, facilitando la implementación de configuraciones y correcciones sin interferir en el desarrollo principal. 

## **2. Configuración de SonarCloud**
Se configuró **SonarCloud** para habilitar el análisis de calidad de código en el proyecto. Las acciones realizadas fueron:
- Asignar mi cuenta de Github como una organización a SonarCloud.
- Creación de un proyecto en la plataforma SonarCloud vinculado al repositorio fork.

## **3. Integración de GitHub Actions**
Para automatizar el análisis del código, se añadió una **GitHub Action** al repositorio:
- Configuración de un flujo de trabajo en el archivo `.github/workflows/build.yml` para ejecutar SonarCloud en cada push y pull request.
- Se incluyeron credenciales de acceso seguras mediante **GitHub Secrets** para autenticar la integración con SonarCloud.

## **4. Resolución de Incidencias**
Se corrigieron cuatro problemas detectados por SonarCloud durante el análisis inicial:

### **4.1. Método _Clone_**
- **Problema:** Un método `clone` en el código autogenerado por Swagger presentaba un fallo, sugiriendo el uso de un constructor de copia o una fábrica en su lugar.
- **Solución:** Se verificó que el método no se utilizaba en ninguna parte del código. Por lo tanto, se eliminó el método sin afectar la funcionalidad de la aplicación.
- **Enlace a la incidencia** https://sonarcloud.io/project/issues?open=AZORBC3prKKSxwFn7qW2&id=RubenUex_sonarcloud-proyecto24-gc03-Funcionalidades-Extra.

### **4.2. Ciclo entre Clases: Etiqueta y EtiquetaDB**
- **Problema:** Existía una dependencia cíclica entre las clases `Etiqueta` y `EtiquetaDB`, ya que ambas se llamaban mutuamente en sus constructores.
- **Solución:** Se creó una nueva interfaz llamada `EtiquetaInterface`, que define el método compartido por ambas clases. Esto permitió eliminar la dependencia directa entre ellas.
- **Enlace a la incidencia** https://sonarcloud.io/project/issues?open=AZOREUCMYWhv7ToSsuaC&id=RubenUex_sonarcloud-proyecto24-gc03-Funcionalidades-Extra

### **4.3. Ciclo entre Clases: Contenido y ContenidoDB**
- **Problema:** Un problema similar al anterior se presentó entre las clases `Contenido` y `ContenidoDB`.
- **Solución:** Se diseñó una interfaz llamada `ContenidoInterface` que abstrae el método común, resolviendo la dependencia cíclica entre ambas clases.
- **Enlace a la incidencia** https://sonarcloud.io/project/issues?open=AZOREUChYWhv7ToSsuaD&id=RubenUex_sonarcloud-proyecto24-gc03-Funcionalidades-Extra

### **4.4. Ciclo entre Clases: Like y LikeDB**
- **Problema:** La misma dependencia cíclica existía entre las clases `Like` y `LikeDB`.
- **Solución:** Se implementó una interfaz denominada `LikeInterface`, siguiendo el mismo enfoque que en los casos anteriores, para romper la relación cíclica.
- **Enlace a la incidencia** https://sonarcloud.io/project/issues?open=AZOREUBrYWhv7ToSsuZ1&id=RubenUex_sonarcloud-proyecto24-gc03-Funcionalidades-Extra

## **5. Merge y Validación en SonarCloud**
- Una vez implementadas las soluciones, se realizaron las pruebas necesarias para confirmar que no se introdujeron nuevos fallos en el sistema.
- Se ejecutaron los **merge** correspondientes hacia la rama `main`. Esto activó automáticamente el análisis de SonarCloud a través de la GitHub Action configurada, confirmando que las correcciones eliminaron los fallos reportados inicialmente.

---

# **Resultados**
- El análisis de SonarCloud muestra un código más limpio, sin las incidencias críticas inicialmente detectadas. Como se puede observar en los enlace proporcionados, están marcadas como "Fixed".
- Se puede observar en _Activity_ que las incidencias se han reducido desde 154 a 149 (se ha solucionado automáticamente alguna incidencia relativa a importaciones mientras se corregía la dependencia cíclica).
- La integración de GitHub Actions asegura que futuros cambios en el repositorio sean evaluados automáticamente, mejorando la mantenibilidad y calidad del proyecto.