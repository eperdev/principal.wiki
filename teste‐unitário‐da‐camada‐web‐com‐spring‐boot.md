# Teste Unitário da Camada Web com Spring Boot

Para fazer um teste unitário de uma classe `Controller` no Spring Boot usando `WebMvcTest` e Mockito, você precisa focar em testar a **camada web isoladamente**, "mockando" as dependências da camada de serviço ou repositório. 

O `@WebMvcTest` configura o contexto mínimo necessário para a camada MVC, e o `MockMvc` simula as requisições HTTP. 

Aqui está um guia passo a passo com um exemplo de código.

1. Dependências (padrão no `spring-boot-starter-test`)

Certifique-se de que seu `pom.xml` (ou `build.gradle`) inclua a dependência `spring-boot-starter-test`, que já traz JUnit, Spring Test, Mockito e AssertJ: 

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
```

2. Exemplo de Controller

```java
// UserController.java
package com.example.demo.controller;

import com.example.demo.model.User;
import com.example.demo.service.UserService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.Arrays;
import java.util.List;

@RestController
@RequestMapping("/users")
public class UserController {

    private final UserService userService;

    @Autowired
    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public ResponseEntity<User> getUserById(@PathVariable Long id) {
        User user = userService.findById(id);
        if (user != null) {
            return ResponseEntity.ok(user);
        } else {
            return ResponseEntity.notFound().build();
        }
    }

    @PostMapping("/")
    public ResponseEntity<User> createUser(@RequestBody User user) {
        User savedUser = userService.save(user);
        return ResponseEntity.ok(savedUser);
    }
}
```

3. Exemplo de Service

```java
// UserService.java (Interface ou Classe, para mockar)
package com.example.demo.service;

import com.example.demo.model.User;
import org.springframework.stereotype.Service;

public interface UserService {
    User findById(Long id);
    User save(User user);
}
```

4. Classe de Teste (`UserControllerTest.java`)

Crie a classe de teste no diretório `src/test/java`, preferencialmente no mesmo pacote do controlador (`com.example.demo.controller`): 

```java
package com.example.demo.controller;

import com.example.demo.model.User;
import com.example.demo.service.UserService;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.boot.test.mock.mockito.MockBean;
import org.springframework.http.MediaType;
import org.springframework.test.web.servlet.MockMvc;

import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.when;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

@WebMvcTest(UserController.class) // Foca o teste apenas no UserController
public class UserControllerTest {

    @Autowired
    private MockMvc mockMvc; // Injetado automaticamente pelo @WebMvcTest

    @MockBean // Cria um mock da dependência e a injeta no contexto do Spring
    private UserService userService;

    @Autowired
    private ObjectMapper objectMapper; // Utilitário para converter objetos Java em JSON

    @Test
    public void testGetUserByIdFound() throws Exception {
        Long userId = 1L;
        User mockUser = new User(userId, "Test User");

        // Configura o comportamento do mock quando o método findById for chamado
        when(userService.findById(userId)).thenReturn(mockUser);

        // Realiza a chamada HTTP simulada e verifica o resultado
        mockMvc.perform(get("/users/{id}", userId))
                .andExpect(status().isOk()) // Espera status HTTP 200 OK
                .andExpect(jsonPath("$.id").value(userId)) // Verifica o campo "id" no JSON de resposta
                .andExpect(jsonPath("$.name").value("Test User")); // Verifica o campo "name"
    }

    @Test
    public void testGetUserByIdNotFound() throws Exception {
        Long userId = 2L;

        // Configura o mock para retornar null quando o usuário não for encontrado
        when(userService.findById(userId)).thenReturn(null);

        mockMvc.perform(get("/users/{id}", userId))
                .andExpect(status().isNotFound()); // Espera status HTTP 404 Not Found
    }

    @Test
    public void testCreateUser() throws Exception {
        User newUser = new User(null, "New User");
        User savedUser = new User(3L, "New User");

        // Configura o mock para retornar o usuário salvo quando o método save for chamado
        when(userService.save(any(User.class))).thenReturn(savedUser);

        mockMvc.perform(post("/users/")
                .contentType(MediaType.APPLICATION_JSON) // Define o tipo de conteúdo como JSON
                .content(objectMapper.writeValueAsString(newUser))) // Converte o objeto User para JSON
                .andExpect(status().isOk()) // Espera status HTTP 200 OK
                .andExpect(jsonPath("$.id").value(3L))
                .andExpect(jsonPath("$.name").value("New User"));
    }
}
```

Principais Componentes:

- **`@WebMvcTest(UserController.class)`**: Instrui o Spring Boot a carregar apenas o contexto da camada web e, especificamente, apenas o `UserController`.
- **`@Autowired MockMvc mockMvc`**: O Spring Boot autoconfigura e injeta uma instância de `MockMvc`, que é usada para simular requisições HTTP sem a necessidade de iniciar um servidor HTTP real.
- **`@MockBean UserService userService`**: Cria um mock do `UserService` gerenciado pelo contexto do Spring e o injeta no `UserController` (substituindo a implementação real). Isso permite controlar o comportamento do serviço durante o teste.
- **`when(...).thenReturn(...)`**: Sintaxe do Mockito para definir o comportamento esperado dos métodos mockados.
- **`mockMvc.perform(...)`**: Executa a requisição simulada (ex: `get`, `post`) com os parâmetros especificados (URL, tipo de conteúdo, corpo da requisição).
- **`.andExpect(...)`**: Usado para verificar e validar o status HTTP da resposta (`status()`) e o conteúdo do corpo da resposta (ex: `jsonPath()` para JSON).
- **`ObjectMapper`**: Utilitário necessário para serializar (converter) objetos Java em strings JSON para enviar no corpo das requisições `POST` ou `PUT`.

Por que `@MockBean` é usado?

A função principal do `@MockBean` é integrar o Mockito com o contexto de aplicação do Spring:

1. Ele instrui o Spring a **remover qualquer bean existente** do tipo especificado do contexto da aplicação.
2. Ele **adiciona uma instância mock do Mockito** (criada automaticamente) no lugar do bean removido.
3. Essa instância mock é então **injetada automaticamente** em qualquer lugar do contexto que dependa daquele tipo (neste caso, no seu `UserController`).

Isso permite que você teste uma **fatia** da sua aplicação (a camada web, por exemplo) com um contexto Spring _quase_ real, mas isolando-a de outras camadas (serviço, repositório) controlando seu comportamento com mocks.