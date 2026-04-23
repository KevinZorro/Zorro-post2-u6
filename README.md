# spaghetti-lab — Zorro-post2-u6

Laboratorio de refactorización: de **Spaghetti Code** a un diseño limpio
aplicando el patrón **Strategy** para encapsular reglas de descuento y
el patrón **Command** para desacoplar la ejecución de pedidos.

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