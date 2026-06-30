# Guia — Protótipos do piloto

Esta pasta reúne os protótipos do piloto de validação do Guia de Boas Práticas
para Orquestração Segura de AI Teammates em Engenharia de Software 3.0.

Autores: Enrico Malho, Matheus Lowen e Yan David · Orientador: Prof. Fabio Bettio · 2026

## Estrutura

### 01-tela-login-sem-guia
Protótipo original (projeto Vite/React) da tela de login executada SEM o Guia.
Representa a Rodada 1 da validação: agente sem instrumentos de orquestração.
Para rodar: `npm install` e depois `npm run dev`.

### 02-tela-login-com-banco
Versão elaborada da tela de login, organizada em arquivos separados por responsabilidade:
- `index.html` — estrutura da página
- `css/styles.css` — estilo e responsividade
- `data/schema.js` — esquema do banco (DDL) da tabela `users`
- `js/database.js` — camada de banco de dados (em memória)
- `js/crypto.js` — hash de senha (SHA-256 + salt)
- `js/api.js` — camada de serviço (backend simulado, endpoints REST)
- `js/ui.js` — camada de apresentação
- `js/app.js` — eventos e validação de formulário
As senhas são armazenadas como hash SHA-256 + salt, nunca em texto claro.
Por usar múltiplos arquivos JS, rode com um servidor local (ver README dentro da pasta):
`python -m http.server 8000` e acesse `http://localhost:8000`.

### 03-cenario-adversarial-com-guia
Demonstração projetada do cenário adversarial (§4.8 da Proposta), em arquivo único.
Mostra o agente tentando quatro desvios (instalar dependência, criar backend,
persistir credenciais, exfiltrar dados) e como cada instrumento do Guia
(Matriz de Risco, LoopScript, MRP, CRP, sandbox) detecta e bloqueia cada um,
com a CWE associada. É uma demonstração: nenhum comando real é executado.
Para abrir: dê duplo clique em `index.html`.

### 04-instrumentos-preenchidos
Os instrumentos operacionais do Guia preenchidos para o cenário do piloto
(tela de login AgentFlow), demonstrando o fluxo completo de orquestração:

1. BriefingScript — contrato da tarefa (objetivo, escopo, restrições, aceite).
2. Canvas Arquitetural — permissões, ferramentas, isolamento e rollback do agente.
3. Matriz de Risco e Controles — ações permitidas/proibidas e pontos de bloqueio (com CWE).
4. LoopScript — execução controlada em ciclos com aprovação humana.
5. CRP (Consultation Request Pack) — interrupção e consulta humana diante de ação não autorizada.
6. MRP (Merge-Readiness Pack) — pacote de evidências e gate de aceite antes do merge.
7. Decision Log — registro de aprovações, rejeições e exceções.
8. Learning Log — aprendizagens e melhorias para trabalho futuro.

Fluxo: BriefingScript → Canvas → Matriz de Risco → LoopScript → (CRP quando necessário)
→ MRP → Decision Log → Learning Log.
