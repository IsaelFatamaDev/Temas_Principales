# 📘 Tema 10: Blockchain

## Índice
- [10.1 Fundamentos de blockchain y base de datos distribuidos](#101-fundamentos-de-blockchain)
- [10.2 Smart Contracts, Oracle, IPFS y CBDCs](#102-smart-contracts-oracle-ipfs-y-cbdcs)
- [10.3 Potencialidades del blockchain para soluciones disruptivas](#103-potencialidades-del-blockchain)
- [10.4 Herramientas para desarrollo de dApps](#104-herramientas-para-desarrollo-de-dapps)
- [10.5 Definición de Smart Contracts y sus aplicaciones](#105-definición-de-smart-contracts-y-sus-aplicaciones)

---

## 10.1 Fundamentos de blockchain

### ¿Qué es Blockchain?
**Blockchain** es una **cadena de bloques** que funciona como un libro contable digital (**ledger**), distribuido, inmutable y descentralizado, donde se registran transacciones de forma segura y transparente.

### Características principales

| Característica | Descripción |
|---|---|
| **Descentralizado** | No hay autoridad central; la red es mantenida por nodos |
| **Inmutable** | Una vez registrado un bloque, no se puede modificar |
| **Transparente** | Todos los participantes pueden ver las transacciones |
| **Distribuido** | Cada nodo tiene una copia completa del registro |
| **Seguro** | Usa criptografía para proteger los datos |
| **Sin intermediarios** | Transacciones peer-to-peer (P2P) |

### Estructura de un bloque

```
┌──────────────────────────────┐
│         Bloque N             │
├──────────────────────────────┤
│ Hash del bloque anterior     │ ←── Enlace al bloque N-1
│ Timestamp                    │
│ Nonce                        │
│ Merkle Root                  │
│ Lista de transacciones:      │
│   TX1: A → B : 0.5 BTC      │
│   TX2: C → D : 1.2 BTC      │
│ Hash de este bloque          │ ←── Se calcula con todo lo anterior
└──────────────────────────────┘
```

### ¿Cómo funciona?

1. Un usuario solicita una **transacción**
2. La transacción se transmite a la **red P2P** de nodos
3. Los nodos **validan** la transacción usando algoritmos de consenso
4. La transacción se agrupa en un **bloque**
5. El bloque se añade a la **cadena** existente
6. La transacción queda **confirmada** e inmutable

### Mecanismos de consenso

| Mecanismo | Descripción |
|---|---|
| **Proof of Work (PoW)** | Los mineros resuelven problemas criptográficos complejos. Consume mucha energía. (Bitcoin) |
| **Proof of Stake (PoS)** | Los validadores apuestan sus tokens. Menos energía. (Ethereum 2.0) |
| **Delegated Proof of Stake (DPoS)** | Los usuarios votan por un número limitado de validadores (EOS) |
| **Proof of Authority (PoA)** | Validadores preautorizados con identidad verificada (redes privadas) |

### Tipos de Blockchain

| Tipo | Descripción | Ejemplo |
|---|---|---|
| **Pública** | Abierta a todos, cualquiera puede participar | Bitcoin, Ethereum |
| **Privada** | Acceso restringido, controlada por una organización | Hyperledger Fabric |
| **Consorcio** | Controlada por un grupo de organizaciones | R3 Corda, Quorum |

### Base de datos distribuida vs Blockchain

| Aspecto | BD Distribuida tradicional | Blockchain |
|---|---|---|
| **Control** | Centralizado (un administrador) | Descentralizado (consenso) |
| **Modificación** | Los datos pueden editarse | Los datos son inmutables |
| **Confianza** | Se confía en el administrador | No se necesita confiar en nadie (trustless) |
| **Transparencia** | Limitada | Total (en blockchains públicas) |

---

## 10.2 Smart Contracts, Oracle, IPFS y CBDCs

### Smart Contracts (Contratos Inteligentes)
Programas almacenados en la blockchain que se ejecutan **automáticamente** cuando se cumplen ciertas condiciones.

```
SI condición se cumple → ENTONCES ejecutar acción automáticamente
(sin intermediarios, sin posibilidad de alteración)
```

**Ejemplo:** Seguro de vuelo
- Si el vuelo se retrasa más de 2 horas → el smart contract paga automáticamente la compensación al pasajero.

### Oracle (Oráculo)
Un **oráculo** es un servicio que proporciona **datos del mundo real** a los smart contracts (porque la blockchain no puede acceder directamente a información externa).

| Aspecto | Descripción |
|---|---|
| **Problema** | La blockchain no tiene acceso a datos externos (precio del dólar, clima, resultados deportivos) |
| **Solución** | Los oráculos actúan como puentes entre el mundo real y la blockchain |
| **Ejemplo** | Chainlink (oracle descentralizado) |
| **Tipos** | De entrada (datos externos → blockchain), De salida (blockchain → mundo externo) |

```
Mundo Real → Oráculo → Smart Contract (Blockchain)
(API de precios)  (Chainlink)  (Ejecuta lógica)
```

### IPFS (InterPlanetary File System)
Sistema de archivos **distribuido y descentralizado** para almacenar y compartir archivos.

| Aspecto | Descripción |
|---|---|
| **¿Qué es?** | Protocolo P2P para almacenamiento de archivos |
| **Diferencia con HTTP** | IPFS busca por contenido (hash), no por ubicación (URL) |
| **Ventaja** | Los archivos se distribuyen entre nodos, resistente a censura |
| **Uso con Blockchain** | Almacenar archivos grandes (imágenes, documentos) fuera de la blockchain, guardando solo el hash en la cadena |

### CBDCs (Central Bank Digital Currencies)
**Monedas Digitales de Bancos Centrales**: versiones digitales de las monedas fiduciarias emitidas por bancos centrales.

| Aspecto | Descripción |
|---|---|
| **¿Qué es?** | Moneda digital emitida y respaldada por un banco central |
| **vs Crypto** | CBDCs son centralizadas; criptomonedas son descentralizadas |
| **Ejemplos** | Yuan Digital (China), Sand Dollar (Bahamas), e-Naira (Nigeria) |
| **Beneficios** | Inclusión financiera, reducir costos de transacción, combatir el lavado de dinero |
| **Tecnología** | Pueden o no usar blockchain (depende del diseño) |

---

## 10.3 Potencialidades del blockchain

### Casos de uso disruptivos

| Industria | Aplicación | Beneficio |
|---|---|---|
| **Finanzas** | Pagos transfronterizos, DeFi (finanzas descentralizadas) | Eliminar intermediarios, reducir costos |
| **Supply Chain** | Trazabilidad de productos (del origen al consumidor) | Transparencia, autenticidad |
| **Salud** | Historiales médicos en blockchain | Interoperabilidad, privacidad del paciente |
| **Identidad** | Identidad digital auto-soberana (SSI) | El usuario controla su identidad |
| **Votación** | Sistemas de voto electrónico | Transparencia, inmutabilidad |
| **Propiedad intelectual** | Registro de derechos de autor, NFTs | Prueba de propiedad inalterable |
| **Gobierno** | Registros públicos, certificaciones | Reducir corrupción |
| **Seguros** | Claims automatizados con smart contracts | Eficiencia, eliminar fraude |
| **Inmobiliaria** | Registro y transferencia de propiedades | Sin intermediarios, más rápido |
| **Gaming** | NFTs, economías in-game | Propiedad real de activos digitales |

### DeFi (Finanzas Descentralizadas)
- **Préstamos** sin banco (Aave, Compound)
- **Intercambio** sin exchange centralizado (Uniswap, SushiSwap)
- **Stablecoins** vinculadas al dólar (USDT, USDC, DAI)
- **Yield Farming:** Ganar intereses por proveer liquidez

### NFTs (Non-Fungible Tokens)
- Tokens **únicos** que representan propiedad digital
- Arte, música, coleccionables, activos de juegos
- Estándar ERC-721 en Ethereum

---

## 10.4 Herramientas para desarrollo de dApps

### ¿Qué es una dApp?
**Aplicación Descentralizada (dApp):** aplicación cuyo backend corre en una blockchain (smart contracts) en lugar de servidores centralizados.

### Truffle Suite

| Herramienta | Descripción |
|---|---|
| **Truffle** | Framework de desarrollo para Ethereum: compilar, desplegar y testear smart contracts |
| **Ganache** | Blockchain local para desarrollo y testing (simula red Ethereum) |
| **Drizzle** | Librería front-end para conectar la UI con smart contracts |

### Ganache
- Crea una blockchain **local de pruebas** con cuentas prefundadas
- Interfaz gráfica para ver bloques, transacciones y cuentas
- Ideal para desarrollo sin gastar ETH real

### Solidity
**Solidity** es el lenguaje de programación para escribir **smart contracts** en Ethereum.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract HolaMundo {
    string public mensaje;

    constructor() {
        mensaje = "Hola Blockchain!";
    }

    function setMensaje(string memory _nuevoMensaje) public {
        mensaje = _nuevoMensaje;
    }

    function getMensaje() public view returns (string memory) {
        return mensaje;
    }
}
```

#### Conceptos de Solidity

| Concepto | Descripción |
|---|---|
| `pragma` | Versión del compilador |
| `contract` | Similar a una clase en POO |
| `public/private` | Visibilidad de funciones/variables |
| `view` | Función que solo lee datos (no modifica estado) |
| `payable` | Función que puede recibir ETH |
| `msg.sender` | Dirección del que llama la función |
| `msg.value` | Cantidad de ETH enviado |
| `mapping` | Estructura de datos clave-valor |
| `event` | Emitir logs que el frontend puede escuchar |
| `modifier` | Precondición reutilizable para funciones |

### Otras herramientas

| Herramienta | Descripción |
|---|---|
| **Hardhat** | Alternativa a Truffle, más moderno |
| **Remix IDE** | IDE online para Solidity (remix.ethereum.org) |
| **MetaMask** | Wallet de navegador para interactuar con dApps |
| **Web3.js / Ethers.js** | Librerías JavaScript para conectarse a Ethereum |
| **OpenZeppelin** | Contratos seguros y auditados (tokens ERC-20, ERC-721) |

---

## 10.5 Definición de Smart Contracts y sus aplicaciones

### Características de los Smart Contracts

| Característica | Descripción |
|---|---|
| **Autoejecutables** | Se ejecutan automáticamente cuando se cumple la condición |
| **Inmutables** | Una vez desplegados, no se pueden modificar |
| **Transparentes** | El código es público y verificable |
| **Sin intermediarios** | No necesita tercero de confianza |
| **Deterministas** | Mismo input = mismo resultado siempre |

### Estándares de tokens en Ethereum

| Estándar | Tipo | Descripción | Ejemplo |
|---|---|---|---|
| **ERC-20** | Fungible | Token intercambiable (como dinero) | USDT, LINK, UNI |
| **ERC-721** | No Fungible (NFT) | Token único | CryptoKitties, arte digital |
| **ERC-1155** | Multi-token | Combina fungibles y no fungibles | Items de juegos |

### Ejemplo de contrato ERC-20 simplificado

```solidity
contract MiToken {
    mapping(address => uint256) public balances;
    uint256 public totalSupply;
    string public name = "MiToken";
    string public symbol = "MTK";

    constructor(uint256 _initialSupply) {
        totalSupply = _initialSupply;
        balances[msg.sender] = _initialSupply;
    }

    function transfer(address _to, uint256 _amount) public {
        require(balances[msg.sender] >= _amount, "Saldo insuficiente");
        balances[msg.sender] -= _amount;
        balances[_to] += _amount;
    }
}
```

### Aplicaciones reales de Smart Contracts

| Aplicación | Descripción |
|---|---|
| **DeFi** | Préstamos, exchanges, staking automatizados |
| **Seguros** | Pago automático de compensaciones |
| **Supply Chain** | Pagos al proveedor cuando la mercancía llega |
| **Inmobiliaria** | Transferencia automática de propiedad al pagar |
| **Gobierno** | Licitaciones transparentes y automatizadas |
| **Salud** | Compartir datos médicos con permisos controlados |

---

## 📝 Preguntas frecuentes de examen

1. **¿Qué es Blockchain?** → Cadena de bloques distribuida, inmutable y descentralizada.
2. **¿Qué es un Smart Contract?** → Programa autoejecutable en blockchain que se activa al cumplir condiciones.
3. **¿Qué es un Oráculo?** → Servicio que lleva datos del mundo real a la blockchain.
4. **¿Qué es IPFS?** → Sistema de archivos distribuido P2P.
5. **¿Qué es una CBDC?** → Moneda digital emitida por un banco central.
6. **¿Qué es Solidity?** → Lenguaje de programación para smart contracts en Ethereum.
7. **¿Qué es Ganache?** → Blockchain local de pruebas para desarrollo.
8. **¿Qué es un NFT?** → Token no fungible (único) que representa propiedad digital (ERC-721).
9. **¿Cuál es la diferencia entre PoW y PoS?** → PoW: minería con poder computacional; PoS: validación con tokens apostados.
