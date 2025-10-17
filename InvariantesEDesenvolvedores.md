# Invariantes e Desenvolvedores

## 🧠 1. O que são invariantes (relembrando rapidamente)

> São **regras que sempre devem ser verdadeiras** para uma entidade ou agregado de domínio — ou seja, **o que define se um estado é válido**.

Exemplo:

> “O limite de crédito de um cliente nunca pode ser ultrapassado.”
> “Um pedido não pode ser marcado como entregue sem itens despachados.”

Essas são **leis do negócio**, não apenas validações técnicas.

## 🧩 2. Quem define as invariantes?

As **invariantes são definidas pelo próprio domínio** — ou seja, por quem **entende profundamente as regras e restrições do negócio**.
Na prática, isso significa:

| Papel                                       | Responsabilidade                                                                  |
| ------------------------------------------- | --------------------------------------------------------------------------------- |
| **Especialista do domínio (Domain Expert)** | Define o *“o que”* — as regras, restrições e verdades que não podem ser violadas. |
| **Desenvolvedor / Engenheiro de software**  | Define o *“como”* — traduz essas regras em código dentro do modelo de domínio.    |
| **Analista / Product Owner**                | Ajuda a documentar, esclarecer e validar as regras de negócio.                    |

👉 **Ou seja:** o desenvolvedor **não inventa invariantes** — ele as **descobre, entende e modela** junto com os especialistas.

## 💬 3. Como o desenvolvedor descobre as invariantes

No **processo de descoberta do domínio**, o time de desenvolvimento trabalha **junto com o negócio**.
Algumas práticas comuns:

### 🧩 a) Conversas com especialistas de domínio

Durante entrevistas, refinamentos e análises, o dev ouve frases do tipo:

> “Ah, um cliente não pode ter duas assinaturas ativas ao mesmo tempo.”
> “Um pedido só é considerado pago quando todos os boletos foram compensados.”

Essas frases geralmente **escondem invariantes** — o papel do dev é identificá-las.

### 🧱 b) Modelagem e Event Storming

Em DDD, usamos técnicas como:

* **Event Storming** — para mapear eventos, comandos e restrições do negócio.
* **Modelagem colaborativa** — diagramas, fluxos ou até post-its com o especialista.

As **regras que “não podem ser quebradas”** são anotadas como **invariantes**.
Depois, o dev as traduz para código (como no `ensureInvariants()` dos exemplos anteriores).

### 📋 c) Documentação do domínio

Projetos maduros mantêm um **glossário e documentação de regras** (muitas vezes em formato de *ubiquitous language*).
Exemplo:

| Conceito       | Definição                                 | Invariante associada                                 |
| -------------- | ----------------------------------------- | ---------------------------------------------------- |
| Pedido         | Representa uma compra feita pelo cliente. | Deve ter pelo menos um item; total = soma dos itens. |
| Conta Bancária | Representa saldo e status do cliente.     | Saldo não pode ser negativo; precisa estar ativa.    |

## ⚙️ 4. O papel do desenvolvedor

O desenvolvedor:

1. **Identifica** as invariantes nas conversas e regras do negócio.
2. **Modela** o domínio para que essas invariantes **sejam verdadeiras por construção** (não apenas com `if`s).
3. **Testa** as invariantes — garantindo que não possam ser violadas por nenhuma operação válida.

### Exemplo prático

* O especialista diz:

  > “Um pedido cancelado não pode mais ser alterado.”

* O desenvolvedor traduz isso assim:

  ```java
  if (isCanceled()) {
      throw new IllegalStateException("Cannot modify a canceled order.");
  }
  ```

  E escreve um teste garantindo que essa operação nunca passa despercebida.

## 🚨 5. Quando isso dá errado

Quando o time **não fala com o negócio** ou **trata tudo como regra técnica**, acontece o clássico problema:

> “O sistema permite fazer algo que o negócio nunca faria.”

Isso gera inconsistência, retrabalho e perda de confiança no sistema.

## ✅ Em resumo

| Etapa          | Quem faz           | Resultado                                                  |
| -------------- | ------------------ | ---------------------------------------------------------- |
| **Descoberta** | Especialista + Dev | Identificação das regras essenciais (invariantes).         |
| **Modelagem**  | Dev                | Representa as invariantes no modelo (entidades/agregados). |
| **Validação**  | Dev + QA + Negócio | Testes garantem que as invariantes se mantêm verdadeiras.  |

👉 **Portanto:**
As invariantes **nascem do negócio**, **são descobertas em colaboração** e **codificadas pelo desenvolvedor** dentro do modelo de domínio.

