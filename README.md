# Principios SOLID con ejemplos simples usando clases de autos

SOLID es un conjunto de cinco principios de diseño orientado a objetos cuyo objetivo es crear software mantenible, extensible, testeable y desacoplado.

## S — Principio de Responsabilidad Única
Una clase debe tener una sola responsabilidad.

**Ejemplo:**  
Auto representa el vehículo.  
AutoRepository guarda autos en base de datos.  
ServicioMantenimiento calcula mantenimiento.  
Cada clase tiene una única razón de cambio.

---

## O — Principio Abierto/Cerrado
El sistema debe permitir agregar comportamiento sin modificar código existente.

**Ejemplo:**  
Una interfaz CalculadorImpuestoAuto.  
Clases como ImpuestoAutoElectrico e ImpuestoAutoGasolina implementan esa interfaz.  
Si aparece un auto híbrido, se crea otra clase sin modificar las existentes.

---

## L — Principio de Sustitución de Liskov
Las subclases deben poder usarse en lugar de su clase base sin romper el comportamiento.

**Ejemplo:**  
Clase base Auto con método encender().  
Subclases AutoElectrico y AutoGasolina implementan encender() correctamente.  
Cualquier método que reciba un Auto debe funcionar con ambos tipos.

---

## I — Principio de Segregación de Interfaces
Las clases no deben depender de métodos que no usan.

**Ejemplo:**  

**Interfaces:**
- Conducible → método conducir()  
- Recargable → método recargar()  
- Repostable → método cargarCombustible()  

Un auto eléctrico implementa Conducible y Recargable.  
Un auto a gasolina implementa Conducible y Repostable.

---

## D — Principio de Inversión de Dependencias
Las clases deben depender de abstracciones, no de implementaciones concretas.

**Ejemplo:**  
Clase ServicioViaje depende de la interfaz Motor.  
Implementaciones: MotorElectrico, MotorGasolina.  
El servicio puede funcionar con cualquier tipo de motor sin cambiar su código.

---

## Resumen breve
- **Responsabilidad única:** cada clase hace una sola cosa.  
- **Abierto/cerrado:** agregar sin modificar.  
- **Sustitución:** las subclases no rompen comportamiento.  
- **Segregación:** interfaces pequeñas y específicas.  
- **Inversión:** depender de interfaces, no de clases concretas.
