# Organização de Pacotes

Principais abordagens:

## 1. **Organização por Camadas (Layered Architecture)**

A forma mais tradicional e amplamente utilizada:

```
com.empresa.projeto
├── controller
├── service
├── repository
├── model (ou domain)
├── dto
├── config
└── exception
```

**Vantagens**: Simples, fácil de entender inicialmente
**Desvantagens**: Dificulta identificar funcionalidades de negócio, espalha código relacionado

## 2. **Organização por Features/Módulos (Package by Feature)** ⭐ **Recomendado**

Agrupa código por funcionalidade de negócio:

```
com.empresa.projeto
├── usuario
│   ├── Usuario.java
│   ├── UsuarioController.java
│   ├── UsuarioService.java
│   ├── UsuarioRepository.java
│   └── dto
├── pedido
│   ├── Pedido.java
│   ├── PedidoController.java
│   ├── PedidoService.java
│   ├── PedidoRepository.java
│   └── dto
└── pagamento
    ├── Pagamento.java
    ├── PagamentoService.java
    └── dto
```

**Vantagens**: 
- Alta coesão e baixo acoplamento
- Facilita entender o domínio do negócio
- Melhor para trabalho em equipe (menos conflitos)
- Alinha-se com DDD (Domain-Driven Design)

## 3. **Organização com DDD (Domain-Driven Design)**

Para projetos mais complexos:

```
com.empresa.projeto
├── domain
│   ├── usuario
│   │   ├── Usuario.java (entidade)
│   │   ├── UsuarioRepository.java (interface)
│   │   └── UsuarioService.java (serviço de domínio)
│   ├── pedido
│   │   ├── Pedido.java
│   │   ├── ItemPedido.java (value object)
│   │   └── PedidoRepository.java
│   └── shared (conceitos compartilhados)
├── application
│   ├── usuario
│   │   └── CriarUsuarioUseCase.java
│   └── pedido
│       └── ProcessarPedidoUseCase.java
├── infrastructure
│   ├── persistence
│   │   ├── UsuarioRepositoryImpl.java
│   │   └── PedidoRepositoryImpl.java
│   └── messaging
└── interfaces (ou presentation)
    ├── rest
    │   ├── UsuarioController.java
    │   └── PedidoController.java
    └── dto
```

## **Relação com BDD (Behavior-Driven Development)**

A organização por features/módulos facilita muito o BDD:

```
src/main/java/com/empresa/projeto
└── pedido
    ├── RealizarPedido.java
    ├── CancelarPedido.java
    └── ConsultarStatusPedido.java

src/test/java/com/empresa/projeto/pedido
└── RealizarPedidoTest.java (ou RealizarPedidoSteps.java para Cucumber)
```

Os testes BDD ficam próximos ao código que testam, e os nomes dos pacotes refletem as **features** do sistema, alinhando-se naturalmente com os arquivos `.feature` do Cucumber:

```gherkin
# pedido.feature
Feature: Realizar Pedido
  Scenario: Cliente realiza pedido com sucesso
    Given que o cliente está autenticado
    When ele adiciona produtos ao carrinho
    Then o pedido é criado com sucesso
```

## **Melhorando a Semântica - Exemplo Prático**

Exemplo comparativo:

### ❌ **Organização Pobre (por camadas)**
```
controller/
  UserController.java
  OrderController.java
service/
  UserService.java
  OrderService.java
```
*Problema: Difícil saber o que o sistema faz*

### ✅ **Organização Rica (por domínio/feature)**
```
gestao-usuarios/
  criar/
    CriarUsuario.java
    CriarUsuarioRequest.java
  autenticar/
    AutenticarUsuario.java
  recuperar-senha/
    RecuperarSenha.java
    
vendas/
  realizar-pedido/
    RealizarPedido.java
    ValidadorPedido.java
  cancelar-pedido/
    CancelarPedido.java
  calcular-frete/
    CalculadoraFrete.java
```

## **Resumo das Boas Práticas**

1. **Prefira "Package by Feature" ao invés de "Package by Layer"**
2. **Use nomes que reflitam a Linguagem Ubíqua do negócio** (DDD)
3. **Mantenha alta coesão**: tudo relacionado junto
4. **Use subpacotes quando um módulo crescer demais**
5. **Separe código compartilhado em um pacote "shared" ou "common"**
6. **Alinhe a estrutura com seus casos de uso/user stories/features**

Essa abordagem torna o código **auto-documentado** - qualquer desenvolvedor consegue entender o que o sistema faz apenas olhando a estrutura de pacotes.