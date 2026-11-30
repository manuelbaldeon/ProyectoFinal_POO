PROYECTO FINAL - PROGRAMACIÓN ORIENTADA A OBJETOS 2026-2
CLÍNICA VETERINARIA PATITAS FELICES
VERSIÓN AJUSTADA A LOS EJEMPLOS DE CLASE
===============================================

ABRIR EN NETBEANS
1. Extraer el archivo ZIP en una carpeta.
2. Abrir NetBeans > File > Open Project.
3. Elegir la carpeta ProyectoPatitasFelices (contiene nbproject, src y build.xml).
4. Pulsar Run Project (F6).
   No requiere base de datos ni librerías externas.
   Recomendado JDK 8 o superior.

USUARIOS DE PRUEBA
- Administrador : admin       / admin123
- Recepcionista: recepcion   / recep123
- Veterinario  : veterinario / vet123

QUÉ SE UTILIZÓ DE LOS MATERIALES DE CLASE
- ProyHerencia01, ProyLibros y ProyViajes: extends, super, @Override,
  objetos relacionados, constructores y métodos de subclases.
- AppRegistroMatricula: arreglos de objetos con contador, búsqueda
  con for, eliminación desplazando elementos y clasificación por instanceof.
- AppAerolinea, AppFerreteria y AppMarketing: clase abstracta, interface,
  implementaciones especializadas, validaciones y cálculos.
  Se mantienen arreglos de tamaño fijo porque el proyecto los exige.
- AppFigura, AppAritmetica, AppCalculadora y AppRegistroMatricula:
  JFrame, componentes Swing, botones, eventos, menús y tablas.
- ProyVentaPasajes: cálculo de montos y descuentos en clases del modelo.
- PPT Semana 09 y 10: herencia, polimorfismo, abstract e implements.

ESTRUCTURAS PRINCIPALES
- Cada archivo Java contiene una clase de POO.
- No hay ArrayList, HashMap, Streams, lambdas, base de datos, Maven,
  frameworks ni librerías de persistencia.
- Solo se usan componentes estándar de Java Swing para JFrame, tablas y
  formularios. Para manejar fechas se utiliza Calendar de Java estándar.
- Los registros están únicamente en la memoria mientras la aplicación
  permanece abierta; al cerrar se reinician.

CÓMO DEMOSTRAR LAS FUNCIONES
1. Ingresar como recepcionista. Registrar un cliente en el menú Recepción.
2. Registrar una mascota asociada a ese cliente.
3. Programar cita: elegir mascota, veterinario, servicio y fecha/hora.
4. Cerrar sesión e ingresar como veterinario.
5. Abrir Mis atenciones, seleccionar una cita y pulsar Iniciar.
6. Registrar diagnóstico, observaciones y tratamiento.
7. Opcionalmente agregar medicamento; el stock se descontará.
8. Pulsar Finalizar, elegir Boleta o Factura e indicar descuento/RUC.
9. Revisar historial clínico y comprobante.
10. Ingresar como administrador para ver reportes y gestionar empleados,
    servicios y medicamentos.

REGLAS GENERALES
- Horario de citas: 08:00 a 20:00 (supuesto para esta implementación).
- Precio e IGV: se aplica IGV 18% al subtotal.
- Cliente frecuente: desde cinco atenciones finalizadas, 10% de descuento
  sobre servicio en las siguientes atenciones (supuesto sobre porcentaje).
- Las fórmulas de 'dosis sugerida' en Perro/Gato/Ave son SOLO EJEMPLOS
  MATEMÁTICOS FICTICIOS para demostrar @Override. No son dosis médicas.
- Las fechas se escriben AAAA-MM-DD y las horas HH:mm.
- No permite DNI de personal/cliente duplicado dentro de su registro ni usuarios repetidos.
- No permite mascota inexistente, veterinario no disponible, citas cruzadas
  ni citas fuera del horario de atención.
- No administra atención ya finalizada o cancelada.
- No permite suministrar medicamentos vencidos o sin stock.

COBERTURA DEL DOCUMENTO
RF01 Empleados CRUD por administrador; roles y validaciones.
RF02 Clientes CRUD por recepción; DNI único y campos requeridos.
RF03 Mascotas CRUD, dueño y subclases Perro/Gato/Ave.
RF04 Servicios CRUD, con precios y duración.
RF05 Programación de citas, correlativo y validaciones.
RF06 Diagnósticos, tratamientos, estados e historial por atención.
RF07 Inventario, stock, vencimiento y descuento de unidades.
RF08 Comprobante automático Boleta/Factura, subtotal, IGV y total.
RF09 Clientes frecuentes por polimorfismo en calcularDescuento().
RF10 Reportes de ingresos, servicios, veterinarios y clientes.
RF11 Autenticación y menús distintos por rol.
RF12 JFrame, JTable, botones y formularios con mensajes de validación.

ORGANIZACIÓN DEL PROYECTO (como AppRegistroMatricula)
- paquete modelo: las entidades, arreglos, validaciones y reportes.
- paquete vista: inicio de sesión, menú principal, ventanas de listas,
  registros, atención, facturación e historial.
- Cada ventana tiene su archivo .java y .form de NetBeans (24 pares).
  Abrir el archivo .java y seleccionar la pestaña Design para editar
  las etiquetas, botones, campos y tablas. Usar Source para los eventos.
- Gestión de tablas centralizada en GestionModulo, que llama al modelo.
- Los formularios de registro se abren como diálogos modales para
  no perder la selección de la tabla. Las opciones de dueño, servicio,
  veterinario y otros valores se seleccionan mediante JOptionPane.
- No se agregaron dependencias ni se modificó la lógica del modelo.

ENTREGA FINAL
Aparte del software, el PDF exige informe con UML, pruebas documentadas,
conclusiones y aporte individual de cada integrante. DiagramaClases.puml
se incluye como apoyo para preparar el UML.


CORRECCIONES DE ESTA VERSIÓN
- Validar todos los campos antes de cambiar un objeto.
- Rechazar porcentajes de promoción inválidos (incluye NaN e infinito).
- Conservar datos históricos de comprobantes y atenciones cerradas.
- Mantener rol y dueño seleccionados al editar; ocultar contraseñas y
  validar Sí/No, correo y códigos.
- UML actualizado con atributos, métodos y relaciones.
- Prueba por consola reproducible: pruebas/PruebaCorregida.java.
  Se ejecuta aparte de la GUI (no requiere JUnit ni librerías).

Para ejecutar la prueba desde una terminal con JDK, en esta carpeta:
  javac -encoding UTF-8 -d build/pruebas src/modelo/*.java pruebas/PruebaCorregida.java
  java -cp build/pruebas PruebaCorregida


PRUEBAS INDIVIDUALES EN NETBEANS
- Cada una de las 24 ventanas tiene su método main, como el ejemplo de clase.
- Seleccionar una ventana de vista y usar Run File (Shift + F6).
- Las listas y el menú individual usan un sistema de prueba separado y
  datos ficticios. Los diálogos de registro permiten escribir y capturar datos
  sin guardarlos en el sistema. Para el circuito completo, usar F6.
- El punto de entrada del proyecto continúa en vista.AppPatitasFelices.
