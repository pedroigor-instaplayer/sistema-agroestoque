
# 🌱 Da Roça Inteligente – AgroEstoque


Projeto acadêmico desenvolvido no curso de Análise e Desenvolvimento de Sistemas do Centro Universitário de Balsas – UNIBALSAS, integrando conhecimentos de Programação para Web, Inteligência Artificial, Big Data e Ciência de Dados e Design de Interação.

O Da Roça Inteligente – AgroEstoque foi desenvolvido para auxiliar a empresa Da Roça – Agropecuária & Pet na gestão de estoque, no acompanhamento das vendas e no planejamento de reposição de mercadorias, utilizando tecnologias web, análise de dados e Inteligência Artificial.


---

# 1. Links de acesso

| Recurso | Acesso |
|---|---|
| Aplicação publicada | [Acessar AgroEstoque](https://sistema-agroestoque.onrender.com/) |
| Repositório GitHub | [Código-fonte](https://github.com/pedroigor-instaplayer/sistema-agroestoque) |
| Protótipo interativo | [Acessar Figma](https://www.figma.com/proto/s8pbgaIBP1MINQPgiAp9CO/Semt%C3%ADtulo?node-id=01&t=NqTJh6PPulvGkXlL-1) |
| Documentação da API | [Swagger UI](https://sistema-agroestoque.onrender.com/api-docs) |
| Documentação acadêmica | [Acessar documentos](docs/) |
| Especificação OpenAPI | [Visualizar OpenAPI](docs/api/openapi.yaml) |
| Coleção Postman | [Acessar coleção](docs/api/AgroEstoque.postman_collection.json) |

---

# 2. Usuários de demonstração

Para facilitar a avaliação acadêmica e os testes das funcionalidades, o sistema disponibiliza três perfis de usuários de demonstração após a execução do comando `seed-demo`.

**Senha padrão de demonstração:** `Agro@2026`

| E-mail | Perfil |
|---|---|
| `gestor@daroca.com.br` | Gestor |
| `operador@daroca.com.br` | Operador |
| `admin@daroca.com.br` | Administrador — possui acesso à aba **Usuários** |

# 2.1 Funcionalidades por perfil

| Perfil | Principais responsabilidades |
|---|---|
| Gestor | Gerenciar produtos, acompanhar indicadores e analisar recomendações. |
| Operador | Consultar produtos, registrar movimentações e realizar operações de estoque. |
| Administrador | Administrar o sistema, gerenciar usuários e acessar funcionalidades administrativas. |

# 2.2 Alterar a senha de demonstração

Para personalizar a senha durante a geração dos dados de demonstração:

```bash
flask --app agroestoque seed-demo --senha "SuaNovaSenha"
```

# 2.3 Orientações para avaliação

Os usuários de demonstração permitem avaliar:

- Autenticação e autorização.
- Controle de permissões por perfil.
- Indicadores do dashboard.
- Cadastro e consulta de produtos.
- Cadastro por fotografia com Inteligência Artificial.
- Movimentações de estoque.
- Recomendações de reposição.
- Gerenciamento de usuários pelo administrador.

> **Atenção:** essas credenciais são destinadas exclusivamente a ambientes de demonstração com dados fictícios. Não devem ser utilizadas em ambientes com dados reais da empresa. O acesso online depende da existência dessas contas no ambiente publicado.

---

# 3. Sobre o projeto

O Da Roça Inteligente – AgroEstoque é uma aplicação web desenvolvida para facilitar o gerenciamento de estoque e auxiliar na tomada de decisões relacionadas à reposição de mercadorias.

A solução reúne informações sobre produtos, movimentações, vendas, fornecedores e recomendações em uma única plataforma, permitindo que os responsáveis pela empresa acompanhem a situação do estoque de maneira organizada.

O sistema também incorpora recursos de Inteligência Artificial para auxiliar na identificação e no cadastro de produtos por fotografia, contribuindo para a redução de atividades manuais.

O projeto foi desenvolvido de maneira incremental, passando pelas etapas de levantamento de requisitos, prototipação, implementação, integração, testes, validação e publicação.

---

# 4. Problema identificado

Durante o levantamento de informações realizado com a empresa Da Roça – Agropecuária & Pet, foram identificadas dificuldades relacionadas ao acompanhamento das quantidades disponíveis em estoque, à identificação dos produtos com maior saída e ao planejamento antecipado de compras.

Embora a empresa utilize o sistema Linkpro, foram identificadas oportunidades de melhoria no acompanhamento preventivo das necessidades de reposição.

Diante desse cenário, foi proposta uma solução capaz de centralizar informações, apresentar indicadores e oferecer recomendações que auxiliem o gestor na tomada de decisões.

# 4.1 Público-alvo

- Proprietários de agropecuárias e pet shops.
- Gestores administrativos.
- Responsáveis pelo controle de estoque.
- Colaboradores responsáveis pelas movimentações.
- Profissionais responsáveis pelo planejamento de compras.

# 4.2 Proposta de valor

Oferecer uma solução acessível e organizada para acompanhamento de estoque, identificação de necessidades de reposição e apoio à tomada de decisões, incorporando recursos de análise de dados e Inteligência Artificial.

---

# 5. Objetivos

# 5.1 Objetivo geral

Desenvolver um sistema inteligente de gestão de estoque que auxilie a empresa Da Roça – Agropecuária & Pet no controle de produtos, no acompanhamento das vendas e no planejamento de reposições.

# 5.2 Objetivos específicos

- Centralizar as informações relacionadas ao estoque.
- Facilitar o cadastro e a consulta de produtos.
- Registrar entradas e saídas de mercadorias.
- Identificar produtos com estoque baixo ou crítico.
- Apresentar indicadores gerenciais.
- Analisar informações de vendas.
- Gerar recomendações de reposição.
- Utilizar Inteligência Artificial no cadastro por fotografia.
- Desenvolver uma interface responsiva e de fácil utilização.
- Aplicar técnicas de análise de dados.
- Validar as funcionalidades por meio de testes.

---

# 6. Produto Mínimo Viável (MVP)

O Produto Mínimo Viável evoluiu de uma proposta inicial e de um protótipo interativo para uma aplicação web funcional, integrando interface, back-end, banco de dados e recursos de Inteligência Artificial.

# 6.1 Principais funcionalidades

| Funcionalidade | Descrição |
|---|---|
| Dashboard | Apresentação de indicadores gerenciais. |
| Produtos | Cadastro, consulta, edição e desativação de produtos. |
| Cadastro por fotografia | Identificação e cadastro com auxílio de Inteligência Artificial. |
| Movimentações | Registro de entradas e saídas de mercadorias. |
| Controle de estoque | Acompanhamento das quantidades disponíveis. |
| Alertas | Identificação de produtos com estoque baixo ou crítico. |
| Recomendações | Sugestões de reposição de mercadorias. |
| Histórico | Consulta das movimentações realizadas. |
| Análise de vendas | Acompanhamento das vendas e dos produtos com maior saída. |
| Categorias | Organização dos produtos por classificação. |
| Fornecedores | Gerenciamento das informações de fornecedores. |
| Usuários | Controle de usuários e permissões. |
| Login com Google | Autenticação de contas previamente autorizadas. |
| API REST | Comunicação entre a interface e o back-end. |
| Responsividade | Adaptação a diferentes tamanhos de tela. |

# 6.2 Fluxo principal de utilização

```mermaid
flowchart TD
    A[Login] --> B[Dashboard]
    B --> C[Produtos]
    B --> D[Movimentações]
    B --> E[Recomendações]
    B --> F[Administração de usuários]
    C --> G[Cadastro manual]
    C --> H[Cadastro por fotografia]
    D --> I[Entrada de produtos]
    D --> J[Saída de produtos]
    E --> K[Análise de reposição]
```

---

# 7. Dashboard gerencial

O dashboard apresenta informações que auxiliam no acompanhamento das atividades e na identificação de necessidades relacionadas ao estoque.

| Indicador | Finalidade |
|---|---|
| Produtos | Apresentar a quantidade de produtos cadastrados. |
| Categorias | Acompanhar as categorias disponíveis. |
| Estoque baixo | Identificar produtos que necessitam de atenção. |
| Itens críticos | Identificar produtos com maior risco de falta. |
| Vendas no mês | Acompanhar as unidades vendidas no período. |
| Faturamento | Apresentar o valor das vendas do mês corrente. |
| Variação de vendas | Comparar o comportamento das vendas. |
| Saídas nos últimos 7 dias | Acompanhar as movimentações recentes. |
| Produtos mais vendidos | Identificar produtos com maior saída. |
| Recomendações | Auxiliar no planejamento das reposições. |

Os indicadores são calculados a partir das informações registradas no sistema.

---

# 8. Inteligência Artificial

A Inteligência Artificial foi incorporada ao AgroEstoque como ferramenta de apoio à identificação e ao cadastro de produtos por fotografia.

# 8.1 Cadastro de produtos por fotografia

O agente utiliza a API da Anthropic para processar imagens enviadas pelos usuários e identificar informações relacionadas aos produtos.

A funcionalidade busca identificar, quando possível:

- Nome do produto.
- Marca.
- Categoria.
- Peso ou apresentação.
- Unidade de medida.
- Código de barras.
- Preço, quando legível.

O usuário pode utilizar uma fotografia armazenada no dispositivo ou capturar uma imagem utilizando a câmera, conforme os recursos disponíveis no navegador.

# 8.2 Fluxo do agente de Inteligência Artificial

```mermaid
flowchart TD
    A[Envio da fotografia] --> B[Validação da imagem]
    B --> C[Processamento pela API Anthropic]
    C --> D[Identificação das informações]
    D --> E[Verificação de duplicidade]
    E --> F{Produto existente?}
    F -->|Sim| G[Informar produto existente]
    F -->|Não| H[Validação dos dados]
    H --> I[Cadastrar produto]
    I --> J[Retornar resultado ao usuário]
```

# 8.3 Regras do agente

- Verificação de duplicidade por nome e código de barras.
- Validação dos dados antes do cadastro.
- Limite de 6 MB por fotografia.
- Limitação de dez fotografias por minuto.
- Acesso restrito a usuários autenticados.
- Rejeição de imagens sem produto claramente identificável.
- Preço definido como R$ 0,00 quando não identificado.
- Configuração do modelo de IA por variável de ambiente.

As informações identificadas pela Inteligência Artificial devem ser conferidas pelos responsáveis pelo estoque.

# 8.4 Model Context Protocol (MCP)

O projeto disponibiliza um servidor MCP para permitir a comunicação de agentes externos com a API do AgroEstoque.

Arquivo:

[scripts/mcp_agroestoque.py](scripts/mcp_agroestoque.py)

Ferramentas disponibilizadas:

| Ferramenta | Finalidade |
|---|---|
| `cadastrar_produto` | Permitir o cadastro de produtos. |
| `consultar_produto` | Consultar informações de produtos. |

Essa estrutura possibilita futuras integrações com assistentes e plataformas de comunicação, como WhatsApp e Telegram.

Os bots dessas plataformas não fazem parte da implementação atual.

---

# 9. Recomendações de reposição

O motor de recomendações utiliza informações relacionadas às vendas, ao estoque disponível, ao estoque mínimo e aos prazos de entrega dos fornecedores.

# 9.1 Informações consideradas

- Histórico de vendas.
- Demanda média diária.
- Estoque disponível.
- Estoque mínimo.
- Cobertura estimada em dias.
- Prazo de entrega do fornecedor.
- Risco de falta de produtos.
- Quantidade sugerida para reposição.

# 9.2 Estimativa de demanda

A demanda diária considera uma combinação ponderada das médias de vendas dos últimos 14 e 30 dias.

A utilização de diferentes períodos permite considerar tanto o comportamento recente quanto o histórico de vendas.

# 9.3 Cobertura de estoque

A cobertura estimada representa a quantidade aproximada de dias durante os quais o estoque poderá atender à demanda calculada.

```text
Cobertura estimada = Estoque disponível / Demanda média diária
```

O cálculo depende da existência de demanda positiva.

As recomendações possuem caráter auxiliar, permanecendo a decisão final de compra sob responsabilidade do gestor.

O motor de recomendações utiliza regras de negócio e métodos estatísticos, sendo distinto do agente de Inteligência Artificial utilizado no cadastro por fotografia.

---

# 10. Big Data e Ciência de Dados

Para o desenvolvimento das atividades acadêmicas de análise de dados, foi utilizado o **Retail Store Inventory Forecasting Dataset**, disponibilizado na plataforma Kaggle.

# 10.1 Características da base

| Característica | Resultado |
|---|---:|
| Registros | 73.100 |
| Variáveis | 15 |
| Valores ausentes | 0 |
| Registros totalmente duplicados | 0 |
| Valores negativos identificados | 673 |

Os valores negativos identificados na variável de previsão de demanda foram ajustados para zero durante o tratamento dos dados.

# 10.2 Etapas desenvolvidas

- Definição do problema.
- Seleção da base de dados.
- Inspeção das variáveis.
- Limpeza e saneamento.
- Identificação de inconsistências.
- Análise exploratória.
- Estatísticas descritivas.
- Visualização dos dados.
- Modelagem preditiva.
- Avaliação dos resultados.
- Discussão sobre ética e LGPD.

# 10.3 Modelagem preditiva

Foi desenvolvido um experimento acadêmico utilizando o algoritmo Random Forest Regressor, comparado com um modelo de referência.

A avaliação utilizou uma divisão temporal dos dados.

| Métrica | Modelo de referência | Random Forest |
|---|---:|---:|
| MAE | 119,75 | 89,87 |
| RMSE | 153,50 | 109,06 |
| R² | -1,011 | -0,015 |

O Random Forest apresentou redução dos erros em comparação com o modelo de referência.

Entretanto, o resultado negativo de R² demonstra que o modelo ainda apresenta limitações e necessita de aprimoramento antes de uma eventual utilização operacional.

O experimento possui finalidade acadêmica e não está apresentado como modelo preditivo integrado ao motor de recomendações da aplicação.

# 10.4 Valores reais e previstos

![Valores reais e previstos](docs/TED03_real_vs_previsto.png)

# 10.5 Distribuição dos erros

![Distribuição dos erros](docs/TED03_distribuicao_erros.png)

# 10.6 Documentação e resultados

- [Métricas da modelagem](docs/TED03_metricas.csv)
- [TED 01 - Definição do Problema](docs/big-data/TED01-Definicao-do-Problema.pdf)
- [TED 02 - Limpeza e Análise Exploratória](docs/big-data/TED02-Limpeza-e-Analise-Exploratoria.pdf)
- [TED 03 - Modelagem Preditiva e Machine Learning](docs/big-data/TED03-Modelagem-Preditiva.pdf)
- [TED 04 - Integração dos Resultados, Ética, LGPD e Data Storytelling](docs/big-data/TED04-Integracao-dos-Resultados.pdf)
- [Notebooks de análise](notebooks/)
- [Diretório de dados](data/)

---

# 11. Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Python | Desenvolvimento da lógica e dos serviços. |
| Flask | Desenvolvimento do back-end e da API REST. |
| SQLite | Persistência local dos dados. |
| PostgreSQL | Ajustes adicionais de compatibilidade de persistência. |
| HTML5 | Estrutura da interface. |
| CSS3 | Estilização e responsividade. |
| JavaScript | Interatividade e comunicação com a API. |
| Anthropic API | Processamento de fotografias. |
| Google OAuth | Autenticação por conta Google. |
| MCP | Comunicação com agentes externos. |
| Pandas | Manipulação e tratamento de dados. |
| NumPy | Operações numéricas. |
| Matplotlib | Visualização de dados. |
| Scikit-learn | Modelagem preditiva. |
| Jupyter Notebook | Análise e experimentação. |
| OpenAPI | Especificação da API REST. |
| Swagger UI | Documentação interativa da API. |
| Postman | Testes e consultas à API. |
| Figma | Prototipação da interface. |
| Visual Studio Code | Ambiente de desenvolvimento. |
| Git | Controle de versões. |
| GitHub | Hospedagem do código-fonte. |
| Render | Publicação da aplicação. |
| Gunicorn | Servidor WSGI para produção. |

---

# 12. Arquitetura do sistema

A aplicação possui uma arquitetura organizada em camadas, separando a interface, a API, as regras de negócio, a análise de dados e a persistência.

```mermaid
flowchart TD
    A[Interface Web SPA] --> B[API REST Flask]
    B --> C[Autenticação e Autorização]
    B --> D[Camada de Serviços]
    D --> E[Motor de Análise]
    D --> F[Banco de Dados]
    B --> G[Agente de IA]
    G --> H[API Anthropic]
    G --> D
    I[Servidor MCP] --> B
    J[Google OAuth] --> C
```

# 12.1 Responsabilidades das camadas

| Camada | Responsabilidade |
|---|---|
| Apresentação | Interface e interação com o usuário. |
| API | Recebimento e processamento de requisições. |
| Autenticação | Controle de acesso e permissões. |
| Serviços | Aplicação das regras de negócio. |
| Análise | Estimativas de demanda e recomendações. |
| Inteligência Artificial | Processamento de fotografias. |
| Persistência | Armazenamento e integridade dos dados. |

# 12.2 Evolução tecnológica

Durante as etapas iniciais, o projeto considerou a utilização do Django.

No desenvolvimento do MVP, a equipe optou pelo Flask, considerando sua simplicidade, flexibilidade e adequação às necessidades da aplicação.

Essa transição está registrada nos documentos acadêmicos e representa parte da evolução técnica do projeto.

---

# 13. Banco de dados

O banco de dados foi estruturado para armazenar as informações necessárias ao funcionamento da aplicação.

# 13.1 Principais entidades

| Entidade | Finalidade |
|---|---|
| `usuario` | Informações e permissões dos usuários. |
| `categoria` | Classificação dos produtos. |
| `fornecedor` | Informações dos fornecedores. |
| `produto` | Cadastro e informações de estoque. |
| `movimentacao` | Registro de entradas e saídas. |
| `recomendacao` | Registro das sugestões de reposição. |

# 13.2 Modelo conceitual simplificado

```mermaid
erDiagram
    CATEGORIA ||--o{ PRODUTO : classifica
    FORNECEDOR ||--o{ PRODUTO : fornece
    PRODUTO ||--o{ MOVIMENTACAO : possui
    USUARIO ||--o{ MOVIMENTACAO : registra
    PRODUTO ||--o{ RECOMENDACAO : recebe
```

# 13.3 Características da persistência

- Integridade referencial.
- Validação das informações.
- Controle de transações.
- Preservação do histórico.
- Valores monetários armazenados em centavos.
- Datas registradas em UTC.
- Desativação lógica de produtos.

# 13.4 Dados de demonstração

Em uma execução registrada da geração da base de demonstração, foram disponibilizados:

| Entidade | Quantidade |
|---|---:|
| Usuários | 3 |
| Categorias | 5 |
| Fornecedores | 3 |
| Produtos | 16 |
| Movimentações | 565 |
| Recomendações | 6 |

As quantidades podem variar conforme as operações realizadas e a geração dos dados.

# 13.5 Script do banco

[Visualizar schema SQL](database/schema.sql)

---

# 14. Regras de negócio

1. O saldo de estoque é atualizado por movimentações.
2. Não é permitida uma saída superior ao saldo disponível.
3. Produtos inativos não podem receber novas movimentações.
4. A desativação lógica preserva o histórico dos produtos.
5. As movimentações registradas são imutáveis.
6. Os motivos devem ser compatíveis com o tipo de movimentação.
7. Produtos com estoque baixo ou crítico recebem alertas.
8. As recomendações consideram demanda, estoque e prazo de entrega.
9. O acesso às funcionalidades depende do perfil do usuário.
10. O cadastro por fotografia passa por validações.
11. A identificação de duplicidades evita cadastros repetidos.
12. As decisões relacionadas às recomendações permanecem sob responsabilidade do gestor.

---

# 15. Perfis de acesso

O sistema utiliza três perfis de acesso para organizar as responsabilidades dos usuários.

| Perfil | Responsabilidade |
|---|---|
| ADMINISTRADOR | Administração do sistema e gerenciamento de usuários. |
| GESTOR | Gerenciamento de produtos, estoque e recomendações. |
| OPERADOR | Consultas e operações relacionadas à rotina de estoque. |

O cadastro por fotografia está disponível aos usuários autenticados, conforme as regras implementadas.

As permissões são verificadas no back-end, não dependendo exclusivamente da interface.

---

# 16. Segurança e autenticação

O sistema utiliza mecanismos de autenticação e autorização para proteger o acesso às informações.

# 16.1 Recursos implementados

- Autenticação por e-mail e senha.
- Autenticação opcional com Google.
- Senhas protegidas por hash PBKDF2-SHA256.
- Tokens de autenticação assinados.
- Autenticação por Bearer Token.
- Expiração dos tokens após oito horas.
- Invalidação de tokens após alteração de senha.
- Bloqueio após cinco tentativas inválidas de login.
- Controle de acesso por perfil.
- Validação dos dados recebidos pela API.
- Restrições de integridade no banco.
- Limitação de requisições ao agente de IA.

# 16.2 Login com Google

O login com Google somente permite o acesso de usuários previamente cadastrados e ativos no sistema.

Contas não autorizadas não recebem acesso automaticamente.

# 16.3 Proteção de credenciais

Chaves de API, senhas de produção e demais credenciais devem ser configuradas por variáveis de ambiente.

Nenhuma credencial real de produção deve ser publicada no repositório.

As credenciais de demonstração apresentadas neste documento são destinadas exclusivamente à avaliação acadêmica em ambientes isolados com dados fictícios.

---

# 17. API REST

A API permite a comunicação entre a interface, os serviços internos e possíveis integrações externas.

# 17.1 Documentação

- [Swagger UI online](https://sistema-agroestoque.onrender.com/api-docs)
- [Especificação OpenAPI](docs/api/openapi.yaml)
- [Coleção Postman](docs/api/AgroEstoque.postman_collection.json)

# 17.2 Principais endpoints

| Método | Endpoint | Finalidade |
|---|---|---|
| POST | `/api/auth/login` | Autenticação. |
| POST | `/api/auth/google` | Login com Google. |
| GET | `/api/dashboard` | Indicadores gerenciais. |
| GET | `/api/produtos` | Consulta de produtos. |
| POST | `/api/produtos` | Cadastro de produtos. |
| GET | `/api/movimentacoes` | Consulta de movimentações. |
| POST | `/api/movimentacoes` | Registro de entrada ou saída. |
| GET | `/api/recomendacoes` | Consulta de recomendações. |
| POST | `/api/agente/foto` | Cadastro por fotografia. |
| GET | `/api/usuarios` | Consulta de usuários. |
| POST | `/api/usuarios` | Cadastro de usuários. |

A especificação OpenAPI contém a relação detalhada dos endpoints, parâmetros, permissões e respostas da API.

# 17.3 Autenticação das requisições

As rotas protegidas utilizam o cabeçalho:

```http
Authorization: Bearer SEU_TOKEN
```

# 17.4 Testes com Postman

1. Importar a coleção disponível em `docs/api/`.
2. Configurar o endereço da aplicação.
3. Realizar a autenticação.
4. Utilizar o token nas requisições protegidas.
5. Consultar os endpoints conforme o perfil autorizado.

---

 # 18. Instalação e execução local

# 18.1 Pré-requisitos

- Python 3.10 ou superior.
- Git.
- Terminal PowerShell, Linux ou macOS.
- Conexão com a internet para utilização dos serviços externos.

# 18.2 Clonar o repositório

```bash
git clone https://github.com/pedroigor-instaplayer/sistema-agroestoque.git
cd sistema-agroestoque
```

# 18.3 Criar o ambiente virtual

```bash
python -m venv .venv
```

# Windows

```powershell
.\.venv\Scripts\Activate.ps1
```

# Linux ou macOS

```bash
source .venv/bin/activate
```

# 18.4 Instalar as dependências

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

# 18.5 Inicializar o banco de dados

Em uma nova instalação:

```bash
flask --app agroestoque init-db
```

# 18.6 Carregar dados de demonstração

Em uma instalação local destinada a testes:

```bash
flask --app agroestoque seed-demo
```

Após a execução, estarão disponíveis os usuários de demonstração apresentados na seção 2 deste documento.

# 18.7 Criar um usuário

```bash
flask --app agroestoque criar-usuario
```

# 18.8 Executar a aplicação

```bash
python run.py
```

# 18.9 Acessar o sistema

```text
http://127.0.0.1:5000/
```

# 18.10 Acessar a documentação da API

```text
http://127.0.0.1:5000/api-docs
```

# 18.11 Resumo da instalação no Windows

```powershell
git clone https://github.com/pedroigor-instaplayer/sistema-agroestoque.git
cd sistema-agroestoque
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
flask --app agroestoque init-db
flask --app agroestoque seed-demo
python run.py
```

> Utilize os comandos de inicialização e geração de dados de demonstração em uma instalação nova ou em um ambiente de testes. Faça backup antes de executar operações que possam modificar um banco existente.

---

# 19. Variáveis de ambiente

| Variável | Finalidade |
|---|---|
| `ANTHROPIC_API_KEY` | Chave da API de Inteligência Artificial. |
| `AGROESTOQUE_MODELO_IA` | Modelo utilizado pelo agente. |
| `AGROESTOQUE_GOOGLE_CLIENT_ID` | Identificador OAuth do Google. |
| `AGROESTOQUE_SECRET_KEY` | Chave de assinatura dos tokens. |
| `AGROESTOQUE_PRODUCAO` | Configuração do ambiente de produção. |
| `AGROESTOQUE_DATABASE` | Configuração do banco SQLite. |

# 19.1 Configuração da IA no Windows

```powershell
$env:ANTHROPIC_API_KEY="SUA_CHAVE_API"
```

# 19.2 Configuração do Google

```powershell
$env:AGROESTOQUE_GOOGLE_CLIENT_ID="SEU_CLIENT_ID"
```

# 19.3 Configuração no Linux ou macOS

```bash
export ANTHROPIC_API_KEY="SUA_CHAVE_API"
export AGROESTOQUE_GOOGLE_CLIENT_ID="SEU_CLIENT_ID"
```

Após configurar as variáveis, reinicie o servidor.

Os valores apresentados são exemplos e devem ser substituídos pelas credenciais do ambiente utilizado.

As funcionalidades externas dependem da configuração correta dos respectivos serviços.

---

# 20. Testes automatizados

O AgroEstoque possui uma suíte de testes automatizados desenvolvida para verificar o comportamento das funcionalidades, das regras de negócio e dos mecanismos de segurança.

# 20.1 Resultados registrados

| Indicador | Resultado |
|---|---:|
| Testes executados | 121 |
| Testes aprovados | 121 |
| Testes reprovados | 0 |
| Aproveitamento da execução | 100% |

# 20.2 Áreas avaliadas

- Autenticação.
- Autorização por perfil.
- Cadastro de produtos.
- Movimentações de estoque.
- Validação de saldo.
- Recomendações de reposição.
- Indicadores gerenciais.
- Segurança da API.
- Login com Google.
- Agente de Inteligência Artificial.
- Integrações e serviços.

# 20.3 Executar os testes

```bash
python -m unittest discover -s tests -v
```

# 20.4 Código dos testes

[Acessar diretório de testes](tests/)

Os resultados demonstram o atendimento aos cenários avaliados, mas não representam garantia de ausência de falhas ou precisão integral da Inteligência Artificial.

---

# 21. Design de Interação

O desenvolvimento da interface considerou aspectos de organização visual, clareza das informações, facilidade de navegação e experiência do usuário.

# 21.1 Prototipação

O protótipo foi desenvolvido utilizando o Figma, permitindo representar as principais telas e os fluxos de interação antes da implementação.

- [Protótipo interativo no Figma](https://www.figma.com/proto/s8pbgaIBP1MINQPgiAp9CO/Semt%C3%ADtulo?node-id=01&t=NqTJh6PPulvGkXlL-1)
- [Protótipo HTML](docs/prototipo/index.html)
- [Documentação do protótipo](docs/design/TED01-Prototipo.pdf)

# 21.2 Decisões de design

- Identidade visual relacionada ao segmento agropecuário.
- Organização das funcionalidades em menu lateral.
- Utilização de cartões informativos.
- Destaque visual para produtos em situação crítica.
- Padronização de botões e formulários.
- Mensagens de confirmação e erro.
- Organização hierárquica das informações.
- Adaptação a diferentes dispositivos.

# 21.3 Principais telas

| Tela | Finalidade |
|---|---|
| Login | Permitir acesso autorizado. |
| Dashboard | Apresentar indicadores gerenciais. |
| Produtos | Gerenciar e consultar mercadorias. |
| Cadastro por fotografia | Auxiliar no cadastro utilizando IA. |
| Movimentações | Registrar entradas e saídas. |
| Recomendações | Apresentar sugestões de reposição. |
| Usuários | Gerenciar usuários e permissões. |

As imagens dos protótipos e as justificativas das decisões de design estão disponíveis nos documentos acadêmicos da disciplina.

---

# 22. Testes de usabilidade

Foram realizados testes de usabilidade com quatro participantes na empresa Da Roça – Agropecuária & Pet.

Durante a avaliação, os participantes não relataram dificuldades relevantes na utilização das funcionalidades avaliadas.

# 22.1 Feedbacks obtidos

| Feedback | Encaminhamento |
|---|---|
| Aprimorar as recomendações inteligentes. | Identificado como oportunidade de evolução. |
| Disponibilizar cadastro por fotografia. | Funcionalidade implementada. |

# 22.2 Melhorias implementadas

A partir dos feedbacks recebidos, foi incorporado o cadastro de produtos por fotografia utilizando Inteligência Artificial.

Após a implementação, foram realizadas verificações funcionais.

Não foi realizada uma nova rodada formal de testes de usabilidade com os participantes após todos os refinamentos.

# 22.3 Documentação

[Relatório final de Design de Interação](docs/design/TED02-Relatorio-Final.pdf)

---

# 23. Acessibilidade

Foram realizadas verificações de acessibilidade com auxílio das ferramentas de inspeção do Mozilla Firefox.

Na avaliação inicial, foi identificado um contraste de 3,78:1 em elementos da interface, abaixo da referência de 4,5:1 aplicável a textos comuns no nível AA das WCAG.

# 23.1 Melhorias realizadas

- Ajuste das cores dos textos secundários.
- Aprimoramento do contraste visual.
- Ajustes no menu lateral.
- Melhoria da indicação de foco.
- Suporte à preferência por movimento reduzido.

# 23.2 Resultados

Na última verificação realizada, não foram identificados alertas no escopo avaliado do dashboard.

Esse resultado não representa certificação integral de conformidade com as WCAG.

Avaliações complementares com navegação por teclado, tecnologias assistivas e demais telas ainda são necessárias.

---

# 24. Publicação da aplicação

A aplicação está disponibilizada na plataforma Render.

# Acesso online

**https://sistema-agroestoque.onrender.com/**

# Documentação da API

**https://sistema-agroestoque.onrender.com/api-docs**

# 24.1 Servidor de produção

O projeto utiliza Gunicorn para execução em ambiente de produção.

```bash
gunicorn wsgi:app --bind 0.0.0.0:$PORT
```

# 24.2 Recomendações de implantação

- Utilizar HTTPS.
- Configurar credenciais próprias.
- Proteger as variáveis de ambiente.
- Garantir persistência dos dados.
- Realizar cópias de segurança.
- Monitorar erros e disponibilidade.
- Avaliar os limites dos serviços externos.
- Desativar o modo de depuração em produção.

Quando utilizado SQLite, é necessário garantir a persistência do arquivo do banco de dados.

Os controles de tentativas de autenticação e limites de requisições mantidos em memória devem ser considerados ao configurar múltiplos processos.

---

# 25. Estrutura do repositório

```text
sistema-agroestoque/
│
├── agroestoque/
│   ├── templates/
│   ├── static/
│   ├── __init__.py
│   ├── agente.py
│   ├── analise.py
│   ├── api.py
│   ├── auth.py
│   ├── cli.py
│   ├── config.py
│   ├── db.py
│   ├── erros.py
│   ├── google.py
│   ├── serializers.py
│   ├── servicos.py
│   ├── util.py
│   ├── validacao.py
│   └── web.py
│
├── data/
├── database/
│
├── docs/
│   ├── api/
│   │   ├── AgroEstoque.postman_collection.json
│   │   └── openapi.yaml
│   │
│   ├── big-data/
│   │   ├── TED01-Definicao-do-Problema.pdf
│   │   ├── TED02-Limpeza-e-Analise-Exploratoria.pdf
│   │   ├── TED03-Modelagem-Preditiva.pdf
│   │   └── TED04-Integracao-dos-Resultados.pdf
│   │
│   ├── design/
│   │   ├── TED01-Prototipo.pdf
│   │   └── TED02-Relatorio-Final.pdf
│   │
│   ├── inteligencia-artificial/
│   │   ├── TED01-Identificacao-do-Problema.pdf
│   │   ├── TED02-Desenvolvimento-da-Interface.pdf
│   │   ├── TED03-Desenvolvimento-Parcial-do-MVP.pdf
│   │   └── TED04-Entrega-do-MVP-Final.pdf
│   │
│   ├── programacao-web/
│   │   ├── TED01-Diagnostico-e-Requisitos.pdf
│   │   ├── TED02-Desenvolvimento-da-Interface.pdf
│   │   ├── TED03-Backend-e-Persistencia.pdf
│   │   └── TED04-Entrega-Final.pdf
│   │
│   ├── prototipo/
│   │   └── index.html
│   │
│   ├── README.md
│   ├── TED03_distribuicao_erros.png
│   ├── TED03_metricas.csv
│   └── TED03_real_vs_previsto.png
│
├── notebooks/
├── scripts/
├── tests/
├── requirements.txt
├── run.py
├── wsgi.py
└── README.md
```

# 25.1 Responsabilidades dos diretórios

| Diretório | Finalidade |
|---|---|
| `agroestoque/` | Código-fonte da aplicação. |
| `data/` | Bases de dados utilizadas nas análises. |
| `database/` | Scripts relacionados ao banco de dados. |
| `docs/` | Documentação técnica e acadêmica. |
| `notebooks/` | Análises e experimentos de Ciência de Dados. |
| `scripts/` | Scripts auxiliares e integrações. |
| `tests/` | Testes automatizados. |

---

# 26. Documentação acadêmica – TEDs

O projeto integra os conhecimentos desenvolvidos em quatro disciplinas do curso de Análise e Desenvolvimento de Sistemas.

A documentação está organizada por disciplina, permitindo acompanhar as etapas de planejamento, desenvolvimento, análise e validação da solução.

# 26.1 Big Data e Ciência de Dados

As atividades contemplam a definição do problema, seleção do dataset, tratamento dos dados, análise exploratória, modelagem preditiva, ética, LGPD e apresentação dos resultados.

| Documento | Acesso |
|---|---|
| TED 01 - Definição do Problema e Seleção do Dataset | [Visualizar PDF](docs/big-data/TED01-Definicao-do-Problema.pdf) |
| TED 02 - Limpeza, Saneamento e Análise Exploratória | [Visualizar PDF](docs/big-data/TED02-Limpeza-e-Analise-Exploratoria.pdf) |
| TED 03 - Modelagem Preditiva e Machine Learning | [Visualizar PDF](docs/big-data/TED03-Modelagem-Preditiva.pdf) |
| TED 04 - Integração dos Resultados, Ética, LGPD e Data Storytelling | [Visualizar PDF](docs/big-data/TED04-Integracao-dos-Resultados.pdf) |
| Métricas da modelagem | [Visualizar CSV](docs/TED03_metricas.csv) |
| Distribuição dos erros | [Visualizar gráfico](docs/TED03_distribuicao_erros.png) |
| Valores reais e previstos | [Visualizar gráfico](docs/TED03_real_vs_previsto.png) |

# 26.2 Inteligência Artificial

As atividades registram a evolução da solução, desde a identificação do problema até a entrega, validação e apresentação final do Produto Mínimo Viável (MVP).

| Atividade | Descrição | Documento |
|---|---|---|
| TED 1 | Identificação do problema, modelagem da solução e definição do MVP. | [Visualizar PDF](docs/inteligencia-artificial/TED01-Identificacao-do-Problema.pdf) |
| TED 2 | Desenvolvimento da interface da aplicação. | [Visualizar PDF](docs/inteligencia-artificial/TED02-Desenvolvimento-da-Interface.pdf) |
| TED 3 | Desenvolvimento parcial do MVP. | [Visualizar PDF](docs/inteligencia-artificial/TED03-Desenvolvimento-Parcial-do-MVP.pdf) |
| TED 4 | Entrega do MVP final, validação da solução e Pitch. | [Visualizar PDF](docs/inteligencia-artificial/TED04-Entrega-do-MVP-Final.pdf) |

# 26.3 Programação para Web

As atividades documentam o processo de desenvolvimento da aplicação, incluindo levantamento de requisitos, construção da interface, implementação do back-end, persistência de dados e entrega da solução.

| Atividade | Descrição | Documento |
|---|---|---|
| TED 1 | Diagnóstico da demanda, levantamento de requisitos e planejamento da solução. | [Visualizar PDF](docs/programacao-web/TED01-Diagnostico-e-Requisitos.pdf) |
| TED 2 | Desenvolvimento da interface da aplicação. | [Visualizar PDF](docs/programacao-web/TED02-Desenvolvimento-da-Interface.pdf) |
| TED 3 | Desenvolvimento do back-end e persistência de dados. | [Visualizar PDF](docs/programacao-web/TED03-Backend-e-Persistencia.pdf) |
| TED 4 | Entrega da solução completa e apresentação final. | [Visualizar PDF](docs/programacao-web/TED04-Entrega-Final.pdf) |

# 26.4 Design de Interação

As atividades contemplam a prototipação, as decisões de design, a experiência do usuário, os testes de usabilidade e as melhorias de acessibilidade.

| Atividade | Descrição | Documento |
|---|---|---|
| TED 1 | Protótipo Da Roça Inteligente. | [Visualizar PDF](docs/design/TED01-Prototipo.pdf) |
| TED 2 | Relatório final de Design de Interação. | [Visualizar PDF](docs/design/TED02-Relatorio-Final.pdf) |

# 26.5 Documentação complementar

- [Diretório de documentação](docs/)
- [Protótipo HTML](docs/prototipo/index.html)
- [Protótipo interativo no Figma](https://www.figma.com/proto/s8pbgaIBP1MINQPgiAp9CO/Semt%C3%ADtulo?node-id=01&t=NqTJh6PPulvGkXlL-1)
- [Especificação OpenAPI](docs/api/openapi.yaml)
- [Coleção Postman](docs/api/AgroEstoque.postman_collection.json)
- [Aplicação publicada](https://sistema-agroestoque.onrender.com/)

---

# 27. Resultados obtidos

O desenvolvimento do projeto permitiu transformar a proposta inicial em uma aplicação web funcional.

Entre os principais resultados alcançados, destacam-se:

- Implementação do gerenciamento de produtos.
- Controle de entradas e saídas de estoque.
- Disponibilização de indicadores gerenciais.
- Implementação de alertas de estoque.
- Desenvolvimento do motor de recomendações.
- Integração com Inteligência Artificial.
- Cadastro de produtos por fotografia.
- Implementação de autenticação com Google.
- Controle de usuários e permissões.
- Documentação da API REST.
- Aprovação dos 121 testes automatizados registrados.
- Realização de testes de usabilidade.
- Implementação de melhorias de acessibilidade.
- Desenvolvimento de experimentos de Ciência de Dados.
- Publicação da aplicação em ambiente online.
- Organização da documentação acadêmica.

# 27.1 Indicadores do projeto

| Indicador | Resultado |
|---|---:|
| Disciplinas integradas | 4 |
| Integrantes da equipe | 5 |
| Documentos acadêmicos em PDF disponíveis | 14 |
| Testes automatizados aprovados | 121 |
| Participantes dos testes de usabilidade | 4 |
| Registros da base acadêmica | 73.100 |
| Variáveis da base acadêmica | 15 |
| Perfis de acesso | 3 |
| Principais entidades do banco | 6 |

Os resultados demonstram a viabilidade técnica inicial do MVP e seu potencial de contribuição para a organização do estoque.

---

# 28. Inovação, viabilidade e impacto

# 28.1 Inovação

O cadastro de produtos por fotografia representa um diferencial da solução, utilizando Inteligência Artificial para auxiliar na identificação das informações dos produtos.

A integração entre gestão de estoque, indicadores, recomendações e recursos inteligentes permite explorar diferentes tecnologias aplicadas a uma necessidade real.

# 28.2 Viabilidade

A utilização de tecnologias web, ferramentas de código aberto e serviços de hospedagem permitiu desenvolver e disponibilizar um MVP funcional.

A solução apresenta possibilidades de manutenção e evolução conforme as necessidades da empresa.

# 28.3 Impacto

O sistema possui potencial para:

- Facilitar a organização das informações.
- Reduzir atividades manuais.
- Auxiliar no acompanhamento do estoque.
- Apoiar o planejamento de compras.
- Identificar produtos que necessitam de atenção.
- Contribuir para a tomada de decisões.

A comprovação de ganhos financeiros, redução de tempo e diminuição de faltas de produtos depende de avaliações adicionais em condições reais de utilização.

---

## 29. Limitações conhecidas

- Necessidade de aprimoramento das recomendações de reposição.
- Utilização de uma base acadêmica externa nos experimentos.
- Limitações no desempenho do modelo preditivo.
- Ausência de métricas abrangentes de precisão do reconhecimento por fotografia.
- Dependência de serviços externos para funcionalidades de IA e autenticação Google.
- Possíveis custos associados à API de Inteligência Artificial.
- Necessidade de avaliações complementares de acessibilidade.
- Controles de requisições mantidos em memória do processo.
- Integração direta com o sistema Linkpro ainda não comprovada.
- Necessidade de mensuração do impacto operacional em condições reais.

---

---
# 30. Ética, privacidade e LGPD

O desenvolvimento considera princípios de segurança, privacidade e utilização responsável das informações.

# 30.1 Práticas adotadas e recomendadas

- Controle de acesso por autenticação.
- Restrição de funcionalidades conforme o perfil.
- Proteção das credenciais.
- Validação das informações recebidas.
- Utilização de dados acadêmicos para experimentação.
- Supervisão humana das informações geradas por IA.
- Restrição da exposição de informações pessoais e empresariais.
- Utilização das informações conforme a finalidade do sistema.

As fotografias enviadas para reconhecimento são processadas por um serviço externo de Inteligência Artificial.

Recomenda-se evitar o envio de informações pessoais ou confidenciais que não sejam necessárias ao cadastro dos produtos.

O atendimento integral à Lei Geral de Proteção de Dados depende também de procedimentos organizacionais e avaliações específicas.

---

# 31. Declaração de utilização de Inteligência Artificial

A Inteligência Artificial foi utilizada como ferramenta de apoio durante o desenvolvimento do projeto Da Roça Inteligente – AgroEstoque, contribuindo para a identificação e correção de erros, a organização da documentação, a revisão textual e o aprimoramento da interface.

Sua utilização também auxiliou na implementação de melhorias relacionadas à usabilidade, à acessibilidade e ao desenvolvimento da funcionalidade de cadastro de produtos por fotografia.

| Ferramenta | Finalidade e contribuição |
|---|---|
| ChatGPT | Apoio técnico e documental, revisão textual e ajustes de acessibilidade. |
| Claude / Anthropic | Processamento de imagens e identificação de produtos. |

A equipe permaneceu responsável pelas decisões de desenvolvimento, pela implementação, pela realização dos testes e pela validação das informações apresentadas.

A utilização da Inteligência Artificial ocorreu de forma auxiliar, sem substituir a responsabilidade acadêmica e técnica dos integrantes.

---

# 32. Equipe de desenvolvimento

| Integrante |
|---|
| André Rocha Figueredo |
| Michel Guido Teixeira |
| Mickael Sousa Miranda |
| Pedro Igor Ferreira de Carvalho |
| Dhonantan dos Santos Anchieta Junior |

# Instituição

Centro Universitário de Balsas – UNIBALSAS

Curso: Análise e Desenvolvimento de Sistemas.

Ano: 2026.

### Disciplinas integradas

- Big Data e Ciência de Dados.
- Inteligência Artificial.
- Programação para Web.
- Design de Interação.

# Empresa parceira

Da Roça – Agropecuária & Pet

---

# 33. Referências

- [Python – Documentação oficial](https://docs.python.org/3/)
- [Flask – Documentação oficial](https://flask.palletsprojects.com/)
- [SQLite – Documentação oficial](https://www.sqlite.org/docs.html)
- [PostgreSQL – Documentação oficial](https://www.postgresql.org/docs/)
- [Anthropic – Documentação](https://docs.anthropic.com/)
- [Google Identity](https://developers.google.com/identity)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Pandas](https://pandas.pydata.org/)
- [NumPy](https://numpy.org/)
- [Matplotlib](https://matplotlib.org/)
- [Scikit-learn](https://scikit-learn.org/)
- [Jupyter](https://jupyter.org/)
- [Kaggle](https://www.kaggle.com/)
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
- [Postman](https://www.postman.com/)
- [Figma](https://www.figma.com/)
- [WCAG 2.2 – W3C](https://www.w3.org/TR/WCAG22/)
- [Render – Documentação](https://render.com/docs)
- [Sebrae](https://sebrae.com.br/)
- [Lei Geral de Proteção de Dados – Lei nº 13.709/2018](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm)

---

# 34. Considerações finais

O Da Roça Inteligente – AgroEstoque representa a aplicação prática dos conhecimentos adquiridos ao longo do curso de Análise e Desenvolvimento de Sistemas, integrando desenvolvimento web, Inteligência Artificial, Big Data, Ciência de Dados e Design de Interação.

O projeto permitiu desenvolver uma solução funcional direcionada a uma necessidade identificada na empresa parceira, demonstrando o potencial da tecnologia como ferramenta de apoio à gestão de estoque.

A realização de testes, a documentação das etapas e a publicação da aplicação contribuíram para a consolidação do Produto Mínimo Viável.

A versão apresentada constitui uma solução funcional, com possibilidades de aprimoramento e evolução conforme as necessidades da empresa e os resultados de futuras avaliações.

---


###  Da Roça Inteligente – AgroEstoque

Tecnologia, Inteligência Artificial e inovação aplicadas à gestão de estoque.

[Aplicação Online](https://sistema-agroestoque.onrender.com/) |
[GitHub](https://github.com/pedroigor-instaplayer/sistema-agroestoque) |
[Documentação](docs/) |
[API REST](https://sistema-agroestoque.onrender.com/api-docs)

Projeto Acadêmico – ADS | UNIBALSAS | 2026

Desenvolvido pela equipe Da Roça Inteligente.


