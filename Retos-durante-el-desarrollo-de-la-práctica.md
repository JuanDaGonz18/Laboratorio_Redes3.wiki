Durante la implementación del proyecto se enfrentaron varios desafíos técnicos y de diseño, los cuales fueron abordados y resueltos de forma progresiva. A continuación, se detallan los principales retos encontrados y cómo se superaron:

### 🔸 1. Configuración y operación de DHCPv6
- **Problema:** Inicialmente los PCs no obtenían direcciones IPv6 y aparecía el mensaje "DHCP failed – APIPA is being used".
- **Solución:** Se revisaron las configuraciones de `ipv6 nd managed-config-flag` y los `pools dhcp` en el router. Además, se corrigieron errores en las VLAN y se verificó el tráfico en modo simulación.

### 🔸 2. Falta de conectividad entre VLANs y sedes
- **Problema:** Los PCs no podían comunicarse entre VLANs ni entre ciudades.
- **Solución:** Se identificó que los enlaces troncales no estaban permitiendo todas las VLAN necesarias. Se configuraron correctamente los `allowed vlan` y se aplicaron subinterfaces en el router con `dot1Q`.

### 🔸 3. Direccionamiento inconsistente o ausente
- **Problema:** Algunos equipos no tenían dirección asignada o estaban mal configuradas.
- **Solución:** Se normalizó el direccionamiento IPv6 jerárquico con subredes `/64` y se organizó según cada zona, evitando prefijos reservados como `2001:DB8::`.

### 🔸 4. Configuración de ACLs en IPv6
- **Problema:** Las listas de acceso no filtraban correctamente el tráfico.
- **Solución:** Se ajustaron las ACLs con precisión, especificando correctamente las fuentes, destinos y puertos. Se probó cada regla usando ping y navegador para validar comportamiento.

### 🔸 5. Interacción entre dispositivos IoT y la App
- **Problema:** Inicialmente el Beacon IoT no interactuaba con el Tracker App ni con el servidor.
- **Solución:** Se verificó la conectividad y se asignaron direcciones manuales IPv6 en los nodos de rastreo para asegurar comunicación.

### 🔸 6. Complejidad del diseño multisede
- **Problema:** La topología incluía múltiples zonas y protocolos (OSPFv3 y EIGRP), lo cual generó conflictos de configuración y rutas estáticas incorrectas.
- **Solución:** Se rediseñó la topología central, se limpió el archivo `.pkt` y se consolidaron protocolos según cada zona (EIGRP en ISP, OSPFv3 en extremos).

---

### ✅ Lecciones aprendidas:
- La planificación detallada del direccionamiento y las VLANs **es fundamental**.
- **El modo simulación de Packet Tracer** es una herramienta clave para identificar errores.
- Las **ACLs deben probarse y afinarse paso a paso**.
- Usar solo IPv6 requiere atención a detalles que normalmente se ignoran en IPv4, como el uso correcto de flags ND o el estado de los enlaces.

> Estos retos fortalecieron el aprendizaje del grupo en áreas como diseño de redes, resolución de problemas, enrutamiento dinámico, y administración de servicios IPv6.