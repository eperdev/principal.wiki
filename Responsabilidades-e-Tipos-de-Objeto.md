# Responsabilidades e Tipos de Objeto

Responsabilidades de cada tipo de objeto em uma organização de pacotes seguindo os princípios de **Clean Architecture** e **DDD (Domain-Driven Design)**


```
com.empresa.projeto
├── domain
│   ├── usuario
│   │   ├── Usuario.java (entidade)
│   │   ├── UsuarioRepository.java (interface)
│   │   └── UsuarioService.java (serviço de domínio)
│   ├── pedido
│   │   ├── Pedido.java
│   │   ├── ItemPedido.java (value object)
│   │   └── PedidoRepository.java
│   └── shared (conceitos compartilhados)
├── application
│   ├── usuario
│   │   └── CriarUsuarioUseCase.java
│   └── pedido
│       └── ProcessarPedidoUseCase.java
├── infrastructure
│   ├── persistence
│   │   ├── UsuarioRepositoryImpl.java
│   │   └── PedidoRepositoryImpl.java
│   └── messaging
└── interfaces (ou presentation)
    ├── rest
    │   ├── UsuarioController.java
    │   └── PedidoController.java
    └── dto
```



## 📦 **DOMAIN (Camada de Domínio - Coração do Sistema)**

### **Usuario.java (Entidade)**
```java
public class Usuario {
    private Long id;
    private String nome;
    private Email email; // Value Object
    private String senha;
    private LocalDateTime dataCriacao;
    private boolean ativo;
    
    // RESPONSABILIDADES:
    // 1. Representar o conceito de negócio "Usuário"
    // 2. Garantir invariantes de negócio (regras que sempre devem ser verdadeiras)
    // 3. Conter lógica de negócio relacionada ao usuário
    
    public void ativar() {
        if (this.ativo) {
            throw new UsuarioJaAtivoException();
        }
        this.ativo = true;
    }
    
    public void alterarSenha(String senhaAtual, String novaSenha) {
        if (!this.senha.equals(senhaAtual)) {
            throw new SenhaInvalidaException();
        }
        validarForcaSenha(novaSenha);
        this.senha = novaSenha;
    }
    
    // A entidade CONHECE suas próprias regras
    private void validarForcaSenha(String senha) {
        // lógica de validação
    }
}
```
**Responsabilidades**: 
- Representar um conceito central do negócio com identidade única
- Proteger suas próprias regras de negócio
- Ter ciclo de vida próprio (pode existir independentemente)

---

### **ItemPedido.java (Value Object)**
```java
public class ItemPedido {
    private final String produtoId;
    private final String nomeProduto;
    private final int quantidade;
    private final BigDecimal precoUnitario;
    
    // RESPONSABILIDADES:
    // 1. Ser IMUTÁVEL (final em todos os campos)
    // 2. Não ter identidade própria (comparado por valores)
    // 3. Encapsular lógica relacionada aos seus valores
    
    public ItemPedido(String produtoId, String nomeProduto, 
                      int quantidade, BigDecimal precoUnitario) {
        if (quantidade <= 0) {
            throw new QuantidadeInvalidaException();
        }
        this.produtoId = produtoId;
        this.nomeProduto = nomeProduto;
        this.quantidade = quantidade;
        this.precoUnitario = precoUnitario;
    }
    
    public BigDecimal calcularSubtotal() {
        return precoUnitario.multiply(BigDecimal.valueOf(quantidade));
    }
    
    // Value Objects são comparados por valor, não por identidade
    @Override
    public boolean equals(Object o) {
        // compara todos os campos
    }
}
```
**Responsabilidades**:
- Ser imutável (se precisa mudar, cria-se um novo)
- Não ter identidade (dois ItemPedido com mesmos valores são iguais)
- Encapsular validações e cálculos relacionados aos seus dados

---

### **UsuarioService.java (Serviço de Domínio)**
```java
public class UsuarioService {
    
    // RESPONSABILIDADES:
    // 1. Conter lógica de negócio que NÃO pertence a uma única entidade
    // 2. Orquestrar operações entre múltiplas entidades
    // 3. Implementar regras de negócio complexas
    
    public boolean verificarUsuarioDuplicado(String email, UsuarioRepository repository) {
        // Regra de negócio: não pode haver dois usuários com mesmo email
        return repository.existePorEmail(email);
    }
    
    public void transferirPontosFidelidade(Usuario origem, Usuario destino, int pontos) {
        // Lógica que envolve DOIS usuários (não cabe em um único Usuario)
        if (origem.getPontos() < pontos) {
            throw new PontosInsuficientesException();
        }
        origem.debitarPontos(pontos);
        destino.creditarPontos(pontos);
    }
}
```
**Responsabilidades**:
- Operações que envolvem múltiplas entidades
- Lógica que não pertence naturalmente a nenhuma entidade específica
- **NÃO** acessa infraestrutura diretamente (sem dependência de banco/API)

---

### **UsuarioRepository.java (Interface)**
```java
public interface UsuarioRepository {
    
    // RESPONSABILIDADES:
    // 1. Definir o CONTRATO de persistência (SEM implementação)
    // 2. Usar linguagem do domínio (não SQL)
    // 3. Abstrair detalhes de infraestrutura
    
    Usuario salvar(Usuario usuario);
    Optional<Usuario> buscarPorId(Long id);
    Optional<Usuario> buscarPorEmail(String email);
    boolean existePorEmail(String email);
    List<Usuario> buscarUsuariosAtivos();
    void deletar(Long id);
}
```
**Responsabilidades**:
- Definir operações de persistência em linguagem do domínio
- **NÃO implementar** (isso é responsabilidade da camada de infraestrutura)
- Isolar o domínio de detalhes técnicos

---

## 🎯 **APPLICATION (Camada de Aplicação - Casos de Uso)**

### **CriarUsuarioUseCase.java**
```java
public class CriarUsuarioUseCase {
    private final UsuarioRepository repository;
    private final UsuarioService usuarioService;
    private final EventPublisher eventPublisher;
    
    // RESPONSABILIDADES:
    // 1. Orquestrar um caso de uso específico (história de usuário)
    // 2. Coordenar entidades, serviços e repositórios
    // 3. Gerenciar transações
    // 4. Publicar eventos de domínio
    
    public UsuarioResponse executar(CriarUsuarioRequest request) {
        // 1. Validar entrada
        validarRequest(request);
        
        // 2. Verificar regras de negócio
        if (usuarioService.verificarUsuarioDuplicado(request.getEmail(), repository)) {
            throw new UsuarioJaExistenteException();
        }
        
        // 3. Criar entidade
        Usuario novoUsuario = new Usuario(
            request.getNome(),
            new Email(request.getEmail()),
            request.getSenha()
        );
        
        // 4. Persistir
        Usuario usuarioSalvo = repository.salvar(novoUsuario);
        
        // 5. Publicar evento
        eventPublisher.publish(new UsuarioCriadoEvent(usuarioSalvo.getId()));
        
        // 6. Retornar resposta
        return UsuarioResponse.from(usuarioSalvo);
    }
}
```
**Responsabilidades**:
- Implementar **um caso de uso completo** (uma funcionalidade do sistema)
- Orquestrar chamadas entre domain, repositories e services
- Gerenciar transações e eventos
- **NÃO** conter regras de negócio (isso fica no domain)

---

### **ProcessarPedidoUseCase.java**
```java
public class ProcessarPedidoUseCase {
    private final PedidoRepository pedidoRepository;
    private final UsuarioRepository usuarioRepository;
    private final NotificacaoService notificacaoService;
    
    // RESPONSABILIDADE: Coordenar o processamento completo de um pedido
    
    @Transactional
    public PedidoResponse executar(Long pedidoId) {
        Pedido pedido = pedidoRepository.buscarPorId(pedidoId)
            .orElseThrow(() -> new PedidoNaoEncontradoException());
        
        // A lógica de negócio está NO PEDIDO
        pedido.processar();
        
        Pedido pedidoAtualizado = pedidoRepository.salvar(pedido);
        
        // Coordena efeitos colaterais
        notificacaoService.enviarConfirmacao(pedido.getUsuarioId());
        
        return PedidoResponse.from(pedidoAtualizado);
    }
}
```
**Responsabilidades**:
- Fluxo de trabalho do caso de uso
- Coordenar side effects (notificações, eventos)
- Controlar transações

---

## 🔧 **INFRASTRUCTURE (Camada de Infraestrutura)**

### **UsuarioRepositoryImpl.java**
```java
@Repository
public class UsuarioRepositoryImpl implements UsuarioRepository {
    private final UsuarioJpaRepository jpaRepository; // Spring Data
    
    // RESPONSABILIDADES:
    // 1. IMPLEMENTAR a interface do domínio
    // 2. Lidar com detalhes técnicos (SQL, JPA, mapeamento)
    // 3. Converter entre entidades de domínio e entidades JPA
    
    @Override
    public Usuario salvar(Usuario usuario) {
        UsuarioEntity entity = UsuarioMapper.toEntity(usuario);
        UsuarioEntity saved = jpaRepository.save(entity);
        return UsuarioMapper.toDomain(saved);
    }
    
    @Override
    public Optional<Usuario> buscarPorEmail(String email) {
        return jpaRepository.findByEmail(email)
            .map(UsuarioMapper::toDomain);
    }
    
    // Detalhes técnicos FICAM AQUI, não vazam para o domínio
}
```
**Responsabilidades**:
- Implementar interfaces definidas no domínio
- Lidar com tecnologias específicas (JPA, JDBC, MongoDB, etc.)
- Mapear entre modelo de domínio e modelo de persistência
- **NÃO** conter regras de negócio

---

## 🌐 **INTERFACES (Camada de Apresentação)**

### **UsuarioController.java**
```java
@RestController
@RequestMapping("/api/usuarios")
public class UsuarioController {
    private final CriarUsuarioUseCase criarUsuarioUseCase;
    
    // RESPONSABILIDADES:
    // 1. Receber requisições HTTP
    // 2. Validar entrada (formato, tipos)
    // 3. Delegar para casos de uso
    // 4. Formatar resposta HTTP
    
    @PostMapping
    public ResponseEntity<UsuarioResponse> criar(@Valid @RequestBody CriarUsuarioRequest request) {
        // 1. Recebe dados
        // 2. Delega para use case (NÃO contém lógica de negócio)
        UsuarioResponse response = criarUsuarioUseCase.executar(request);
        
        // 3. Formata resposta HTTP
        return ResponseEntity.status(HttpStatus.CREATED).body(response);
    }
    
    @ExceptionHandler(UsuarioJaExistenteException.class)
    public ResponseEntity<ErrorResponse> handleUsuarioDuplicado(UsuarioJaExistenteException ex) {
        return ResponseEntity.status(HttpStatus.CONFLICT)
            .body(new ErrorResponse("Usuário já existe"));
    }
}
```
**Responsabilidades**:
- Adaptar protocolo HTTP para a aplicação
- Validações técnicas (formato JSON, tipos)
- Tratamento de exceções e códigos HTTP
- **NÃO** conter lógica de negócio ou de aplicação

---

### **DTOs (Data Transfer Objects)**
```java
public class CriarUsuarioRequest {
    // RESPONSABILIDADES:
    // 1. Transportar dados entre camadas
    // 2. Validações de formato/tipo
    // 3. Não ter comportamento (apenas getters/setters)
    
    @NotBlank
    private String nome;
    
    @Email
    private String email;
    
    @Size(min = 8)
    private String senha;
    
    // Apenas transporte de dados, SEM lógica de negócio
}
```

---

## 📊 **RESUMO DO FLUXO**

```
1. Controller (interfaces) 
   ↓ recebe requisição HTTP
   ↓ valida formato
   
2. UseCase (application)
   ↓ orquestra o caso de uso
   ↓ chama serviços e repositórios
   
3. Service/Entity (domain)
   ↓ executa regras de negócio
   ↓ valida invariantes
   
4. Repository Interface (domain)
   ↓ define contrato
   
5. Repository Implementation (infrastructure)
   ↓ persiste dados
   
6. Retorna pela mesma cadeia
```

## 🎯 **Princípio Fundamental**

**Dependências apontam SEMPRE para dentro:**
- Infrastructure → Domain ✅
- Application → Domain ✅
- Interfaces → Application → Domain ✅
- Domain → Infrastructure ❌ (NUNCA!)

Isso garante que as **regras de negócio** (domain) não dependam de detalhes técnicos!
