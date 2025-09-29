# POS Enterprise - FastAPI

POS Enterprise system built with FastAPI - WebSocket real-time monitoring, Jinja2 templates, session authentication

## Iniciando Novo Projeto POS Enterprise em FastAPI

Para aproveitar todo o trabalho feito e não recomeçar do zero, vamos criar um ponto de partida sólido, baseado em um repositório único e limpo, e documentar cada passo do setup e personalização. Assim mantemos o histórico de aprendizados e evitamos retrabalho.

## 1. Resumo de Contexto

Você já possui um protótipo em FastAPI que implementa:

- ✅ Autenticação de usuários com sessão baseada em Starlette
- ✅ WebSocket para monitor de pedidos em tempo real
- ✅ Templates Jinja2 para front-end e estrutura de pastas "templates/" e "static/"
- ✅ Script de bootstrap para criar/atualizar tabela de usuários Admin
- ✅ Auditoria de requisições via middleware HTTP

### Principais desafios encontrados foram:

- ⚠️ Duplicidade de arquivos main.py e conflitos de import
- ⚠️ Montagem estática servindo arquivos Python em vez de executar o ASGI
- ⚠️ Dependências faltantes (itsdangerous) e versões de pacotes
- ⚠️ Fluxo de login redirecionando incorretamente e permissões de rota

## 2. Estrutura de Repositório Git

Crie um repositório Git vazio (GitHub, GitLab).

Organize a pasta assim:

```
pos-enterprise/
  ├─ .gitignore
  ├─ README.md
  ├─ requirements.txt
  ├─ main.py
  ├─ recreate_admin.py
  ├─ templates/
  │    └─ monitor.html
  └─ static/
       ├─ css/
       └─ js/
```

### Adicione ao .gitignore:

```
venv/
__pycache__/
*.pyc
pos.db
```

## 3. Guia de Setup Inicial

### 3.1. Ambiente Python

```bash
python -m venv venv
venv\Scripts\activate      # Windows
source venv/bin/activate   # Linux/macOS
pip install -r requirements.txt
```

### 3.2. Dependências (requirements.txt)

```
fastapi
uvicorn[standard]
jinja2
itsdangerous
python-multipart
```

### 3.3. Criar Banco e Usuário Admin

```bash
python recreate_admin.py
```

### 3.4. Rodar Servidor

```bash
uvicorn main:app --host 127.0.0.1 --port 8000 --reload
```

### 3.5. Fluxo de Teste

1. Acesse [http://127.0.0.1:8000/login](http://127.0.0.1:8000/login)
2. Login: `admin` / `admin`
3. Após login, abra [http://127.0.0.1:8000/monitor](http://127.0.0.1:8000/monitor) para o dashboard de cozinha

## 4. Planejamento de Personalizações

### 🚀 Roadmap de Features

- **Feature 1**: Filtrar pedidos por tipo e categoria
- **Feature 2**: API REST para mobile PWA
- **Feature 3**: Dashboards executivos com gráficos
- **Feature 4**: RBAC avançado e log de auditoria

### 📋 Metodologia de Desenvolvimento

Cada feature terá seu branch git separado (`feature/websocket-enhancements`, `feature/mobile-api`, etc.) e será mesclado após revisão e testes.

## 5. Como Começar

1. **Clone este repositório**:
   ```bash
   git clone https://github.com/gventurole/pos-enterprise.git
   cd pos-enterprise
   ```

2. **Siga o setup inicial** (seções 3.1 a 3.5)

3. **Valide o funcionamento** com o fluxo de teste

4. **Evolua cada feature** em iterações controladas

---

**Com esse guia inicial, você pode começar rapidamente e evoluir o projeto de forma estruturada, mantendo o histórico de aprendizados e evitando retrabalho.**

## 📜 Licença

Este projeto está sob licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## 🤝 Contribuindo

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/nova-feature`)
3. Commit suas mudanças (`git commit -am 'Adiciona nova feature'`)
4. Push para a branch (`git push origin feature/nova-feature`)
5. Abra um Pull Request
