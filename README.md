# 4 octubre - Sesion actividad INICIAL
PAR: Aldo Navarro

## Herramientas
- Google Colab (colaboración en tiempo real)
- Visual Studio Code (para programar)

## POO (Programación Orientada a Objetos)
### Clases
Plantilla para la creación de objetos
#### Partes
- Atributos: Variables dentro del objeto (guardan info)
- Métodos: Funciones para simular acciones o comportamientos del objeto
- Constructor: ``__init__`` inicializa todos los atributos de la clase cuando se crea un objeto

### Objeto (Instancia)

![alt text](image.png)



## Revisión del proyecto (MUGUI)
Falta de estructura
Falta de APIS


### Posibles estructuras para el proyecto
- Monolítica: Todo en un paquete
- MVVM (Model-View-ViewModel)/capas

![alt text](image-1.png)

- Microservicios: Servicios independientes que se comunican si un servicio cae, los otros continuan en pie 




# 6 octubre - Sesion repaso sustentación Examen
Repo del parcial https://github.com/jolayac/Parcial

- No es PO: no se crean objetos (corrección)
- La estructura está bien


## Mugui
- Estructura seleccionada: MVVM
- Manejar usuarios (database) con archivo .txt



# 11 octubre - Sesión repaso POO 2
## Abstracción
Hacer todo parecer más simple desde su uso (como ocultar su proceso interno)

## Herencia 
``class Subclase (Superclase)`` Las clase padre es un argumento al que va a estar relacionado la subclase 

Super clases independientes con sus subclases dependientes
- Las subclases pueden heredar atributos y métodos de las superclases

![alt text](image-2.png)
## Polimorfismo
Definir algo en la superclase que las subclases pueden utilizar. 

Las subclases pueden modificar lo que reciben desde la superclase

![alt text](image-3.png)
## Modificadores de acceso
Sin proteger: atributo = contenido
Protegido: _atributo = contenido
Privado: __atributo = contenido

![alt text](image-4.png)



# 10 noviembre - Sesión repaso Examen 2 (tkinker)
## kinter (tk)
Librería de python para interfaz de un programa (app)


### Ventana principal
``tk.Tk()
``
### Label
mensaje
``tk.Label(ventana, text="Hola")
``
### Button
``tk.Button(ventana, text="Click", command=func)
``
### Entry
``tk.Entry(ventana)
``
### Text
``tk.Text(ventana, height=10)
``
### Checkbutton
``tk.Checkbutton(ventana, text="Opción", variable=var)
``


# 22 noviembre - Sesion Computacion paralela

## Hilos (librería threading)
Para hacer las tareas más rápido.  
Un hilo es un proceso separado  
Varios hilos pueden ejecutarse a la vez

El proceso prnciparl no se especifica, los demás sí:

``hilo = threading.Thread(target=MiTarea)``

![alt text](image-5.png)

### lock
Es como un seguro para que los hilos hagan fila y no se ejecuten a la vez

        lock = threading.Lock()

        with lock:
            tarea_que_hará_cada_hilo



# 28 noviembre - Sesion Sockets
## Sockets
Comunicación entre ``cliente`` y ``servidor`` 

- Servidor: escucha conexiones (pasivo)

- Cliente: inicia la conexión (activo)

Necesita de un ``Puerto`` y de una ``dirección IP``

En python, se usa la librería ``socket``

El Servidor crea un espacio al que el cliente se conecta

![alt text](image-6.png)

### Protocolos

#### TCP
conexión confiable, orientado a flujo (el más usado)
#### UDP
sin conexión, datagramas (más rápido, sin garantía)
