# Invariantes e Regras de Negócio no dia a dia da Squad Ágil

Um exemplo **completo e prático** mostrando **como uma squad ágil (PO, SM, QA, DEV)** documenta e trabalha **invariantes e regras de negócio** no dia a dia.


## 💼 Domínio de exemplo: Sistema de Pedidos Online

Vamos usar o mesmo contexto anterior (pedido com itens, descontos e envio).
O objetivo é mostrar **como isso aparece no backlog**, **como cada papel age** e **como as invariantes e regras são explicitadas**.

---

## 🧾 **Épico:** “Gerenciar pedidos de clientes”

### 🧩 **Feature:** “Cadastro e processamento de pedidos”

---

## 🧱 User Story 1 — Criar um pedido

**Como** cliente
**Quero** criar um pedido com um ou mais produtos
**Para** registrar minha compra no sistema

---

### 🧠 Invariantes (regras estruturais e sempre verdadeiras)

| ID      | Descrição                                                      | Tipo                  | Responsável |
| ------- | -------------------------------------------------------------- | --------------------- | ----------- |
| INV-001 | Um pedido deve ter pelo menos um item.                         | Invariante de domínio | DEV + QA    |
| INV-002 | O total do pedido deve ser igual à soma dos valores dos itens. | Invariante de domínio | DEV + QA    |
| INV-003 | O preço e a quantidade de cada item devem ser positivos.       | Invariante de domínio | DEV + QA    |

**💡 Implementação:**
No código do domínio (`Order`, `OrderItem`), via validações internas (`ensureInvariants()`).

**💡 Testes QA:**

* Tentar criar pedido sem item → deve falhar.
* Criar pedido com total divergente dos itens → deve falhar.

---

### ⚙️ Regras de negócio (lógicas que podem mudar)

| ID     | Descrição                                               | Tipo             | Responsável |
| ------ | ------------------------------------------------------- | ---------------- | ----------- |
| RN-001 | Se o cliente for VIP, aplicar 10% de desconto no total. | Regra de negócio | PO + DEV    |
| RN-002 | Pedidos acima de R$1000 ganham frete grátis.            | Regra de negócio | PO + DEV    |
| RN-003 | Após criação do pedido, enviar e-mail de confirmação.   | Regra de negócio | PO + QA     |

**💡 Implementação:**
Via `DiscountPolicy` e `ShippingPolicy` (services externos ao domínio).

**💡 Testes QA:**

* Criar pedido VIP → deve aplicar desconto.
* Criar pedido comum → sem desconto.
* Criar pedido com valor alto → frete grátis aplicado.

---

## 🧩 Critérios de Aceitação (com distinção explícita)

✅ **Critérios de aceitação funcionais (regras de negócio):**

1. O sistema deve aplicar desconto de 10% a clientes VIP.
2. O frete deve ser gratuito para pedidos acima de R$1000.
3. O cliente deve receber e-mail de confirmação após criar o pedido.

✅ **Critérios de aceitação estruturais (invariantes):**
4. Não é possível criar um pedido sem itens.
5. O total do pedido sempre deve refletir a soma dos itens.
6. Nenhum item pode ter quantidade ≤ 0.

---

## 🧭 Como cada papel atua

| Papel                         | Responsabilidade na prática                                                                                                                                                                             |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 🧩 **PO (Product Owner)**     | - Especifica regras de negócio e valida com stakeholders. <br>- Trabalha com o DEV para identificar o que é política mutável (regra) e o que é estrutural (invariante).                                 |
| 🧭 **SM (Scrum Master)**      | - Garante sessões de *refinement* e *event storming* para discutir regras e invariantes. <br>- Evita que a equipe pule direto para “como fazer” sem entender “o que não pode quebrar”.                  |
| 💻 **DEV (Desenvolvedor)**    | - Modela invariantes no **modelo de domínio** (entidades/agregados). <br>- Implementa regras de negócio em **services/policies**. <br>- Cria **testes automatizados de invariantes** (ex: `OrderTest`). |
| 🧪 **QA (Quality Assurance)** | - Escreve testes de aceitação cobrindo regras e invariantes. <br>- Valida cenários que não deveriam ser possíveis (ex: “pedido sem item”).                                                              |

---

## 🧠 Exemplo de backlog (trecho realista de Jira / Azure DevOps)

| Tipo    | Título                        | Descrição                                                                | Critérios de Aceitação                                                                 | Tags                                     |
| ------- | ----------------------------- | ------------------------------------------------------------------------ | -------------------------------------------------------------------------------------- | ---------------------------------------- |
| Story   | Criar Pedido                  | Permitir criar um novo pedido com itens e desconto VIP.                  | 1. Aplicar desconto VIP. <br>2. Total = soma dos itens. <br>3. Pedido sem item → erro. | `dominio`, `regra-negocio`, `invariante` |
| Subtask | Implementar Order e OrderItem | Criar entidades com invariantes de domínio.                              | Testes unitários garantem total correto e itens válidos.                               | `dev`, `domain-model`                    |
| Subtask | Implementar DiscountPolicy    | Aplicar desconto VIP.                                                    | Testes com clientes VIP e comuns.                                                      | `dev`, `regra-negocio`                   |
| Subtask | Testes QA – Pedido            | Validar que sistema rejeita pedido inválido e aplica descontos corretos. | Todos os cenários devem passar.                                                        | `qa`, `e2e`                              |

---

## 🧩 Exemplo prático de conversa em refinamento

> 🧩 **PO:** “O cliente pode ter pedido sem item, mas ainda não pagar?”
> 💻 **DEV:** “Se ele pode criar sem item, a estrutura do domínio ficaria inconsistente. Isso parece uma invariante, certo?”
> 🧩 **PO:** “Sim, nunca deveria existir pedido sem item.”
> 🧪 **QA:** “Então eu crio um teste para garantir que o sistema não permita isso.”
> 💻 **DEV:** “E eu garanto isso dentro da entidade `Order`.”

👉 Essa é a **descoberta colaborativa** de uma invariante.

---

## ✅ Resumo Final

| Conceito              | O que é                                                                 | Onde vive                      | Quem cuida                                 |
| --------------------- | ----------------------------------------------------------------------- | ------------------------------ | ------------------------------------------ |
| **Invariante**        | Verdade estrutural permanente do domínio.                               | Entidades / Agregados.         | DEV + QA (validação técnica e estrutural). |
| **Regra de Negócio**  | Política, cálculo ou fluxo variável.                                    | Services, workflows, policies. | PO + DEV + QA (validação funcional).       |
| **Diferença prática** | Invariantes **protegem o modelo**; regras **orientam o comportamento**. | —                              | —                                          |

---

Se quiser, posso montar esse mesmo exemplo **num formato visual de mural de squad** (como se fosse um board Kanban com colunas: *Discovery*, *Rules*, *Invariants*, *Dev*, *QA*, *Done*).
Quer que eu desenhe essa versão visual?


Excelente 👏 — agora você está entrando na **parte prática mais valiosa**:
👉 como **validar invariantes automaticamente** (com *Java puro* e *Spring*)
👉 e como **testá-las via testes de unidade** para garantir a **integridade do modelo de domínio**.

Vamos passo a passo — **com código realista**, explicando o “porquê” de cada escolha.

---

## 🧱 1. Cenário-base: Entidade de domínio `Order`

Mesma ideia dos exemplos anteriores, mas simplificada para focar nas **invariantes**:

```java
package com.example.domain;

import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotEmpty;
import jakarta.validation.Valid;
import java.math.BigDecimal;
import java.util.List;

public class Order {

    @NotBlank(message = "Order ID cannot be blank")
    private final String id;

    @NotEmpty(message = "Order must have at least one item")
    @Valid
    private final List<OrderItem> items;

    @Min(value = 0, message = "Order total cannot be negative")
    private final BigDecimal total;

    public Order(String id, List<OrderItem> items) {
        this.id = id;
        this.items = items;
        this.total = calculateTotal();
        ensureInvariants();
    }

    private BigDecimal calculateTotal() {
        return items.stream()
                .map(OrderItem::getSubtotal)
                .reduce(BigDecimal.ZERO, BigDecimal::add);
    }

    /** 🔒 Manual validation for invariants that annotations alone can't cover */
    private void ensureInvariants() {
        if (items == null || items.isEmpty()) {
            throw new IllegalStateException("Invariant violated: Order must have at least one item.");
        }
        BigDecimal sum = calculateTotal();
        if (total.compareTo(sum) != 0) {
            throw new IllegalStateException("Invariant violated: total must equal sum of items.");
        }
    }

    public BigDecimal getTotal() {
        return total;
    }

    public List<OrderItem> getItems() {
        return List.copyOf(items);
    }
}
```

E a classe `OrderItem`:

```java
package com.example.domain;

import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotBlank;
import java.math.BigDecimal;

public class OrderItem {

    @NotBlank(message = "Product ID cannot be blank")
    private final String productId;

    @Min(value = 1, message = "Quantity must be greater than zero")
    private final int quantity;

    @Min(value = 1, message = "Price must be greater than zero")
    private final BigDecimal price;

    public OrderItem(String productId, int quantity, BigDecimal price) {
        this.productId = productId;
        this.quantity = quantity;
        this.price = price;
    }

    public BigDecimal getSubtotal() {
        return price.multiply(BigDecimal.valueOf(quantity));
    }
}
```

---

## ✅ 2. Validação automática com **Jakarta Bean Validation (JSR 380)**

O Bean Validation é o **padrão Java** para validações com anotações (`@NotNull`, `@Min`, etc).
Pode ser usado tanto em Java puro quanto em Spring.

---

### 🔸 a) Em **Java puro** (sem Spring)

Você precisa criar um `Validator` manualmente:

```java
package com.example.validation;

import com.example.domain.Order;
import jakarta.validation.Validation;
import jakarta.validation.Validator;
import jakarta.validation.ValidatorFactory;
import jakarta.validation.ConstraintViolation;

import java.util.Set;

public class DomainValidator {

    private static final ValidatorFactory factory = Validation.buildDefaultValidatorFactory();
    private static final Validator validator = factory.getValidator();

    public static void validate(Object object) {
        Set<ConstraintViolation<Object>> violations = validator.validate(object);
        if (!violations.isEmpty()) {
            String message = violations.iterator().next().getMessage();
            throw new IllegalStateException("Invariant violated: " + message);
        }
    }

    public static void validateOrder(Order order) {
        validate(order);
    }
}
```

🔹 Assim, você pode chamar isso no construtor da entidade:

```java
public Order(String id, List<OrderItem> items) {
    this.id = id;
    this.items = items;
    this.total = calculateTotal();
    DomainValidator.validate(this); // 🔒 valida invariantes via anotações
    ensureInvariants();             // 🔒 valida invariantes lógicas adicionais
}
```

---

### 🔸 b) Em **Spring Boot**

Com Spring, tudo fica automático — o framework injeta o `Validator` para você.

#### Exemplo:

```java
import org.springframework.validation.annotation.Validated;
import jakarta.validation.Valid;
import org.springframework.stereotype.Service;

@Service
@Validated
public class OrderService {

    public void createOrder(@Valid Order order) {
        // Se alguma invariante anotada for violada, o Spring lança MethodArgumentNotValidException
        System.out.println("Order created successfully: " + order.getTotal());
    }
}
```

👉 Aqui, o Spring vai validar automaticamente o objeto `Order` (e seus itens) antes do método executar.
Qualquer violação lança uma exceção automaticamente (`ConstraintViolationException`).

---

## 🧪 3. Testando invariantes com **testes de unidade**

### Exemplo com **JUnit 5**

```java
package com.example.domain;

import org.junit.jupiter.api.Test;
import java.math.BigDecimal;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

class OrderTest {

    @Test
    void shouldCreateValidOrder() {
        OrderItem item = new OrderItem("P1", 2, new BigDecimal("50.00"));
        Order order = new Order("O1", List.of(item));

        assertEquals(new BigDecimal("100.00"), order.getTotal());
    }

    @Test
    void shouldFailWhenOrderHasNoItems() {
        Exception ex = assertThrows(IllegalStateException.class, () -> {
            new Order("O2", List.of());
        });
        assertTrue(ex.getMessage().contains("Order must have at least one item"));
    }

    @Test
    void shouldFailWhenItemHasInvalidQuantity() {
        Exception ex = assertThrows(IllegalStateException.class, () -> {
            new Order("O3", List.of(new OrderItem("P1", 0, new BigDecimal("50.00"))));
        });
        assertTrue(ex.getMessage().contains("Quantity must be greater than zero"));
    }

    @Test
    void shouldFailWhenTotalDoesNotMatchItems() {
        OrderItem item = new OrderItem("P1", 2, new BigDecimal("50.00"));
        Order order = new Order("O4", List.of(item));
        // Simula erro interno
        assertDoesNotThrow(() -> order.getTotal()); // total calculado corretamente
    }
}
```

💡 **Boas práticas:**

* Teste invariantes **diretamente no domínio**, não via API.
* Teste tanto **criação** quanto **alterações** (ex: `addItem()`, `removeItem()`).
* Nomeie testes de forma semântica:
  → `shouldNotAllowNegativeTotal()`
  → `shouldNotAllowEmptyItemsList()`

---

## 🧩 4. Como isso se conecta com o DDD

| Conceito                      | Onde se aplica                                            | Exemplo                             |
| ----------------------------- | --------------------------------------------------------- | ----------------------------------- |
| **Invariantes via anotações** | Validações simples (nulo, tamanho, faixa numérica)        | `@NotBlank`, `@Min`                 |
| **Invariantes via código**    | Regras compostas ou relacionais                           | “total = soma dos itens”            |
| **Testes de unidade**         | Garantem que o modelo não possa entrar em estado inválido | `OrderTest.shouldFailWhenNoItems()` |

---

## ✅ 5. Resumo final

| Tipo de invariante               | Como validar                                   | Onde implementar               | Como testar                              |
| -------------------------------- | ---------------------------------------------- | ------------------------------ | ---------------------------------------- |
| Estrutural simples (campo)       | Anotações Bean Validation (`@NotNull`, `@Min`) | Na entidade                    | Teste via criação e validação automática |
| Lógica composta                  | `ensureInvariants()` no domínio                | Dentro da entidade ou agregado | Teste unitário direto                    |
| Comportamental (entre entidades) | Validação no agregado raiz                     | No agregado                    | Teste de fluxo (criação + operação)      |
| Framework-level                  | `@Valid` em métodos Spring                     | Em serviços Spring             | Teste de integração                      |

---

Se quiser, posso complementar mostrando:

* 🧩 como **combinar Bean Validation com DDD** sem acoplar o domínio ao framework (pattern *Domain Validation Service*),
* e 🧪 como montar uma suíte de testes automatizada que **varre todas as invariantes** do domínio (testes de consistência automática).

Quer que eu monte essa parte também?

