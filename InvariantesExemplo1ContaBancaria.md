
# Exemplo 1

### 💼 Cenário: Conta Bancária

Vamos modelar uma **entidade de domínio** chamada `BankAccount`, com algumas **invariantes de negócio**:

#### 🧠 Regras (as invariantes)

1. O saldo **nunca pode ser negativo**.
2. A conta **deve estar ativa** para aceitar depósitos e saques.
3. O **número da conta** não pode ser nulo ou vazio.

#### 🧱 Código de exemplo

```java
package com.example.bank.domain;

import java.math.BigDecimal;
import java.util.Objects;

public class BankAccount {

    private final String accountNumber;
    private BigDecimal balance;
    private boolean active;

    public BankAccount(String accountNumber, BigDecimal initialBalance) {
        if (accountNumber == null || accountNumber.isBlank()) {
            throw new IllegalArgumentException("Account number cannot be null or blank.");
        }
        if (initialBalance.compareTo(BigDecimal.ZERO) < 0) {
            throw new IllegalArgumentException("Initial balance cannot be negative.");
        }

        this.accountNumber = accountNumber;
        this.balance = initialBalance;
        this.active = true;

        ensureInvariants(); // 🔒 Garante que o objeto nasce válido
    }

    public void deposit(BigDecimal amount) {
        requireActive();
        if (amount.compareTo(BigDecimal.ZERO) <= 0) {
            throw new IllegalArgumentException("Deposit amount must be positive.");
        }

        balance = balance.add(amount);
        ensureInvariants();
    }

    public void withdraw(BigDecimal amount) {
        requireActive();
        if (amount.compareTo(BigDecimal.ZERO) <= 0) {
            throw new IllegalArgumentException("Withdrawal amount must be positive.");
        }

        balance = balance.subtract(amount);
        ensureInvariants(); // 🔒 Garante que o saldo nunca ficou negativo
    }

    public void deactivate() {
        this.active = false;
        ensureInvariants();
    }

    public BigDecimal getBalance() {
        return balance;
    }

    public boolean isActive() {
        return active;
    }

    private void requireActive() {
        if (!active) {
            throw new IllegalStateException("Cannot perform operation on an inactive account.");
        }
    }

    /**
     * 🔒 Invariantes — sempre devem ser verdadeiras
     */
    private void ensureInvariants() {
        if (balance.compareTo(BigDecimal.ZERO) < 0) {
            throw new IllegalStateException("Invariant violated: balance cannot be negative.");
        }
        if (accountNumber == null || accountNumber.isBlank()) {
            throw new IllegalStateException("Invariant violated: account number cannot be null or blank.");
        }
    }
}
```

### ⚙️ Onde isso aparece no dia a dia

No **desenvolvimento real**, invariantes aparecem quando você precisa **garantir que o modelo de domínio nunca entre em um estado inválido**, mesmo que:

* alguém use o objeto de forma errada;
* cheguem dados inconsistentes da API;
* múltiplas operações alterem o estado.

👉 **No DDD**, essa responsabilidade está **dentro do próprio agregado** (não no controller nem no service).

#### 🧩 Exemplo de uso:

```java
BankAccount account = new BankAccount("12345", new BigDecimal("100.00"));

account.deposit(new BigDecimal("50.00"));   // OK
account.withdraw(new BigDecimal("30.00"));  // OK
account.withdraw(new BigDecimal("200.00")); // 💥 Lança exceção (saldo negativo violaria invariante)
```

#### 🚨 Sem invariantes (o problema)

Se as invariantes **não** estivessem no código da entidade:

* Um bug em outra camada (por exemplo, no `Service`) poderia deixar o saldo negativo.
* Um desenvolvedor novo poderia criar `new BankAccount(null, BigDecimal.ZERO)` sem perceber.
* O sistema começaria a ter **inconsistências de negócio** difíceis de rastrear.

As invariantes funcionam como **as “leis da física” do domínio** — garantem que nada absurdo aconteça.

### 💬 Em resumo

| Conceito                   | Na prática                                                                   |
| -------------------------- | ---------------------------------------------------------------------------- |
| **Invariante**             | Condição que deve ser verdadeira **sempre** para o objeto estar consistente. |
| **Local de implementação** | Dentro da entidade ou raiz do agregado.                                      |
| **Verificação**            | Feita no construtor e em cada método público que altera o estado.            |
| **Benefício**              | Garante a integridade do domínio e reduz bugs lógicos.                       |

