# DIARIO.md

# Implementación de un Pipeline CI/CD con Jenkins y Node.js

## Introducción

Durante esta práctica se ha montado un entorno básico de integración continua utilizando Jenkins sobre una aplicación backend desarrollada con Node.js. El objetivo principal ha sido automatizar distintas tareas habituales del desarrollo: instalación de dependencias, validación del código, ejecución de pruebas y generación de la build final mediante un pipeline definido en un fichero `Jenkinsfile`.

Todo el proceso se ha apoyado en GitHub como repositorio remoto y en Jenkins ejecutándose mediante contenedores Docker.

---

# 1. Publicación del proyecto en GitHub

Antes de configurar Jenkins fue necesario subir el proyecto backend a un repositorio remoto de GitHub para que pudiera ser clonado automáticamente desde Jenkins.

## Inicialización del repositorio Git

Situándose dentro de la carpeta `backend`, se ejecutó:

```bash
git init
```

Con esto se creó el repositorio local.

---

## Preparación del primer commit

A continuación se añadieron todos los archivos y se creó el commit inicial:

```bash
git add .
git commit -m "Primer commit del backend"
```

---

## Creación del repositorio remoto

Desde GitHub se creó un nuevo repositorio público.

Posteriormente se enlazó el repositorio local con el remoto:

```bash
git remote add origin <URL_REPOSITORIO>
```

Finalmente se subió el contenido:

```bash
git push -u origin main
```

Con esto el proyecto quedó disponible online para Jenkins.

---

# 2. Creación del Jenkinsfile

El siguiente paso consistió en crear el archivo `Jenkinsfile` en la raíz del proyecto.

Este fichero contiene todas las instrucciones que Jenkins ejecutará automáticamente.

## Jenkinsfile utilizado

```groovy
pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        timestamps()
        timeout(time: 5, unit: 'MINUTES')
    }

    environment {
        FORCE_COLOR = '0'
        NO_COLOR = 'true'
    }

    stages {

        stage('Audit tools') {
            steps {
                sh 'node --version'
            }
        }

        stage('Install dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Generate files') {
            steps {
                sh 'npm run prisma:generate'
            }
        }

        stage('Format check') {
            steps {
                sh 'npm run format:check'
            }
        }

        stage('Code quality') {
            steps {
                sh 'npm run lint'
            }
        }

        stage('Type check') {
            steps {
                sh 'npm run type-check'
            }
        }

        stage('Tests') {
            steps {
                sh 'npm run test'
            }
        }

        stage('Build') {
            steps {
                sh 'npm run build'

                archiveArtifacts artifacts: 'dist/**', fingerprint: true
            }
        }
    }

    post {

        success {
            echo 'Build completed correctly'
        }

        failure {
            echo 'Build failed'
        }

        always {
            cleanWs()
        }
    }
}
```

---

## Subida del Jenkinsfile

Una vez creado el archivo se añadieron los cambios al repositorio:

```bash
git add Jenkinsfile
git commit -m "Configuración inicial del pipeline"
git push
```

---

# 3. Configuración de Jenkins

## Levantar Jenkins con Docker Compose

Para iniciar Jenkins se utilizó Docker Compose:

```bash
docker compose up
```

Tras unos segundos el contenedor quedó operativo.

---

## Acceso vía navegador

Se accedió desde el navegador utilizando:

```text
http://localhost:8080
```

---

## Obtención de la contraseña inicial

Durante el primer arranque Jenkins solicita una contraseña temporal.

Puede obtenerse desde los logs del contenedor o mediante:

```bash
docker compose exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

---

## Configuración inicial

Después de introducir la contraseña:

* Se instalaron los plugins recomendados.
* Se creó el usuario administrador.
* Se accedió al panel principal de Jenkins.

---

# 4. Creación del MultiBranch Pipeline

Desde la página principal de Jenkins se creó un nuevo proyecto.

## Pasos realizados

1. Pulsar en:

```text
New Item
```

2. Introducir un nombre para el proyecto:

```text
pipeline-backend
```

3. Seleccionar:

```text
Multibranch Pipeline
```

4. Confirmar con:

```text
OK
```

---

# 5. Conexión con GitHub

Dentro de la configuración del pipeline:

* En `Branch Sources` se añadió una fuente GitHub.
* Se indicó la URL HTTPS del repositorio.

Ejemplo:

```text
https://github.com/usuario/backend-node
```

---

## Uso de credenciales

Aunque el repositorio era público, se añadió un token personal de GitHub para evitar posibles limitaciones de acceso.

---

# 6. Configuración del Jenkinsfile

En la sección `Build Configuration` se configuró:

```text
Mode: by Jenkinsfile
```

y como ruta:

```text
Jenkinsfile
```

Al guardar la configuración Jenkins detectó automáticamente la rama `main` y comenzó la ejecución del pipeline.

---

# 7. Verificación del pipeline

Una vez finalizada la ejecución se revisaron distintos apartados del proyecto.

## Consola de salida

Desde `Console Output` se verificó:

* Ejecución correcta de las etapas.
* Instalación de dependencias.
* Ejecución de tests.
* Construcción del proyecto.

---

## Mensajes post ejecución

En caso de éxito aparecía:

```text
Build completed correctly
```

En caso de error:

```text
Build failed
```

---

## Limpieza automática

También se comprobó el funcionamiento de:

```groovy
cleanWs()
```

para eliminar automáticamente los archivos temporales del workspace.

---

## Verificación de artefactos

Dentro del apartado:

```text
Build Artifacts
```

se comprobó el archivado correcto del contenido generado en `dist/`.

---

# Capturas

## Captura 1

![Captura 1](Capturas/Imagen1.png)

---

## Captura 2

![Captura 2](Capturas/Imagen2.png)

---

## Captura 3

![Captura 3](Capturas/Imagen3.png)

---

## Captura 4

![Captura 4](Capturas/Imagen4.png)

---

# Conclusiones

La práctica permitió montar un pipeline CI/CD funcional utilizando Jenkins junto con GitHub sobre un proyecto Node.js.

Gracias a la automatización configurada mediante el `Jenkinsfile`, Jenkins ejecuta automáticamente tareas de validación, testing y construcción del proyecto cada vez que se producen cambios en el repositorio.

Además, el uso de MultiBranch Pipeline facilita trabajar con distintas ramas y mantener un flujo de trabajo mucho más automatizado y cercano a entornos reales de desarrollo.


La integración entre GitHub y Jenkins mediante un proyecto MultiBranch Pipeline permitió que cada cambio subido al repositorio fuese detectado y ejecutado automáticamente, facilitando así un flujo de trabajo más profesional y automatizado.
