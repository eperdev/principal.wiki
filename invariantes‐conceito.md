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


