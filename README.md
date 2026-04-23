# spaghetti-lab — Zorro-post2-u6

Laboratorio de refactorización: de **Spaghetti Code** a un diseño limpio
aplicando el patrón **Strategy** para encapsular reglas de descuento y
el patrón **Command** para desacoplar la ejecución de pedidos.

##Evidencias

###Antes
<img width="214" height="193" alt="image" src="https://github.com/user-attachments/assets/50f6e73f-04a2-444f-9a24-cd44157c5119" />
###Despues
<img width="323" height="207" alt="image" src="https://github.com/user-attachments/assets/b4b218ce-3673-4650-b6d9-e6af5c75c09e" />


## Arquitectura
Main
└── SelectorEstrategia ← un solo punto de decisión
├── DescuentoVIP ← ConcreteStrategy 1
├── DescuentoPremium ← ConcreteStrategy 2
└── DescuentoEstandar ← ConcreteStrategy 3

ComandoProcesarPedido ← ConcreteCommand
├── Pedido ← receptor / datos
└── EstrategiaDescuento ← algoritmo inyectado

## Comparación Antes / Después

| Métrica | Spaghetti Code | Diseño Limpio |
|---|---|---|
| Niveles de anidamiento | 6 | 1–2 |
| Complejidad ciclomática | ~12 | 1–3 por clase |
| Agregar tipo de cliente | Modificar `procesarPedido` | Agregar clase + entrada al Map |
| Testear descuento VIP | Imposible sin ejecutar todo | `new DescuentoVIP().calcular(pedido)` |
| Principio OCP | Violado | Cumplido |
| Principio SRP | Violado | Cumplido |

## Requisitos

- Java 17+
- Maven 3.8+

## Ejecución

```bash
git clone https://github.com/Kevinzorro/Zorro-post2-u6.git
cd Zorro-post2-u6
mvn compile
mvn exec:java
```
