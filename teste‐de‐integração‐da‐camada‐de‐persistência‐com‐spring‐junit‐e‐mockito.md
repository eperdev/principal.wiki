# Teste de Integração da Camada de Persistência com Spring, JUnit e Mockito

Para fazer um teste de integração com Spring, JUnit e Mockito de uma classe Repository, use a anotação `@SpringBootTest` para iniciar o contexto da aplicação, `@DataJpaTest` para configurar um ambiente de testes do Spring Data JPA com um banco de dados em memória (como o H2), e `@Mock` para simular dependências que não precisam ser testadas no teste de integração do seu repositório. Utilize o JUnit 5 para a estrutura dos testes, com `@Test` para cada método de teste e métodos de `assert` para verificar o resultado. 

1. Configuração do projeto

Certifique-se de que o `spring-boot-starter-test` está configurado no seu `pom.xml` ou `build.gradle` para incluir as dependências do JUnit, Spring Test e Mockito. 

2. Escreva a classe de teste 

Crie uma nova classe de teste e adicione as anotações necessárias: 

java

```
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;
import org.springframework.boot.test.autoconfigure.orm.jpa.TestEntityManager;
import org.springframework.test.context.junit.jupiter.SpringExtension;
import org.springframework.test.context.junit.jupiter.SpringJUnitJupiterExtension;

import static org.assertj.core.api.Assertions.assertThat;

@ExtendWith(SpringExtension.class) // Ou @ExtendWith(MockitoExtension.class)
@DataJpaTest
public class SeuRepositorioTest {

    @Autowired
    private TestEntityManager entityManager; // Gerenciador de entidades para persistência

    @Autowired
    private SeuRepositorio repository; // O repositório real a ser testado

    @Test
    void deveEncontrarPorNome() {
        // 1. Arrange (Organizar o cenário)
        SeuModelo modelo = new SeuModelo("Nome Teste");
        entityManager.persistAndFlush(modelo); // Salva o objeto no banco de dados de teste

        // 2. Act (Executar o método a ser testado)
        SeuModelo encontrado = repository.findByNome("Nome Teste");

        // 3. Assert (Verificar o resultado)
        assertThat(encontrado.getNome()).isEqualTo(modelo.getNome());
    }

    @Test
    void deveSalvar() {
        // 1. Arrange
        SeuModelo modelo = new SeuModelo("Novo Modelo");

        // 2. Act
        SeuModelo salvo = repository.save(modelo);

        // 3. Assert
        assertThat(salvo.getId()).isNotNull();
        assertThat(salvo.getNome()).isEqualTo("Novo Modelo");
    }
}
```

3. Anotações principais

- `@ExtendWith(SpringExtension.class)` ou `MockitoExtension.class`: Habilita a integração do JUnit com o Spring e o Mockito.
- `@DataJpaTest`: Confere que o teste está rodando apenas a camada de JPA, configurando um banco de dados em memória como o H2 e limpando os dados após cada teste.
- `@Autowired`: Injeta o `SeuRepositorio` (a implementação real) e o `TestEntityManager`, que permite a manipulação do banco de dados de teste.
- `@Test`: Marca os métodos de teste.
- `@Mock` e `@InjectMocks`: Use `@Mock` para simular dependências (como services) que não são o foco do teste. Use `@InjectMocks` para injetar os mocks na classe que você está testando. 

4. Fluxo do teste

- **Arrange:** Prepare o cenário, crie e persista objetos de teste usando `TestEntityManager` para que o `SeuRepositorio` possa interagir com eles.
- **Act:** Chame o método do repositório que você deseja testar.
- **Assert:** Use as asserções do JUnit (como `assertThat`) para verificar se o resultado da operação está de acordo com o esperado. 

Exemplo completo

java

```
import com.example.demo.model.SeuModelo;
import com.example.demo.repository.SeuRepositorio;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith
```


Para realizar um teste de integração de uma classe **Repository** com JUnit e Spring, a abordagem recomendada é utilizar a anotação `@DataJpaTest` em conjunto com um banco de dados em memória, como o H2. O Mockito geralmente não é necessário para testes de repositório, pois o objetivo é testar a interação real com o banco de dados. 

Pré-requisitos

Certifique-se de ter as seguintes dependências no seu arquivo `pom.xml` (Maven) ou `build.gradle` (Gradle). O `spring-boot-starter-test` já inclui JUnit, Mockito e outras utilidades de teste. 

xml

```
<!-- Maven pom.xml -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>test</scope>
</dependency>
```

Use o código com cuidado.

Exemplo de Teste de Integração de Repository

Considere uma entidade `Produto` e sua interface `ProdutoRepository`:

java

```
// Entidade Produto
@Entity
public class Produto {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String nome;
    // Getters, setters, construtores...
}

// Interface ProdutoRepository
public interface ProdutoRepository extends JpaRepository<Produto, Long> {
    Optional<Produto> findByNome(String nome);
}
```

Use o código com cuidado.

Abaixo está a classe de teste de integração: 

java

```
import org.junit.jupiter.api.Assertions;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;
import org.springframework.boot.test.autoconfigure.orm.jpa.TestEntityManager;

import java.util.Optional;

import static org.assertj.core.api.Assertions.assertThat;

@DataJpaTest // Configura um ambiente de teste focado em componentes JPA
public class ProdutoRepositoryIntegrationTest {

    @Autowired
    private ProdutoRepository repository;

    @Autowired
    private TestEntityManager entityManager; // Utilitário para persistir dados de teste

    @Test
    public void whenFindByName_thenReturnProduto() {
        // 1. Arrange (Organizar): Persistir um objeto no banco de dados em memória
        Produto produto = new Produto("Notebook");
        entityManager.persistAndFlush(produto);

        // 2. Act (Agir): Executar o método que está sendo testado
        Optional<Produto> found = repository.findByNome(produto.getNome());

        // 3. Assert (Verificar): Validar o resultado
        assertThat(found.isPresent()).isTrue();
        assertThat(found.get().getNome()).isEqualTo(produto.getNome());
    }

    @Test
    public void whenInvalidName_thenReturnEmptyOptional() {
        // Act (Agir)
        Optional<Produto> found = repository.findByNome("NomeInvalido");

        // Assert (Verificar)
        assertThat(found.isPresent()).isFalse();
    }
}
```

Use o código com cuidado.

Principais Anotações e Conceitos

- **`@DataJpaTest`**: Esta anotação é a chave para o teste de integração de repositório. Ela configura automaticamente o Spring para usar um banco de dados em memória (se disponível, como o H2) e carrega apenas os beans relacionados à camada JPA. A cada teste, o contexto é limpo (rollback), garantindo isolamento entre os testes.
- **`@Autowired`**: Permite a injeção automática do `ProdutoRepository` e do `TestEntityManager` pelo contexto Spring configurado pelo `@DataJpaTest`.
- **`TestEntityManager`**: Uma alternativa ao `EntityManager` padrão que fornece métodos utilitários para persistir dados de teste e limpá-los. 

Por que não usar Mockito para testes de Repository?

Testes de repositório são, por definição, **testes de integração**, pois testam a interação entre seu código e o banco de dados real (mesmo que em memória). O Mockito é usado principalmente em **testes unitários** (por exemplo, na camada de Serviço) para simular (mockar) as dependências (como o próprio repositório), isolando a lógica de negócios da interação com o banco de dados.


---

A anotação `@DataMongoTest` é o equivalente a `@DataJpaTest`, mas projetada especificamente para testes de integração com bases de dados **NoSQL MongoDB**.

Quando usar `@DataMongoTest`?

Você deve usar `@DataMongoTest` quando estiver testando classes de repositório que estendem interfaces do Spring Data MongoDB, como `MongoRepository`.

O uso dessa anotação é ideal para:

1. Testar se as suas interfaces de repositório (ex: métodos personalizados como `findByNome(String nome)`) estão funcionando corretamente com o driver do MongoDB.
2. Garantir que as anotações do Spring Data MongoDB nas suas entidades (`@Document`, `@Field`, `@Id`, etc.) estão configuradas corretamente.
3. Executar testes de integração que necessitam de um ambiente de banco de dados real, mas que sejam rápidos e isolados.

Como funciona?

Similar ao `@DataJpaTest`, o `@DataMongoTest`:

- Configura automaticamente um **banco de dados MongoDB em memória** (geralmente utiliza bibliotecas como Embedded MongoDB ou Flapdoodle, dependendo da versão do Spring Boot).
- Carrega apenas os _beans_ (componentes) necessários para a camada de persistência MongoDB.
- Oferece injeção de dependência para o seu `*Repository` e para o `MongoTemplate`.
- É transacional por padrão.

Exemplo de Uso

Considere uma entidade `Usuario` para MongoDB e seu repositório:

java

```
// Entidade Usuario (MongoDB)
@Document(collection = "usuarios")
public class Usuario {
    @Id
    private String id;
    private String nome;
    // Getters, setters, construtores...
}

// Interface UsuarioRepository
public interface UsuarioRepository extends MongoRepository<Usuario, String> {
    Optional<Usuario> findByNome(String nome);
}
```

Use o código com cuidado.

A classe de teste usando `@DataMongoTest`:

java

```
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.data.mongo.DataMongoTest;
import org.springframework.data.mongodb.core.MongoTemplate;

import java.util.Optional;

import static org.assertj.core.api.Assertions.assertThat;

@DataMongoTest // Configura o ambiente de teste MongoDB
public class UsuarioRepositoryIntegrationTest {

    @Autowired
    private UsuarioRepository repository;

    @Autowired
    private MongoTemplate mongoTemplate; // Utilitário para operações de baixo nível

    @Test
    public void whenFindByName_thenReturnUsuario() {
        // 1. Arrange (Organizar): Inserir dados diretamente via template ou repository
        Usuario usuario = new Usuario("Alice");
        mongoTemplate.save(usuario);

        // 2. Act (Agir): Executar o método do repositório
        Optional<Usuario> found = repository.findByNome("Alice");

        // 3. Assert (Verificar): Validar o resultado
        assertThat(found.isPresent()).isTrue();
        assertThat(found.get().getNome()).isEqualTo("Alice");
    }
}
```

Use o código com cuidado.

Em resumo, a escolha entre `@DataJpaTest` e `@DataMongoTest` depende inteiramente do **tipo de banco de dados** que sua aplicação está utilizando para persistência.