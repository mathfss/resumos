# 🎤 Slides: Testes Unitários vs. Integração

---

## Slide 1: O que são Testes Automatizados?

### Definição
- ✅ Verificam se o código funciona conforme esperado
- ✅ Previnem regressões (bugs que voltam)
- ✅ Aumentam confiança nas mudanças
- ✅ Documentam o comportamento esperado

### Tipos Principais
1. 🧪 **Testes Unitários**
2. 🔗 **Testes de Integração**
3. 🌐 **Testes End-to-End**

---

## Slide 2: Pirâmide de Testes

```
        /\
       /  \
      / E2E \        ← Poucos (caros, lentos)
     /--------\
    /----------\
   /  Integração  \  ← Alguns (médio custo)
  /----------------\
 /------------------\
/   Testes Unitários  \ ← Muitos (baratos, rápidos)
/______________________\
```

### Princípio
- **Base larga**: Muitos testes unitários
- **Topo estreito**: Poucos testes E2E
- **Meio**: Alguns testes de integração

---

## Slide 3: Testes Unitários

### Características
- ⚡ **Rápidos**: Milissegundos
- 🎯 **Isolados**: Testam uma função por vez
- 🔒 **Determinísticos**: Sempre mesmo resultado
- 🚫 **Sem dependências externas**

### O que testam?
- Funções isoladas
- Lógica de negócio pura
- Validações e transformações

---

## Slide 4: Exemplo de Teste Unitário

```python
def test_get_products_vazio(self, db_session):
    """Testa retornar lista vazia quando não há produtos"""
    produtos = crud.get_products(db_session)
    assert produtos == []
```

### O que faz?
- ✅ Testa **apenas** `get_products()`
- ✅ Usa banco **em memória**
- ✅ **Não usa HTTP**
- ✅ Rápido e isolado

**Arquivo**: `test_crud_unit.py`

---

## Slide 5: Testes de Integração

### Características
- ⏱️ **Mais lentos**: Segundos
- 🔄 **End-to-end**: Fluxos completos
- 🌐 **Realistas**: Requisições HTTP reais
- 🎯 **Funcionais**: Testam funcionalidades

### O que testam?
- Endpoints completos
- Integração entre camadas
- Comportamentos end-to-end

---

## Slide 6: Exemplo de Teste de Integração

```python
def test_criar_produto_sucesso(self, client):
    """Test creating a product successfully"""
    response = client.post(
        "/products/",
        json={"nome": "TV", "preco": 1999.99}
    )
    assert response.status_code == 201
    assert response.json()["nome"] == "TV"
```

### O que faz?
- ✅ Testa **endpoint completo** `/products/`
- ✅ Simula **requisição HTTP real**
- ✅ Testa **toda a cadeia**: Router → CRUD → DB
- ✅ Verifica **resposta HTTP**

**Arquivo**: `teste_api.py`

---

## Slide 7: Comparação Direta

| Aspecto | Unitário | Integração |
|---------|----------|------------|
| **Velocidade** | ⚡ Muito rápido | ⏱️ Mais lento |
| **Isolamento** | 🔒 Totalmente isolado | 🔗 Integrado |
| **HTTP** | ❌ Não | ✅ Sim |
| **Banco** | SQLite memória | SQLite memória |
| **Escopo** | 1 função | Endpoint completo |

---

## Slide 8: O que são Mocks?

### Definição
Objetos **falsos** que simulam comportamento de dependências externas

### Quando usar?
- 🔌 APIs externas
- 💾 Banco de dados (casos especiais)
- 📧 Serviços externos (email, SMS)
- 🌐 Serviços de terceiros

### Por que usar?
- ✅ Testar **casos de erro** sem quebrar sistema
- ✅ Testes **determinísticos**
- ✅ **Isolamento** completo

---

## Slide 9: Exemplo de Mock

```python
def test_health_check_com_banco_desconectado(self):
    """Testa health check quando banco está desconectado"""
    
    # Mock: Simula erro de conexão
    def mock_connect_side_effect(*args, **kwargs):
        raise Exception("Database connection failed")
    
    with patch.object(engine, 'connect', 
                     side_effect=mock_connect_side_effect):
        result = health_check()
        assert result["status"] == "unhealthy"
```

### O que faz?
- ✅ **Substitui** `engine.connect()` por função falsa
- ✅ Simula **erro** sem realmente conectar
- ✅ Testa **caso extremo** de forma segura

---

## Slide 10: O que são Fixtures?

### Definição
Funções que **preparam o ambiente** de teste antes de cada teste

### Responsabilidades
- 📦 **Criar** dados de teste
- 🔧 **Configurar** ambiente
- 🧹 **Limpar** após teste
- ♻️ **Reutilizar** entre testes

---

## Slide 11: Exemplo de Fixture

```python
@pytest.fixture(scope="function")
def client():
    """Cria TestClient com banco em memória"""
    # 1. Cria banco em memória
    engine = create_engine("sqlite:///:memory:")
    Base.metadata.create_all(bind=engine)
    
    # 2. Configura TestClient
    client = TestClient(app)
    
    # 3. Limpa após teste
    yield client
    Base.metadata.drop_all(bind=engine)
```

### O que faz?
- ✅ Cria **banco de dados** isolado
- ✅ Configura **TestClient** do FastAPI
- ✅ **Limpa** tudo após o teste

---

## Slide 12: Estrutura do Projeto

```
testes/
├── conftest.py           # Fixtures compartilhadas
├── test_crud_unit.py     # Testes unitários CRUD
├── teste_api.py         # Testes de integração
├── test_main.py         # Testes das rotas
├── test_routers.py      # Testes unitários routers
└── test_schemas.py      # Testes de validação
```

### Organização
- 📁 **Unitários**: `test_*_unit.py`
- 📁 **Integração**: `teste_api.py`
- 📁 **Compartilhado**: `conftest.py`

---

## Slide 13: Cobertura de Código

### O que é?
Mede **quantas linhas/funções** do código foram executadas pelos testes

### Meta do Projeto
- 🎯 **Meta**: 90%
- 📈 **Atual**: 74% → 90%+ ✅

### Tipos
1. **Linhas**: Quantas linhas executadas
2. **Funções**: Quantas funções chamadas
3. **Branches**: Quantos caminhos testados

---

## Slide 14: Resumo

### Testes Unitários
- ✅ Funções isoladas
- ✅ Rápidos e determinísticos
- ✅ Base da pirâmide

### Testes de Integração
- ✅ Endpoints completos
- ✅ Requisições HTTP reais
- ✅ Fluxos end-to-end

### Mocks
- ✅ Simulam dependências
- ✅ Testam casos extremos
- ✅ Garantem isolamento

### Fixtures
- ✅ Preparam ambiente
- ✅ Garantem limpeza
- ✅ Reutilizáveis

---

## Slide 15: Por que Importa?

### Benefícios
1. 🐛 **Detecta bugs** antes da produção
2. 🔒 **Confiança** em mudanças
3. 📚 **Documentação** viva do código
4. ⚡ **Desenvolvimento** mais rápido
5. 🎯 **Qualidade** garantida

### Resultado
✅ **90%+ de cobertura**
✅ **52 testes passando**
✅ **Código confiável**

---

## 🎯 Perguntas Frequentes

### Quando usar cada tipo?

**Unitário**: Lógica isolada, validações, transformações
**Integração**: Endpoints, fluxos completos, interações entre componentes

### Quantos testes fazer?

**Unidade**: Muitos (cada função)
**Integração**: Alguns (cada endpoint/funcionalidade)

### Mocks são obrigatórios?

**Não**, mas úteis para:
- Simular erros
- Testar casos extremos
- Isolar dependências externas

