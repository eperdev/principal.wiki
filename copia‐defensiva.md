
# 🛡️ Guia de Referência: Cópia Defensiva

## 📘 Conceito

**Cópia Defensiva** é uma técnica de programação usada para proteger a integridade dos dados de um objeto contra modificações externas indesejadas.  
Em vez de compartilhar referências diretas, criam-se **cópias independentes** dos objetos — garantindo que alterações feitas fora da classe não afetem o estado interno do objeto original.

Essa prática é essencial para evitar **efeitos colaterais inesperados** e garantir **segurança, consistência e previsibilidade** no comportamento do sistema.

## ⚙️ Quando Usar

### ✅ **Obrigatório para**
- Objetos mutáveis (`Date`, `Calendar`, arrays)
- Coleções mutáveis (`ArrayList`, `HashMap`, etc.)
- Classes próprias mutáveis (objetos cujo estado pode mudar após criação)

### ❌ **Não necessário para**
- Objetos imutáveis (`String`, `Integer`, `LocalDate`)
- `record` (imutáveis por padrão no Java moderno)
- Classes `final` com campos `final`
- `enum` (imutáveis por natureza)

## 🔍 Como Funciona

### 🧩 1. Objetos Mutáveis
Ao lidar com objetos mutáveis, a cópia defensiva cria um **novo objeto** com os mesmos valores, impedindo que alterações externas afetem o original.

**Exemplo prático:**
```java
public class Evento {
    private final Date data;

    public Evento(Date data) {
        this.data = new Date(data.getTime()); // cópia defensiva na entrada
    }

    public Date getData() {
        return new Date(data.getTime()); // cópia defensiva na saída
    }
}
````

### 🧱 2. Objetos Imutáveis

Quando o objeto é **imutável**, não há risco de modificação.
Nesse caso, é seguro **retornar a referência original**, economizando memória e processamento.

## 🧭 Diagrama: Referência Direta vs Cópia Defensiva

### 🚫 Sem Cópia Defensiva (vulnerável)

```
+----------------+          +-----------------+
|     Classe     | -------> |   Objeto Externo |
| (campo Date)   |          |   (mutável)     |
+----------------+          +-----------------+
         ↑
         |   (alteração externa)
         |
    modifica o estado interno ❌
```

### ✅ Com Cópia Defensiva (seguro)

```
+----------------+           +-----------------+
|     Classe     |  -------> |   Cópia Interna |
| (campo Date)   |           |  (protegida)   |
+----------------+           +-----------------+

+----------------+           +-----------------+
| Código Externo |  -------> |   Objeto Copiado|
| (usuário)      |           | (independente) |
+----------------+           +-----------------+
```

> A cópia defensiva **isola o estado interno** da classe, evitando que alterações externas o afetem.

## 🧠 Abordagens Recomendadas

| Situação          | Abordagem Recomendada                     |
| ----------------- | ----------------------------------------- |
| Objetos simples   | **Copy Constructor**                      |
| Objetos complexos | **Builder Pattern + Cópia Defensiva**     |
| Java moderno      | **Records com coleções imutáveis**        |
| Evite             | `Cloneable` (possui problemas conhecidos) |

> 💡 **Prefira sempre** *copy constructors*, *factory methods* ou *records* para operações de cópia.
> São mais **previsíveis, seguras e mantíveis**.

## 🧭 Princípios da Cópia Defensiva

1. **Não confie nos dados de entrada** → Sempre copie ao receber.
2. **Não exponha dados internos** → Sempre copie ao retornar.
3. **Documente o comportamento** → Deixe claro quando cópias são criadas.
4. **Prefira imutabilidade** → Use `final` e classes imutáveis sempre que possível.


## 🧩 Exemplo Prático Completo

### ❌ Sem Cópia Defensiva (vulnerável)

```java
import java.util.Date;

public class Pessoa {
    private String nome;
    private Date dataNascimento; // objeto mutável!

    public Pessoa(String nome, Date dataNascimento) {
        this.nome = nome;
        this.dataNascimento = dataNascimento; // referência direta (perigoso)
    }

    public Date getDataNascimento() {
        return dataNascimento; // retorna referência interna!
    }
}
```

**Problema:**
O chamador pode alterar a `dataNascimento` da `Pessoa` **sem passar pela classe**, quebrando o encapsulamento.

```java
Pessoa p = new Pessoa("Ana", new Date());
Date data = p.getDataNascimento();
data.setYear(120); // altera o estado interno de Pessoa!
```

---

### ✅ Com Cópia Defensiva (seguro)

```java
import java.util.Date;

public class Pessoa {
    private final String nome;
    private final Date dataNascimento;

    public Pessoa(String nome, Date dataNascimento) {
        this.nome = nome;
        this.dataNascimento = new Date(dataNascimento.getTime()); // cópia defensiva na entrada
    }

    public String getNome() {
        return nome;
    }

    public Date getDataNascimento() {
        return new Date(dataNascimento.getTime()); // cópia defensiva na saída
    }
}
```

**Resultado:**
Alterações externas na `Date` passada **não afetam** o objeto original.
Encapsulamento preservado ✅

```java
Pessoa p = new Pessoa("Ana", new Date());
Date data = p.getDataNascimento();
data.setYear(120); // muda apenas a cópia, não o original
```

## 💡 Importância

### 🔒 Proteção de Dados

Evita que partes externas do código alterem o estado interno de um objeto, mantendo a integridade das informações.

### ⚙️ Segurança em Programação Concorrente

Em sistemas *multi-thread*, cada thread pode trabalhar em sua própria cópia, evitando interferência entre execuções.

### 🧩 Garantia de Imutabilidade

Mesmo quando se trabalha com objetos originalmente mutáveis, a cópia defensiva permite manter o comportamento imutável esperado.

## 🧱 Vantagens da Imutabilidade

* **Thread-safe:** pode ser compartilhado entre threads sem sincronização.
* **Mais simples:** elimina a necessidade de cópias defensivas.
* **Previsível:** o estado não muda inesperadamente.
* **Ideal para APIs:** reduz riscos de efeitos colaterais.

## ✅ Boas Práticas Rápidas (Checklist de Revisão)

Use esta lista durante *code reviews* ou ao criar novas classes que manipulam objetos mutáveis:

* [ ] Todos os campos mutáveis são copiados no construtor (entrada).
* [ ] Todos os métodos `get` que retornam objetos mutáveis criam uma nova instância (saída).
* [ ] Nenhum campo interno é exposto diretamente via referência.
* [ ] Classes com campos mutáveis estão documentadas quanto ao uso de cópia defensiva.
* [ ] Preferência por objetos imutáveis (`String`, `LocalDate`, `List.of()`, etc.).
* [ ] Evitar uso de `Cloneable` e `clone()` — prefira construtores de cópia ou *factory methods*.
* [ ] Em APIs públicas, retornar sempre cópias defensivas para evitar vazamento de estado interno.

> 💬 *Regra de ouro:* Se o campo pode mudar de estado, copie-o.
> Se o campo é imutável, reutilize-o.

## 🧾 Resumo

A **Cópia Defensiva** é uma técnica fundamental para criar **sistemas robustos e previsíveis**, especialmente em **APIs públicas** e **aplicações concorrentes**.
Ela protege seus objetos, garante consistência e reduz bugs causados por mutabilidade e compartilhamento indevido de referências.

> **Em uma frase:**
> 🧠 *Sempre copie quando precisar proteger, e prefira imutabilidade sempre que possível.*

