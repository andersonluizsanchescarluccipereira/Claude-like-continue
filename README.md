# 🤖 Demo Claude-like

Um projeto completo de demonstração de um sistema Claude-like (similar ao Claude da Anthropic) que combina um backend Java moderno com o motor de inferência de LLM **llama.cpp**, permitindo executar modelos de linguagem de forma local e eficiente.
Observação vai precisar baixa llama.cpp e  modelo `qwen2.5-coder-1.5b-instruct-q4_k_m.gguf`

## 📋 Visão Geral do Projeto

Este é um projeto enterprise-grade que implementa uma arquitetura de ponta para um assistente de IA local, integrando:

- **Backend em Java 21** com Spring Boot 3 seguindo Arquitetura Hexagonal
- **llama.cpp**: Motor C/C++ de ponta para inferência otimizada de modelos LLM
- **Configuração de Continue IDE** com agentes IA especializados
- **Modelos GGUF** pré-configurados para execução local
- **DDD (Domain-Driven Design)** e **Clean Architecture**
- **Boas práticas de desenvolvimento** com foco em segurança e performance

---

## 📁 Estrutura do Projeto

```
demo-claude-like/
├── 📄 pom.xml                          # Configuração Maven para o projeto Java
├── 📂 src/                             # Código-fonte Java
│   ├── main/
│   │   ├── java/                       # Classes Java do projeto principal
│   │   └── resources/                  # Arquivos de recursos da aplicação
│   └── test/
│       └── java/                       # Testes unitários e de integração
│
├── 📂 llama.cpp/                      # Submodule do motor de inferência LLM
│   ├── src/                            # Código-fonte C/C++ do llama.cpp
│   ├── build/                          # Artefatos compilados (CMake)
│   ├── common/                         # Utilitários compartilhados (sampling, logging, chat)
│   ├── examples/                       # Exemplos de uso e scripts
│   ├── ggml/                           # Biblioteca GGML para operações tensor
│   ├── gguf-py/                        # Ferramentas Python para formato GGUF
│   ├── cmake/                          # Configurações CMake para diferentes plataformas
│   ├── docs/                           # Documentação técnica
│   ├── include/                        # Headers C/C++ públicos
│   ├── tests/                          # Testes do llama.cpp
│   ├── models/                         # Modelos pré-treinados
│   ├── grammars/                       # Gramáticas GBNF para geração estruturada
│   ├── scripts/                        # Scripts utilitários
│   ├── CMakeLists.txt                  # Build principal
│   ├── Makefile                        # Build alternativo
│   ├── README.md                       # Documentação llama.cpp
│   ├── requirements.txt                # Dependências Python
│   ├── pyproject.toml                  # Configuração Poetry Python
│   └── [Conversão e ferramentas de modelo]
│       ├── convert_hf_to_gguf.py       # Converte modelos HF para GGUF
│       ├── convert_llama_ggml_to_gguf.py
│       └── convert_lora_to_gguf.py
│
├── 📂 models/                          # Modelos de IA locais
│   └── qwen2.5-coder-1.5b-instruct-q4_k_m.gguf  # Modelo Qwen 2.5 Coder 1.5B quantizado
│
├── 📂 .continue/                       # ✨ Configuração Continue IDE (Pastas Ocultas)
│   ├── config.yaml                     # Configuração do modelo IA local e providers
│   ├── agents/                         # Agentes IA especializados
│   │   ├── architect.md                # Agente Arquiteto: Design e SOLID
│   │   ├── debugger.md                 # Agente Debug: Análise de problemas
│   │   └── reviewer.md                 # Agente Revisor: Qualidade de código
│   ├── context/                        # Contextos do projeto
│   │   ├── project.md                  # Stack e arquitetura do projeto
│   │   ├── create-usecase.md           # Guidelines para criar use cases
│   │   ├── debug-error.md              # Abordagem de debugging
│   │   └── review-pr.md                # Critérios de revisão PR
│   ├── prompts/                        # Instruções para IA
│   │   ├── architecture.md             # Princípios de arquitetura
│   │   ├── clean-code.md               # Padrões de código limpo
│   │   └── security.md                 # Boas práticas de segurança
│   ├── rules/                          # Regras de codificação
│   │   ├── architecture.md             # Regras arquiteturais
│   │   ├── java.md                     # Padrões Java específicos
│   │   └── security.md                 # Regras de segurança
│   ├── skills/                         # Skills/especialidades
│   │   ├── java.md                     # Habilidades Java
│   │   ├── spring.md                   # Habilidades Spring Boot
│   │   └── testing.md                  # Habilidades de testes
│   └── spec/                           # Especificações do projeto
│
├── 📂 .idea/                           # Configurações IntelliJ IDEA (Pasta Oculta)
│   ├── compiler.xml
│   ├── encodings.xml
│   ├── jarRepositories.xml
│   ├── misc.xml
│   ├── vcs.xml
│   └── workspace.xml
│
├── 📂 .mvn/                            # Maven Wrapper (Pasta Oculta)
│   └── (Arquivo vazio ou wrapper scripts)
│
├── 📂 .git/                            # Repositório Git (Pasta Oculta)
│   └── (Histórico de versionamento)
│
├── 📄 .gitignore                       # Padrões de exclusão Git
├── 📄 .gitmodules                      # Configuração de submodules (llama.cpp)
└── 📄 .editorconfig                    # Configuração de editor compartilhada
```

---

## 🛠️ Stack Tecnológico

### Backend Java
| Tecnologia | Versão | Propósito |
|-----------|--------|----------|
| **Java** | 21 | Linguagem principal |
| **Spring Boot** | 3.x | Framework web e DI |
| **Maven** | 3.x | Gerenciador de dependências e build |
| **PostgreSQL** | 15+ | Banco de dados relacional |
| **Docker** | Mais recente | Containerização |

### Motor de Inferência
| Componente | Tipo | Propósito |
|-----------|------|----------|
| **llama.cpp** | C/C++ | Motor de inferência LLM otimizado |
| **GGML** | C++ | Biblioteca de operações tensor |
| **GGUF** | Formato | Formato universal de modelo quantizado |
| **GBNF Grammars** | Formato | Gramáticas para geração estruturada |

### Modelos de IA
| Modelo | Tamanho | Quantização | Uso |
|--------|--------|-------------|-----|
| **Qwen 2.5 Coder 1.5B** | 1.5B params | Q4_K_M (4-bit) | Autocompletar e assistência de código |

---

## 🏗️ Arquitetura

### Princípios Arquiteturais

O projeto segue múltiplos padrões arquiteturais consolidados:

#### 1. **Arquitetura Hexagonal (Ports & Adapters)**
```
Domain (Núcleo)
    ↑
    ├── Application Layer
    │   ├── Use Cases
    │   └── DTOs
    │
    ├── Infrastructure Layer
    │   ├── Repositories
    │   ├── External Services
    │   └── Persistence
    │
    └── Adapters
        ├── Controllers (HTTP)
        ├── Event Handlers
        └── CLI
```

#### 2. **Domain-Driven Design (DDD)**
- **Entidades**: Objetos com identidade e ciclo de vida
- **Value Objects**: Objetos sem identidade, imutáveis
- **Agregados**: Grupos coesos de entidades
- **Repositórios**: Abstração de persistência
- **Serviços de Domínio**: Lógica de negócio complexa
- **Events de Domínio**: Mudanças importantes capturadas

#### 3. **Clean Architecture**
Separação clara de responsabilidades:

```
┌─────────────────────────────────────┐
│        Frameworks & Tools            │
│   (Spring, JPA, Controllers)         │
│─────────────────────────────────────│
│        Interface Adapters            │
│   (Controllers, Presenters, Gateways)│
│─────────────────────────────────────│
│      Application Services            │
│   (Use Cases, DTOs)                  │
│─────────────────────────────────────│
│      Business Rules (Domain)         │
│   (Entities, Value Objects, Services)│
└─────────────────────────────────────┘
```

#### 4. **Princípios SOLID**

- **S**ingle Responsibility: Cada classe tem uma única razão para mudar
- **O**pen/Closed: Aberto para extensão, fechado para modificação
- **L**iskov Substitution: Subtipos podem substituir seus tipos base
- **I**nterface Segregation: Clientes não devem depender de interfaces que não usam
- **D**ependency Inversion: Depender de abstrações, não de implementações concretas

### Estrutura de Pastas (Esperada)

```
src/main/java/br/com/ads/demo/
├── domain/                          # Domínio (Sem dependências de framework)
│   ├── model/                       # Entidades e Value Objects
│   ├── service/                     # Serviços de domínio
│   ├── repository/                  # Interfaces de repositório (portas)
│   └── event/                       # Eventos de domínio
│
├── application/                     # Camada de aplicação
│   ├── usecase/                     # Use cases (orquestração de domínio)
│   ├── dto/                         # DTOs imutáveis (Records)
│   └── port/                        # Interfaces para adaptadores
│
├── infrastructure/                  # Implementações concretas
│   ├── persistence/                 # Implementações de repositório
│   ├── config/                      # Configurações Spring
│   └── external/                    # Integrações externas
│
└── adapter/                         # Camada de adaptação
    ├── http/                        # Controllers REST
    ├── cli/                         # Interfaces de linha de comando
    └── event/                       # Listeners de evento
```

---

## 🚀 Começando

### Pré-requisitos

```bash
# Verificar Java 21+
java -version

# Verificar Maven 3.8+
mvn -version

# Opcional: Docker para containerização
docker --version
```

### Configuração de Desenvolvimento

#### 1. **Clonar o Repositório**
```bash
git clone <repository-url>
cd demo-claude-like
git submodule update --init --recursive  # Atualiza llama.cpp
```

#### 2. **Compilar o Projeto Java**
```bash
# Build completo
mvn clean install

# Apenas compilar (sem testes)
mvn clean compile

# Executar testes
mvn test

# Build em paralelo
mvn -T 1C clean install
```

#### 3. **Configurar Continue IDE**

Se você usa VS Code/JetBrains com Continue:

```bash
# Continue automaticamente detectará .continue/config.yaml
# A configuração já está pronta com:
# - Modelo: Qwen 2.5 Coder (local)
# - API Base: http://localhost:8080/v1
# - Agentes: Arquiteto, Debugger, Revisor
```

#### 4. **Executar llama.cpp Server (Inferência Local)**

```bash
# Navegar para o diretório llama.cpp
cd llama.cpp

# Compilar (se necessário)
mkdir -p build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
cmake --build . --config Release --target llama-server

# Executar o servidor
./bin/llama-server \
  -m ../../../models/qwen2.5-coder-1.5b-instruct-q4_k_m.gguf \
  --port 8080 \
  --ctx-size 2048 \
  -c 512

# Ou usar make (mais simples)
cd llama.cpp
make llama-server
./llama-server -m ../../models/qwen2.5-coder-1.5b-instruct-q4_k_m.gguf --port 8080
```

#### 5. **Executar a Aplicação Spring Boot**

```bash
# Terminal separado
cd /Users/andersonluizpereira/java/demo-claude-like

# Build e execução
mvn spring-boot:run

# Ou executar via IDE (F5 em VS Code, Shift+F10 em IntelliJ)
```

---

## 📚 Componentes Principais

### 1. **llama.cpp - Motor de Inferência**

O llama.cpp é um motor C/C++ altamente otimizado para execução de Large Language Models.

**Recursos:**
- ✅ Implementação pura C/C++ sem dependências pesadas
- ✅ Suporte a Apple Silicon (Metal, Accelerate, NEON)
- ✅ Suporte a GPUs (CUDA, HIP, Metal)
- ✅ Otimizações CPU (AVX, AVX2, AVX512, AMX)
- ✅ Quantização 1-bit até 8-bit
- ✅ Servidor REST com API OpenAI-compatible
- ✅ Suporte a Grammars GBNF para geração estruturada
- ✅ Múltiplos modelos: LLaMA, Qwen, Mistral, Phi, etc.

**API de Exemplo:**
```bash
# Chat completions (compatível com OpenAI)
curl http://localhost:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "local",
    "messages": [{"role": "user", "content": "Olá!"}],
    "temperature": 0.7
  }'

# Completions simples
curl http://localhost:8080/v1/completions \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "Hello ",
    "max_tokens": 100
  }'

# Com Grammar (geração JSON estruturada)
curl http://localhost:8080/v1/completions \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "Generate JSON: ",
    "grammar": "<JSON grammar GBNF>",
    "max_tokens": 200
  }'
```

### 2. **Backend Spring Boot**

Implementa a lógica de negócio com integração ao llama.cpp.

**Componentes esperados:**
- Controllers REST para ChatGPT-like API
- Serviços de domínio para lógica de IA
- Repositórios para persistência
- Conversores DTO
- Configuração de integração com llama.cpp
- Validação e tratamento de erros

### 3. **Continue IDE Configuration**

**Agentes Especializados:**

#### 🏛️ Architect Agent
```yaml
Responsabilidades:
- Design de arquitetura hexagonal
- Aplicar SOLID
- DDD e Clean Architecture
- Padrões de segurança
```

#### 🐛 Debugger Agent
```yaml
Responsabilidades:
- Análise de stack traces
- Detecção de race conditions
- Comportamento da JVM
- Memory leaks e concorrência
```

#### 👁️ Reviewer Agent
```yaml
Responsabilidades:
- Legibilidade do código
- Coupling e complexidade
- Segurança
- Performance
- Testabilidade
```

---

## 🔐 Guia de Segurança

O projeto implementa boas práticas de segurança:

### Camada de Aplicação
```java
// ✅ CORRETO: Validação de entrada
public record CreateMessageRequest(
    @NotBlank String content,
    @Min(1) @Max(32000) Integer maxTokens
) {}

// ❌ EVITAR: Aceitar dados sem validação
```

### Logs Seguros
```java
// ✅ CORRETO: Nunca logar dados sensíveis
logger.info("User {} logged in", userId);

// ❌ EVITAR: Logar senhas ou tokens
logger.info("Auth token: {}", authToken);
```

### Proteção de Segredos
```yaml
# .env ou application-prod.properties
LLAMA_API_KEY=${LLAMA_API_KEY}
DB_PASSWORD=${DB_PASSWORD}
```

---

## 🧪 Testes

### Estratégia de Testes

```
┌─────────────────────────────────────┐
│   End-to-End Tests (Raro)           │
│   (Integração com llama.cpp)        │
├─────────────────────────────────────┤
│   Integration Tests (Camada adapter)│
│   (Controllers, Repositories)       │
├─────────────────────────────────────┤
│   Unit Tests (Domínio)              │
│   (Entities, Services)              │
└─────────────────────────────────────┘
```

### Executar Testes

```bash
# Todos os testes
mvn test

# Apenas testes de unidade
mvn test -Dtest="*UnitTest"

# Apenas testes de integração
mvn test -Dtest="*IntegrationTest"

# Com cobertura de código
mvn test jacoco:report

# Teste específico
mvn test -Dtest=ChatServiceTest
```

---

## 📊 Modelos de IA Disponíveis

### Qwen 2.5 Coder 1.5B
| Propriedade | Valor |
|------------|-------|
| **Tamanho** | 1.5 bilhões de parâmetros |
| **Arquivo** | `qwen2.5-coder-1.5b-instruct-q4_k_m.gguf` |
| **Quantização** | Q4_K_M (4-bit, ~1.2 GB) |
| **Uso** | Code completion, código generation |
| **Contexto** | ~2048 tokens |
| **RAM Mínima** | 2-4 GB |

### Como Adicionar Novos Modelos

1. **Converter modelo HF para GGUF:**
```bash
cd llama.cpp
python3 convert_hf_to_gguf.py \
  /path/to/hf/model \
  --outfile ./models/my-model.gguf
```

2. **Quantizar modelo:**
```bash
./llama-quantize ./models/my-model.gguf ./models/my-model-q4.gguf Q4_K_M
```

3. **Atualizar configuração Continue:**
```yaml
# .continue/config.yaml
models:
  - name: my-model
    provider: openai
    model: ../models/my-model-q4.gguf
    apiBase: http://localhost:8080/v1
```

---

## 🔧 Configuração de Ambiente

### application.properties (Spring Boot)
```properties
# Server
server.port=8080
server.servlet.context-path=/api

# Logging
logging.level.root=INFO
logging.level.br.com.ads=DEBUG

# Database
spring.datasource.url=jdbc:postgresql://localhost:5432/demo_claude
spring.datasource.username=postgres
spring.datasource.password=${DB_PASSWORD}

# JPA
spring.jpa.hibernate.ddl-auto=validate
spring.jpa.show-sql=false
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQL15Dialect

# llama.cpp Integration
llama.api.url=http://localhost:8080/v1
llama.api.timeout=30s
llama.default.model=local
llama.default.temperature=0.7
llama.default.max-tokens=2048
```

---

## 📈 Performance & Otimizações

### Dicas para Otimizar

1. **Quantização Apropriada:**
   - Q4_K_M: Boa qualidade, ~4-5 GB (recomendado)
   - Q5_K_M: Melhor qualidade, ~5-6 GB
   - Q8_0: Qualidade máxima, ~8-10 GB
   - IQ4_XS: Compressão máxima, ~1-2 GB (mais rápido)

2. **Batch Size:**
```yaml
# .continue/config.yaml
llama:
  batch-size: 128  # Aumentar para melhor throughput
  threads: 8       # Número de threads físicas
```

3. **Cache e Context Window:**
```bash
./llama-server \
  -m model.gguf \
  -c 2048 \           # Context size
  -b 128 \            # Batch size
  -t 8 \              # Threads
  --mlock             # Memory lock (mais rápido)
```

---

## 🌐 Integração Contínua

### GitHub Actions (Expected)
Arquivos em `.github/workflows/`:

```yaml
# build.yml: Compilação e testes
# security.yml: Análise de segurança
# docker.yml: Build e push de imagem Docker
```

### Pre-commit Hooks (.git/hooks/)
```bash
# Executado antes de commit
- Verificar formatação de código
- Rodar testes rápidos
- Analisar segurança
```

---

## 📖 Documentação Adicional

### Arquivos de Referência no Projeto

| Arquivo | Conteúdo |
|---------|----------|
| `llama.cpp/README.md` | Documentação completa do llama.cpp |
| `llama.cpp/docs/build.md` | Guia de build e compilação |
| `llama.cpp/docs/cuda-fedora.md` | Configuração CUDA |
| `llama.cpp/docs/docker.md` | Containerização |
| `llama.cpp/docs/android.md` | Deploy em Android |
| `.continue/agents/*.md` | Perfis dos agentes IA |
| `.continue/prompts/*.md` | Guias de estilo e arquitetura |

---

## 🚢 Deploy

### Docker Compose (Esperado)

```yaml
# docker-compose.yml
services:
  postgres:
    image: postgres:15
    ports:
      - "5432:5432"
    environment:
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: demo_claude

  llama-server:
    build: ./llama.cpp
    ports:
      - "8080:8080"
    volumes:
      - ./models:/models
    command: >
      ./llama-server 
      -m /models/qwen2.5-coder-1.5b-instruct-q4_k_m.gguf
      --port 8080

  api:
    build: .
    ports:
      - "8081:8080"
    depends_on:
      - postgres
      - llama-server
    environment:
      LLAMA_API_URL: http://llama-server:8080/v1
      DB_URL: jdbc:postgresql://postgres:5432/demo_claude
```

**Executar:**
```bash
docker-compose up -d
```

---

## 🤝 Contribuindo

### Workflow de Desenvolvimento

1. **Criar branch:**
   ```bash
   git checkout -b feature/my-feature
   ```

2. **Seguir guias de código:**
   - `.continue/prompts/architecture.md`
   - `.continue/rules/java.md`
   - `.continue/skills/testing.md`

3. **Usar agentes Continue:**
   - `/architect` - Revisar design
   - `/debugger` - Ajudar com bugs
   - `/reviewer` - Verificar qualidade

4. **Commit e Push:**
   ```bash
   git add .
   git commit -m "feat: descrição da feature"
   git push origin feature/my-feature
   ```

5. **Criar Pull Request**

---

## 📞 Contato & Suporte

### Recursos Úteis

- **llama.cpp GitHub**: https://github.com/ggml-org/llama.cpp
- **Qwen Models**: https://huggingface.co/Qwen
- **GGUF Format**: (Documentação no llama.cpp/gguf-py)
- **Spring Boot Docs**: https://spring.io/projects/spring-boot
- **SOLID Principles**: https://en.wikipedia.org/wiki/SOLID
- **DDD**: https://www.domainlanguage.com/ddd/

---

## 📄 Licença

Este projeto contém múltiplas licenças:

- **Código Java**: [Definir licença]
- **llama.cpp**: MIT License
- **Modelos**: Verificar licença específica do modelo (geralmente CC0 ou CC-BY)

---

## 🎯 Roadmap

- [ ] API GraphQL alternativa
- [ ] Fine-tuning local de modelos
- [ ] Suporte a múltiplos modelos simultâneos
- [ ] Cache de respostas/embeddings
- [ ] Monitoring e métricas (Prometheus)
- [ ] Rate limiting e autenticação
- [ ] WebSocket para streaming
- [ ] Interface web (Next.js/React)
- [ ] Documentação OpenAPI/Swagger
- [ ] Testes de carga e performance

---

**Última atualização: Maio 2026** 🚀

Desenvolvido com ❤️ usando Java 21, Spring Boot 3, llama.cpp e Continue IDE.

