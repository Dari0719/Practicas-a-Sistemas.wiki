#  Diagrama de Clases - Proyecto AllTen

Este diagrama UML representa la arquitectura del sistema **AllTen**, mostrando las clases, atributos, métodos y relaciones entre los paquetes **controller**, **model** y **database**.

---

##  Diagrama UML

![Diagrama UML del sistema AllTen](docs/Diagramas/Diagrama de clase allten.png)


---

##  Tabla Resumen de Responsabilidades

| **Clase**            | **Responsabilidad Principal** |
|-----------------------|-------------------------------|
| **ControladorJuego**  | Coordina inicio, respuestas y ranking del juego |
| **SesionJuego**       | Administra rondas, jugador y estado de la sesión |
| **Ronda**             | Representa un intento con objetivo y validación |
| **Jugador**           | Identifica al jugador mediante apodo |
| **GeneradorNumeros**  | Genera números para los objetivos |
| **ValidadorExpression** | Valida expresiones matemáticas y resultados |
| **ResultadoValidacion** | Enum de resultados posibles de validación |
| **EstadoJuego**       | Enum de estados de la sesión de juego |
| **RankingDAO**        | Persiste resultados y consulta ranking |
| **JugadorDAO**        | Persiste y busca jugadores |
| **ConexionBaseDatos** | Gestiona conexión con la base de datos |

---

##  Visión General

El sistema **AllTen** gestiona:
- La **lógica del juego** mediante `ControladorJuego` y `SesionJuego`.  
- La **validación de expresiones** con `ValidadorExpression`.  
- La **persistencia de datos** a través de `JugadorDAO`, `RankingDAO` y `ConexionBaseDatos`.  
- La **experiencia del jugador** con rondas, rankings y estados de juego.  

Este diseño asegura separación en capas (**MVC**), claridad en responsabilidades y soporte para futuras extensiones.
