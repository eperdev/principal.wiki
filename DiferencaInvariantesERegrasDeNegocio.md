# Diferença entre Invariantes e Regras de Negócio

### 🧠 1. Diferença essencial: Invariantes x Regras de Negócio

| Aspecto                    | **Invariante**                                                                     | **Regra de Negócio**                                                                          |
| -------------------------- | ---------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| **Definição**              | Condição que **sempre deve ser verdadeira** para o domínio estar em estado válido. | Conduta, política ou lógica que define **como o negócio deve funcionar** em certas situações. |
| **Momento de aplicação**   | Sempre (antes, durante e depois das operações).                                    | Em situações específicas, fluxos ou decisões.                                                 |
| **Natureza**               | **Restritiva** — define os limites do que é permitido.                             | **Descritiva ou processual** — define o que deve ser feito.                                   |
| **Violação**               | Deixa o sistema em **estado inconsistente**.                                       | Pode gerar **erro de processo**, mas não necessariamente inconsistente.                       |
| **Exemplo**                | “O saldo nunca pode ser negativo.”                                                 | “Cobrar taxa de R$5,00 para saque abaixo de R$100,00.”                                        |
| **Persistência no modelo** | Embutida no modelo de domínio (entidade, agregado).                                | Implementada em serviços de domínio, regras de aplicação ou workflows.                        |

👉 **Resumo simples:**

> * Invariantes = **“leis físicas” do negócio** (não podem ser quebradas).
> * Regras de negócio = **“políticas e procedimentos”** (podem mudar, mas precisam ser seguidas).

## ⚙️ 2. Como reconhecer cada uma

Aqui vai um **guia prático** que devs e POs podem usar durante refinamentos ou discovery:

### 🔍 Se a frase do negócio soa como:

> “Nunca pode acontecer de…”
> “É impossível que…”
> “Sempre que…”
> “Jamais deve ser permitido…”
> 💡 → Provavelmente é uma **invariante**.

**Exemplo:**

> “Um cliente não pode ter mais de uma assinatura ativa.”
> → Invariante (restrição estrutural).


### ⚙️ Se a frase soa como:

> “Quando isso acontece, devemos fazer aquilo…”
> “Se for o caso X, calcular o valor Y…”
> “Após aprovação, enviar e-mail para…”
> 💡 → É uma **regra de negócio**.

**Exemplo:**

> “Se o pedido for acima de R$500, aplicar desconto de 10%.”
> → Regra de negócio (processo).

## 🧩 3. Onde cada uma vive (no código)

| Tipo                 | Onde é implementada                                                      | Exemplo técnico                                  |
| -------------------- | ------------------------------------------------------------------------ | ------------------------------------------------ |
| **Invariante**       | Dentro da entidade ou do agregado (modelo de domínio).                   | Método `ensureInvariants()` no objeto.           |
| **Regra de negócio** | Em serviços de domínio, regras de aplicação, ou em *policies* separadas. | Classe `DiscountPolicy`, `ShippingService`, etc. |

## 💬 4. Como tratar cada uma em uma **Squad Ágil**

Vamos ver **por papel** dentro de uma squad (PO, SM, QA e DEV):

| Papel                         | Responsabilidade sobre **Invariantes**                                                                                              | Responsabilidade sobre **Regras de Negócio**                                                             |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| 🧩 **Product Owner (PO)**     | Deve **entender e confirmar** com especialistas as restrições absolutas do negócio. Ex: “Saldo negativo é permitido em algum caso?” | Define, prioriza e detalha as regras operacionais e fluxos. Ex: “Quando aplicar desconto? Qual fórmula?” |
| 🧭 **Scrum Master (SM)**      | Garante que haja tempo e colaboração para descoberta das invariantes (reuniões de discovery, event storming, refinamento técnico).  | Facilita entendimento de regras variáveis e dependências entre times.                                    |
| 🧪 **QA (Quality Assurance)** | Cria testes de **validação de consistência** (ex: tentar criar um pedido sem item deve falhar).                                     | Testa cenários e fluxos de negócio (ex: calcular desconto correto, fluxo de aprovação, notificações).    |
| 💻 **DEV (Desenvolvedor)**    | Modela o domínio de forma que invariantes **nunca possam ser violadas**. Ex: classes e métodos que impedem estados inválidos.       | Implementa e isola regras mutáveis em serviços, policies ou workflows — sem quebrar as invariantes.      |

## 🔄 5. Exemplo prático: Pedido e Desconto

### 🔸 Invariantes

* Um pedido **deve ter pelo menos um item**.
* O total do pedido **deve ser a soma dos itens**.

🔹 Implementadas **no modelo de domínio (`Order`)**.

### 🔸 Regras de negócio

* “Se o cliente for VIP, aplicar 10% de desconto.”
* “Se o pedido for acima de R$1000, oferecer frete grátis.”

🔹 Implementadas **em policies externas**, ex:

```java
public class DiscountPolicy {
    public BigDecimal applyDiscount(Customer customer, BigDecimal total) {
        if (customer.isVip()) {
            return total.multiply(new BigDecimal("0.9"));
        }
        return total;
    }
}
```

🔹 Isso mantém o modelo de domínio **coeso e estável** — invariantes não mudam toda semana, mas regras de negócio sim.

## 🔐 6. Em resumo — mapa mental prático

| Tipo                 | Estável?          | Onde vive             | Quem define   | Quem testa             | O que acontece se violar                      |
| -------------------- | ----------------- | --------------------- | ------------- | ---------------------- | --------------------------------------------- |
| **Invariante**       | Muito estável     | Entidades / Agregados | Negócio + Dev | QA + testes de unidade | Estado inconsistente / erro grave             |
| **Regra de Negócio** | Frequente mudança | Serviços / Policies   | Negócio + PO  | QA funcional           | Processo incorreto / comportamento inesperado |

## 🧭 7. Como a squad usa isso no dia a dia

Durante **refinamento de histórias**:

1. PO descreve comportamento desejado (“O que deve acontecer”).
2. Dev pergunta:

   * “Isso é algo que **sempre deve ser verdade** ou **só em certas condições**?”
3. Se for **sempre**, vira **invariante** → o Dev modela no domínio.
4. Se for **condicional**, vira **regra de negócio** → o Dev implementa em um serviço/policy.
5. QA escreve cenários que testam ambos:

   * Testes de invariantes → impedem estados inválidos.
   * Testes de regras → verificam comportamentos esperados.
