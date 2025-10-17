# Conceito

O conceito de **invariantes** é fundamental no **design de domínios** (DDD — *Domain-Driven Design*) e em **modelagem orientada a objetos** em geral.

### 💡 Definição geral

**Invariantes** são **regras ou condições que sempre devem ser verdadeiras** para um objeto (ou para um agregado de objetos) **durante todo o seu ciclo de vida**, **exceto** talvez **enquanto ele está sendo modificado** internamente.

Em outras palavras, são **restrições que garantem a consistência do domínio**.

### 🧩 No contexto de objetos de negócio (entidades de domínio)

Em uma entidade ou agregado de domínio, um **invariante** define o que significa que aquele objeto está em um **estado válido**.
Ou seja: é algo que **não pode ser violado** se o objeto estiver “correto” de acordo com as regras do negócio.

#### Exemplos práticos

1. **Conta bancária**

   * O saldo **nunca pode ser negativo** (exceto em situações específicas, como cheque especial autorizado).
   * A conta deve estar **ativa** para aceitar movimentações.
     → Essas são **invariantes de domínio**.

2. **Pedido de compra**

   * Um pedido **não pode ser marcado como “entregue”** se ainda **não tiver itens despachados**.
   * O **valor total** deve ser a **soma dos valores dos itens**.
     → Invariantes garantem que o estado do pedido sempre faça sentido.

### ⚙️ Onde são aplicadas

Invariantes normalmente são **garantidas pelo próprio modelo de domínio**, de preferência **dentro da raiz do agregado** (Aggregate Root), pois:

* A raiz é responsável por **manter o agregado em um estado consistente**.
* As operações expostas pelo agregado devem **preservar essas invariantes**.

### 🧠 Diferença em relação a outros conceitos

| Conceito                  | O que é                                           | Exemplo                                                       |
| ------------------------- | ------------------------------------------------- | ------------------------------------------------------------- |
| **Regra de negócio**      | Define o comportamento desejado                   | “O cliente precisa ter mais de 18 anos para criar uma conta.” |
| **Invariante de domínio** | Deve ser sempre verdadeira após qualquer operação | “A idade do cliente deve ser ≥ 18.”                           |
| **Pré-condição**          | Deve ser verdadeira **antes** da operação         | “Antes de depositar, o valor precisa ser positivo.”           |
| **Pós-condição**          | Deve ser verdadeira **depois** da operação        | “Depois de sacar, o saldo é o anterior menos o valor.”        |


### ✅ Em resumo

> **Invariantes** são condições que descrevem o estado consistente de uma entidade ou agregado de domínio — elas **nunca devem ser violadas**.
> O código do domínio (especialmente os métodos das entidades e agregados) deve ser projetado para **preservar essas invariantes** automaticamente.



# Exemplos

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

