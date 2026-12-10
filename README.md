# pesquisa_MyST — Painel de Monitoramento de Simulações

Site construído com **MyST Markdown (`mystmd`)** e publicado via **GitHub Pages** para acompanhar em tempo real o andamento das simulações em Fortran rodando nos nós do cluster GISC (`weiss`, `ising`, etc.).

---

## Arquitetura e Fluxo de Dados

O sistema funciona de forma desacoplada (sem necessidade de `git push` ou rebuild do site para atualizar os dados):

1. **Cluster (GISC):** Um script Python (`monitor.py`) roda em segundo plano em cada máquina dentro da pasta raiz das subpastas `*_seed`.
   - Mapeia processos ativos do usuário via `ps` e `/proc/<pid>/cwd` (com fallback para `/proc/<pid>/exe`).
   - Verifica a presença de `time.txt` dentro de cada pasta `*_seed` para identificar simulações concluídas.
   - Registra apenas simulações **Rodando** ou **Concluídas** (sem bloco `else` para evitar linhas duplicadas quando múltiplas máquinas compartilham o mesmo sistema de arquivos).
   - Gera `status_<maquina>.json` localmente e envia via requisição `PATCH` (usando apenas `urllib.request`, biblioteca padrão do Python) para um GitHub Gist a cada 60 segundos.
2. **Armazenamento Intermediário (GitHub Gist):**
   - **Gist ID:** `a45e291c4d0c01a3a9ee9de59a36f7a5`
   - **URL da API (leitura pública/secreta):** `https://api.github.com/gists/a45e291c4d0c01a3a9ee9de59a36f7a5`
   - Cada máquina cria/atualiza seu próprio arquivo `status_<maquina>.json` dentro desse mesmo Gist.
   - *Segurança:* O Personal Access Token do GitHub (escopo apenas `gist`) fica armazenado exclusivamente nos scripts do cluster, nunca neste repositório.
3. **Frontend (Site MyST):**
   - `index.md` embute `painel.html` via `<iframe>`.
   - `painel.html` consulta a API do Gist a cada 60 segundos (com `?t=Date.now()` para evitar cache), filtra todos os arquivos `status_*.json`, ordena as sementes numericamente e renderiza a tabela.

---

## Estrutura do Repositório

```text
.
├── .github/workflows/
│   └── deploy.yml      # Pipeline de build (mystmd) e deploy no GitHub Pages
├── index.md            # Página principal (contém o <iframe> apontando para painel.html)
├── myst.yml            # Configurações do projeto MyST
├── painel.html         # HTML + CSS + JS autônomo que consome o Gist e monta a tabela
└── README.md           # Esta documentação
