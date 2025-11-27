# 📚 Guia Teórico: Testes Unitários e de Integração

## 🎯 Índice

1. [Visão Geral](#visão-geral)
2. [Testes Unitários](#testes-unitários)
3. [Testes de Integração](#testes-de-integração)
4. [Mocks e Fixtures](#mocks-e-fixtures)
5. [Estrutura de Testes do Projeto](#estrutura-de-testes-do-projeto)
6. [Cobertura de Código](#cobertura-de-código)

---

## 🎯 Visão Geral

Os testes automatizados são fundamentais para garantir a qualidade e confiabilidade do software. Eles verificam se o código funciona conforme esperado e previnem regressões.

### Pirâmide de Testes

```
        /\
       /  \
      / E2E \        ← Poucos testes end-to-end (caros, lentos)
     /--------\
    /----------\
   /  Integração  \  ← Alguns testes de integração (médio custo)
  /----------------\
 /------------------\
/   Testes Unitários  \ ← Muitos testes unitários (baratos, rápidos)
/______________________\
```

---

## 🧪 Testes Unitários

### O que são?

Testes **unitários** verificam unidades individuais de código de forma **isolada**, sem depender de componentes externos ou da aplicação completa.

### Características:

- ✅ **Rápidos**: Executam em milissegundos
- ✅ **Isolados**: Cada teste é independente
- ✅ **Específicos**: Testam uma função/método por vez
- ✅ **Determinísticos**: Sempre produzem o mesmo resultado

### Exemplo no Projeto: `test_crud_unit.py`

```python
class TestCRUDGetProducts:
    """Testes unitários para get_products"""
    
    def test_get_products_vazio(self, db_session):
        """Testa retornar lista vazia quando não há produtos"""
        produtos = crud.get_products(db_session)
        assert produtos == []
        assert isinstance(produtos, list)
```

**O que este teste faz:**
- ✅ Testa **apenas** a função `get_products()`
- ✅ Usa um banco de dados **em memória** (SQLite)
- ✅ Não depende da API HTTP
- ✅ Não depende de outros serviços

### Quando usar Testes Unitários?

- ✅ Testar lógica de negócio isolada
- ✅ Testar funções puras (sem efeitos colaterais)
- ✅ Testar validações e transformações de dados
- ✅ Testar funções CRUD individualmente

---

## 🔗 Testes de Integração

### O que são?

Testes de **integração** verificam se múltiplos componentes do sistema funcionam **juntos** corretamente, simulando o comportamento real da aplicação.

### Características:

- ⏱️ **Mais lentos**: Executam em segundos
- 🔄 **End-to-end**: Testam fluxos completos
- 🌐 **Realistas**: Simulam requisições HTTP reais
- 🎯 **Funcionais**: Testam funcionalidades completas

### Exemplo no Projeto: `teste_api.py`

```python
class TestProdutoEndpoints:
    """Tests for Produto API endpoints"""
    
    def test_criar_produto_sucesso(self, client):
        """Test creating a product successfully"""
        response = client.post(
            "/products/",
            json={
                "nome": "TV",
                "preco": 1999.99,
                "estoque": 10
            }
        )
        assert response.status_code == 201
        data = response.json()
        assert data["nome"] == "TV"
```

**O que este teste faz:**
- ✅ Testa o **endpoint completo** `/products/`
- ✅ Simula uma **requisição HTTP real** (POST)
- ✅ Testa toda a **cadeia**: Router → CRUD → Database
- ✅ Verifica a **resposta HTTP completa**

### Quando usar Testes de Integração?

- ✅ Testar endpoints da API
- ✅ Testar fluxos completos de negócio
- ✅ Testar integração entre camadas (Router → Service → Database)
- ✅ Verificar comportamentos end-to-end

---

## 🎭 Mocks e Fixtures

### O que são Mocks?

**Mocks** são objetos falsos que simulam o comportamento de dependências externas, permitindo testar código isoladamente.

### Quando usar Mocks?

- 🔌 Simular chamadas a APIs externas
- 💾 Simular acesso a banco de dados
- 📧 Simular envio de emails
- 🌐 Simular serviços externos

### Exemplo no Projeto: `test_main.py`

```python
def test_health_check_com_banco_desconectado(self):
    """Testa health check quando o banco está desconectado"""
    from unittest.mock import patch
    from catalogo_api.main import health_check
    from catalogo_api.database import engine
    
    # Mock para simular erro de conexão
    def mock_connect_side_effect(*args, **kwargs):
        raise Exception("Database connection failed")
    
    # Patch do engine.connect no módulo database
    with patch.object(engine, 'connect', side_effect=mock_connect_side_effect):
        result = health_check()
        
        assert result["status"] == "unhealthy"
        assert result["database"] == "disconnected"
```

**O que este mock faz:**
- ✅ **Substitui** a função `engine.connect()` por uma função falsa
- ✅ Simula um **erro de conexão** sem realmente tentar conectar
- ✅ Permite testar o **caso de erro** sem precisar quebrar o banco
- ✅ Garante que o teste é **determinístico**

### O que são Fixtures?

**Fixtures** são funções que preparam o ambiente de teste, criando dados ou configurações necessárias antes de cada teste.

### Exemplo no Projeto: `conftest.py`

```python
@pytest.fixture(scope="function")
def client():
    """Create a TestClient with a fresh in-memory database"""
    engine = create_engine(
        "sqlite:///:memory:",
        connect_args={"check_same_thread": False},
        poolclass=StaticPool,
    )
    Base.metadata.create_all(bind=engine)
    
    # Override the get_db dependency
    TestingSessionLocal = sessionmaker(bind=engine)
    
    def override_get_db():
        try:
            db = TestingSessionLocal()
            yield db
        finally:
            db.close()
    
    app.dependency_overrides[get_db] = override_get_db
    
    client = TestClient(app)
    yield client
    
    # Cleanup
    Base.metadata.drop_all(bind=engine)
    app.dependency_overrides.clear()
```

**O que esta fixture faz:**
- ✅ Cria um **banco de dados em memória** para cada teste
- ✅ Configura o **TestClient** do FastAPI
- ✅ **Substitui** as dependências (get_db) por versões de teste
- ✅ **Limpa** tudo após o teste (cleanup)

---

## 📁 Estrutura de Testes do Projeto

### Organização dos Arquivos

```
testes/
├── conftest.py              # Fixtures compartilhadas
├── test_crud_unit.py        # Testes unitários das funções CRUD
├── teste_api.py            # Testes de integração dos endpoints
├── test_main.py            # Testes das rotas principais
├── test_routers.py         # Testes unitários dos routers
├── test_schemas.py         # Testes dos validadores Pydantic
├── test_database.py        # Testes de configuração do banco
└── test_conexao_banco.py   # Testes de conexão
```

### Diferenças Principais

| Aspecto | Testes Unitários | Testes de Integração |
|---------|------------------|---------------------|
| **Arquivo** | `test_crud_unit.py` | `teste_api.py` |
| **Testa** | Funções isoladas | Endpoints completos |
| **Usa HTTP?** | ❌ Não | ✅ Sim (TestClient) |
| **Banco de Dados** | SQLite em memória | SQLite em memória |
| **Velocidade** | ⚡ Muito rápido | ⏱️ Mais lento |
| **Mocks** | Raramente | Ocasionalmente |

---

## 🔍 Comparação Detalhada

### Teste Unitário vs. Teste de Integração

#### Exemplo: Criar Produto

**Teste Unitário** (`test_crud_unit.py`):
```python
def test_create_product_sucesso(self, db_session):
    """Testa criar um produto com sucesso"""
    produto_data = schemas.CriarProduto(
        nome="Novo Produto",
        preco=25.50,
        estoque=15
    )
    
    produto_criado = crud.create_product(db_session, produto_data)
    
    assert produto_criado.nome == "Novo Produto"
    assert produto_criado.preco == 25.50
```

**Características:**
- ✅ Chama a função **diretamente**: `crud.create_product()`
- ✅ Passa os dados como **objeto Python**
- ✅ Não usa HTTP
- ✅ Testa apenas a lógica do CRUD

**Teste de Integração** (`teste_api.py`):
```python
def test_criar_produto_sucesso(self, client):
    """Test creating a product successfully"""
    response = client.post(
        "/products/",
        json={
            "nome": "TV",
            "preco": 1999.99,
            "estoque": 10
        }
    )
    assert response.status_code == 201
    data = response.json()
    assert data["nome"] == "TV"
```

**Características:**
- ✅ Usa **requisição HTTP**: `client.post()`
- ✅ Passa dados como **JSON**
- ✅ Testa toda a cadeia: Router → Validação → CRUD → Database → Resposta
- ✅ Verifica **código HTTP** e formato da resposta

---

## 📊 Cobertura de Código

### O que é?

**Cobertura de código** mede quantas linhas, funções ou branches do código foram executadas pelos testes.

### Tipos de Cobertura

1. **Cobertura de Linhas**: Quantas linhas foram executadas
2. **Cobertura de Funções**: Quantas funções foram chamadas
3. **Cobertura de Branches**: Quantos caminhos condicionais foram testados

### Meta do Projeto

- 🎯 **Meta**: 90% de cobertura
- 📈 **Atual**: 74% → 90%+ (após novos testes)

### Como medir?

```bash
poetry run pytest testes/ \
    --cov=catalogo_api \
    --cov-report=html:htmlcov \
    --cov-report=term-missing
```

### Relatório de Cobertura

O relatório mostra:
- ✅ Funções com **100%** de cobertura
- ⚠️ Funções com cobertura **parcial**
- ❌ Funções com **0%** de cobertura

---

## 🎓 Resumo para Apresentação

### Testes Unitários
- ✅ Testam **funções isoladas**
- ✅ São **rápidos** e **determinísticos**
- ✅ Usam **fixtures** para preparar dados
- ✅ **Raramente** usam mocks (apenas para casos especiais)

### Testes de Integração
- ✅ Testam **endpoints completos**
- ✅ Simulam **requisições HTTP reais**
- ✅ Testam toda a **cadeia de componentes**
- ✅ Usam **TestClient** do FastAPI

### Mocks
- ✅ Usados para **simular erros** ou dependências externas
- ✅ Permitem testar **casos extremos** sem afetar o sistema
- ✅ Tornam testes **determinísticos** e **isolados**

### Fixtures
- ✅ Preparam o **ambiente de teste**
- ✅ Criam **dados de teste** isolados
- ✅ Garantem **limpeza** após cada teste
- ✅ São **reutilizáveis** entre testes

---

## 🔑 Pontos-Chave para Apresentação

1. **Testes Unitários** são a base da pirâmide - muitos, rápidos, isolados
2. **Testes de Integração** verificam se tudo funciona junto
3. **Mocks** simulam dependências externas quando necessário
4. **Fixtures** preparam e limpam o ambiente de teste
5. **Cobertura** mede quantos testes temos, mas qualidade > quantidade
6. Ambos os tipos são **complementares** e **necessários**

---

## 📚 Referências

- [Pytest Documentation](https://docs.pytest.org/)
- [FastAPI Testing](https://fastapi.tiangolo.com/tutorial/testing/)
- [Python unittest.mock](https://docs.python.org/3/library/unittest.mock.html)
- [Coverage.py](https://coverage.readthedocs.io/)

