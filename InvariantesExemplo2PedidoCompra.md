# Exemplo 2

### 💼 Cenário: Pedido de Compra (`Order`)

Temos duas entidades principais:

* **Order (Pedido)** → é a **raiz do agregado**.
* **OrderItem (Item do Pedido)** → faz parte do agregado.

#### 🧠 Regras (invariantes do domínio)

1. Um pedido **deve ter pelo menos um item**.
2. O **valor total** do pedido **deve ser igual à soma dos valores dos itens**.
3. O pedido **não pode ser marcado como “enviado”** se ainda **não tiver itens**.
4. Nenhum item pode ter **quantidade ≤ 0** ou **preço ≤ 0**.

### 🧱 Código de exemplo em Java

```java
package com.example.order.domain;

import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class Order {

    private final String orderId;
    private final List<OrderItem> items = new ArrayList<>();
    private BigDecimal total = BigDecimal.ZERO;
    private boolean shipped = false;

    public Order(String orderId) {
        if (orderId == null || orderId.isBlank()) {
            throw new IllegalArgumentException("Order ID cannot be null or blank.");
        }
        this.orderId = orderId;
        ensureInvariants();
    }

    public void addItem(String productId, int quantity, BigDecimal price) {
        if (shipped) {
            throw new IllegalStateException("Cannot add items to a shipped order.");
        }

        OrderItem newItem = new OrderItem(productId, quantity, price);
        items.add(newItem);
        recalculateTotal();
        ensureInvariants();
    }

    public void removeItem(String productId) {
        if (shipped) {
            throw new IllegalStateException("Cannot remove items from a shipped order.");
        }

        items.removeIf(item -> item.getProductId().equals(productId));
        recalculateTotal();
        ensureInvariants();
    }

    public void ship() {
        if (items.isEmpty()) {
            throw new IllegalStateException("Cannot ship an order with no items.");
        }
        shipped = true;
        ensureInvariants();
    }

    public BigDecimal getTotal() {
        return total;
    }

    public boolean isShipped() {
        return shipped;
    }

    public List<OrderItem> getItems() {
        return Collections.unmodifiableList(items);
    }

    private void recalculateTotal() {
        total = items.stream()
                     .map(OrderItem::getSubtotal)
                     .reduce(BigDecimal.ZERO, BigDecimal::add);
    }

    /**
     * 🔒 Garante que o agregado está em um estado consistente.
     */
    private void ensureInvariants() {
        if (orderId == null || orderId.isBlank()) {
            throw new IllegalStateException("Invariant violated: orderId cannot be null or blank.");
        }
        if (total.compareTo(BigDecimal.ZERO) < 0) {
            throw new IllegalStateException("Invariant violated: total cannot be negative.");
        }
        for (OrderItem item : items) {
            if (item.getQuantity() <= 0) {
                throw new IllegalStateException("Invariant violated: item quantity must be > 0.");
            }
            if (item.getPrice().compareTo(BigDecimal.ZERO) <= 0) {
                throw new IllegalStateException("Invariant violated: item price must be > 0.");
            }
        }
        if (shipped && items.isEmpty()) {
            throw new IllegalStateException("Invariant violated: shipped order cannot have no items.");
        }
    }
}
```

E a classe `OrderItem`:

```java
package com.example.order.domain;

import java.math.BigDecimal;

public class OrderItem {

    private final String productId;
    private final int quantity;
    private final BigDecimal price;

    public OrderItem(String productId, int quantity, BigDecimal price) {
        if (productId == null || productId.isBlank()) {
            throw new IllegalArgumentException("Product ID cannot be null or blank.");
        }
        if (quantity <= 0) {
            throw new IllegalArgumentException("Quantity must be greater than zero.");
        }
        if (price.compareTo(BigDecimal.ZERO) <= 0) {
            throw new IllegalArgumentException("Price must be greater than zero.");
        }

        this.productId = productId;
        this.quantity = quantity;
        this.price = price;
    }

    public String getProductId() {
        return productId;
    }

    public int getQuantity() {
        return quantity;
    }

    public BigDecimal getPrice() {
        return price;
    }

    public BigDecimal getSubtotal() {
        return price.multiply(BigDecimal.valueOf(quantity));
    }
}
```

### ⚙️ No dia a dia, o que isso traz?

1. **Segurança do domínio:**
   Nenhum pedido poderá ficar com total negativo, sem itens, ou com dados inválidos.

2. **Código expressivo:**
   As regras do negócio estão **no próprio modelo**, não espalhadas por services ou controllers.

3. **Redução de bugs lógicos:**
   Mesmo que alguém use incorretamente a entidade (por exemplo, removendo todos os itens), o modelo **se protege**.

4. **Evolução controlada:**
   Se amanhã o negócio mudar (ex: permitir preço zero para brindes), você altera **apenas uma invariante**.

---

#### 🧩 Exemplo de uso:

```java
Order order = new Order("ORD-001");
order.addItem("P1", 2, new BigDecimal("50.00"));
order.addItem("P2", 1, new BigDecimal("100.00"));

System.out.println(order.getTotal()); // 200.00

order.ship(); // OK
order.addItem("P3", 1, new BigDecimal("20.00")); // 💥 Exception - não pode adicionar item em pedido enviado
```

### 💬 Em resumo

| Conceito                         | Papel                                                                        |
| -------------------------------- | ---------------------------------------------------------------------------- |
| **Invariantes de domínio**       | Mantêm o agregado em estado consistente.                                     |
| **Local de aplicação**           | Dentro da raiz do agregado (`Order`).                                        |
| **Como se aplicam no dia a dia** | Garantem que operações do sistema nunca violem regras essenciais do negócio. |
| **Benefício prático**            | Código mais robusto, previsível e mais fácil de evoluir.                     |

