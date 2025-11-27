# 📋 Resumo Executivo: Testes Unitários vs. Integração

## 🎯 Diferença Principal

| **Testes Unitários** | **Testes de Integração** |
|---------------------|-------------------------|
| Testam **funções isoladas** | Testam **endpoints completos** |
| Chamam função **diretamente** | Fazem **requisições HTTP** |
| Arquivo: `test_crud_unit.py` | Arquivo: `teste_api.py` |
| ⚡ Rápidos (ms) | ⏱️ Mais lentos (s) |

---

## 🧪 Testes Unitários

### O que são?
Testam uma **função isolada**, sem depender de outros componentes.

### Exemplo Real:

```python
# test_crud_unit.py
def test_create_product_sucesso(self, db_session):
    produto_data = schemas.CriarProduto(
        nome="Novo Produto", preco=25.50, estoque=15
    )
    # Chama a função DIRETAMENTE
    produto = crud.create_product(db_session, produto_data)
    assert produto.nome == "Novo Produto"
```

### Características:
- ✅ Não usa HTTP
- ✅ Usa banco em memória
- ✅ Rápido e isolado
- ✅ Testa lógica pura

---

## 🔗 Testes de Integração

### O que são?
Testam **endpoints completos**, simulando requisições HTTP reais.

### Exemplo Real:

```python
# teste_api.py
def test_criar_produto_sucesso(self, client):
    # Faz requisição HTTP REAL
    response = client.post(
        "/products/",
        json={"nome": "TV", "preco": 1999.99, "estoque": 10}
    )
    assert response.status_code == 201
    assert response.json()["nome"] == "TV"
```

### Características:
- ✅ Usa HTTP (TestClient)
- ✅ Testa toda a cadeia: Router → CRUD → Database
- ✅ Verifica resposta HTTP completa
- ✅ Mais realista

---

## 🎭 Mocks - Quando Usar?

### O que são?
Objetos **falsos** que simulam dependências externas.

### Quando usar?
- Simular **erros** sem quebrar sistema
- Testar **casos extremos**
- Isolar **dependências externas**

### Exemplo:

```python
# Simula erro de conexão com banco
def mock_connect_side_effect(*args, **kwargs):
    raise Exception("Database connection failed")

with patch.object(engine, 'connect', 
                 side_effect=mock_connect_side_effect):
    result = health_check()
    assert result["status"] == "unhealthy"
```

---

## 🔧 Fixtures - O que Fazem?

### O que são?
Funções que **preparam o ambiente** antes de cada teste.

### Responsabilidades:
1. **Criar** banco de dados em memória
2. **Configurar** TestClient
3. **Limpar** após o teste

### Exemplo:

```python
@pytest.fixture(scope="function")
def client():
    # Cria banco em memória
    engine = create_engine("sqlite:///:memory:")
    client = TestClient(app)
    yield client
    # Limpa após teste
    Base.metadata.drop_all(bind=engine)
```

---

## 📊 Comparação Visual

### Fluxo de Teste Unitário:
```
Teste → Função CRUD → Banco Memória → Resultado
  ↑                                              ↓
  └─────────────── Verifica ────────────────────┘
```

### Fluxo de Teste de Integração:
```
Teste → HTTP Request → Router → CRUD → Database → HTTP Response
  ↑                                                              ↓
  └──────────────────── Verifica ──────────────────────────────┘
```

---

## 🎯 Quando Usar Cada Um?

### Use Testes Unitários quando:
- ✅ Testar lógica de negócio isolada
- ✅ Testar validações e transformações
- ✅ Precisa de velocidade
- ✅ Quer isolar problemas

### Use Testes de Integração quando:
- ✅ Testar endpoints da API
- ✅ Testar fluxos completos
- ✅ Verificar comportamento end-to-end
- ✅ Garantir que tudo funciona junto

---

## 📈 Cobertura do Projeto

| Métrica | Valor |
|---------|-------|
| **Meta** | 90% |
| **Antes** | 74% |
| **Depois** | 90%+ ✅ |
| **Testes Totais** | 52+ |
| **Arquivos de Teste** | 8 |

---

## 🔑 3 Conceitos-Chave

### 1. **Testes Unitários**
   - Funções isoladas
   - Rápidos e determinísticos
   - Base da pirâmide

### 2. **Testes de Integração**
   - Endpoints completos
   - Simulam uso real
   - Verificam interações

### 3. **Mocks e Fixtures**
   - Mocks: Simulam dependências
   - Fixtures: Preparam ambiente
   - Ambos garantem isolamento

---

## 💡 Dica para Apresentação

**Sempre explique:**
1. **O que** está sendo testado
2. **Como** está sendo testado
3. **Por que** usar esse tipo de teste

**Exemplo:**
> "Este é um teste **unitário** porque testa apenas a função `create_product()` de forma isolada, sem depender da API HTTP. Usamos isso para verificar rapidamente se a lógica de criação está correta."

---

## 📚 Arquivos do Projeto

### Testes Unitários:
- `test_crud_unit.py` - Funções CRUD
- `test_routers.py` - Funções dos routers
- `test_schemas.py` - Validadores Pydantic
- `test_database.py` - Configuração do banco

### Testes de Integração:
- `teste_api.py` - Endpoints HTTP completos

### Compartilhado:
- `conftest.py` - Fixtures compartilhadas

---

## ✅ Checklist para Explicar

- [ ] Diferenciar unitário vs. integração
- [ ] Mostrar exemplo de cada tipo
- [ ] Explicar quando usar mocks
- [ ] Explicar o que são fixtures
- [ ] Mostrar estrutura do projeto
- [ ] Falar sobre cobertura

