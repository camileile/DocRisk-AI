# DocRisk AI

Hack Garanhuns Tech 2026 · Desafio 3 — Document AI Factory.

Recebe lotes de documentos misturados, separa e classifica cada documento, deixa o
texto pesquisável e, para ponto e folha de pagamento de terceirizados, concilia horas
extras por trabalhador e competência — com pendências objetivas para a fornecedora,
revisão humana na Bernhoeft e parecer publicado só depois de aprovado.

> **Somente dados sintéticos.** Nenhum documento real ou dado pessoal entra no repositório.

![Página inicial do DocRisk AI com acesso à plataforma de análise.](docs/interface.jpg)

## Quando o lote exige revisão

[Abrir a plataforma](https://doc-risk-ai.vercel.app)

Exemplos sintéticos para um mesmo trabalhador e uma mesma competência. A [regra de conciliação](api/docrisk_core/rules/conciliacao.py) compara horas com horas.

| Ponto | Holerite | Leitura |
| --- | --- | --- |
| 8 h | 8 h | Os campos comparados coincidem |
| 8 h | 6 h | Diferença de 2 h a verificar, inclusive possíveis compensações |
| 8 h | Apenas valor em reais | Dados insuficientes para comparar as quantidades |

O [visualizador](web/app/document-viewer.css) permite consultar a evidência. Uma divergência orienta a revisão humana antes do [parecer](api/docrisk_core/rules/parecer.py).

## Estado atual (05/11/2026, branch `fix/auditoria-integracao-geral`)

| Parte | Estado | Evidência |
|---|---|---|
| API, autenticação por token, isolamento por organização/contrato | Pronto e testado | `tests/test_f1_*.py` |
| Motor documental: render PDF/imagem/TIFF, Gemini, segmentação, roteamento, worker com retomada e cache | Integração implementada; a equipe relata teste real do Gemini em 05/11, sem relatório reproduzível versionado. Os testes automatizados usam o leitor offline. | `tests/test_f2_*.py` |
| Regras (F3): conciliação de horas extras, pendências, parecer, métricas | Pronto e testado | `tests/test_f3_regras.py` |
| Lote sintético (16 páginas, 14 documentos) + reenvio + PDF corrompido + gabarito | Pronto e versionado | `api/scripts/lote_demo/` |
| Front-end Next.js integrado à API (todos os perfis) | Pronto; smoke ponta a ponta com Playwright | `web/scripts/smoke.cjs` |
| AEJ, anonimização, base de 100 trabalhadores, PostgreSQL/fila externa | Não implementado (ver Limitações) | — |

## Estrutura e donos

```
api/
  docrisk_core/
    contracts.py        TODOS   tipos, estados, AnalisePagina (JSON da página)
    config.py           F1      variáveis de ambiente
    db/                 F1      schema.sql + conexão + dados demo
    auth.py             F1      token, organização + contrato + papel, auditoria
    routes/             F1      rotas da API (mapa no __init__.py)
    api.py              F1      app FastAPI, CORS, lifespan (worker)
    ai/                 F2      Gemini (principal), camada de texto (testes), Tesseract (opcional)
    pipeline/           F2      render, segmentação, roteamento, worker com retomada
    importer.py, documents.py, aej.py, cli.py   sprint01 (F2 reaproveita; AEJ é P1)
    rules/              F3      conciliação, pendências, parecer, métricas
  scripts/              F3      gerador do lote sintético + gabarito
  tests/                F3      (cada frente testa o que entrega)
docs/                           sprint01, decisões, entregas
web/                            Next.js: institucional + telas do Trabalhista ligadas à API
```

**F1 — API, banco e segurança · F2 — motor documental e IA · F3 — regras, dados e testes.**

Funções que ligam as frentes (não mudar a assinatura sem combinar):

- `pipeline.worker.criar_lote(usuario, contract_id, filename, data, issue_id=None) -> batch_id` — F2, chamada pelas rotas de F1
- `pipeline.worker.processar_lote(batch_id)` e `enfileirar(batch_id)` — F2
- `pipeline.segmentation.segmentar(analises) -> list[SegmentoDocumento]` — F2, função pura
- `pipeline.worker.consolidar_lote(conn, batch_id) -> pares afetados` — F2, chama F3
- `rules.pendencias.criar_pendencia(conn, ...)` — F3, chamada por F2 e pela revisão
- `rules.conciliacao.conciliar(conn, contract_id, worker_id, competencia)` — F3
- `rules.parecer.snapshot_parecer(conn, contract_id, competencia)` e `rules.metricas.calcular_metricas(conn, contratos)` — F3, chamadas pelas rotas de F1

## Como rodar (Windows)

API:

```powershell
cd api
python -m venv .venv
.venv\Scripts\activate
pip install -e ".[test]"
copy ..\.env.example .env      # preencha GEMINI_API_KEY (Google AI Studio)
pytest -q
uvicorn docrisk_core.api:app --host 127.0.0.1 --port 8000   # http://127.0.0.1:8000/docs
```

Sem internet ou sem cota do Gemini, rode a API com o leitor offline (regras sobre o texto
digital do PDF — **não é IA**, serve para testes e plano B): `$env:AI_PROVIDER="textlayer"`.

Front-end (outro terminal):

```powershell
cd web
npm ci
npm run dev        # http://127.0.0.1:3000 (usa NEXT_PUBLIC_API_URL, padrão http://127.0.0.1:8000)
```

### Demo conectada à API, sem Clerk

Em `api/.env`, configure:

```dotenv
DOCRISK_AUTH_MODE=token
DOCRISK_DEMO_MODE=1
DOCRISK_DATA_DIR=./data-demo
AI_PROVIDER=textlayer
CORS_ORIGINS=http://127.0.0.1:3000,http://localhost:3000
```

Em `web/.env.local`, configure:

```dotenv
NEXT_PUBLIC_AUTH_MODE=demo
NEXT_PUBLIC_DEMO_API_ENABLED=1
NEXT_PUBLIC_API_URL=http://127.0.0.1:8000
```

Reinicie a API e `npm run dev`. Abra `http://127.0.0.1:3000/demo` e escolha
**Operador da fornecedora**. A seleção conecta o perfil de teste à API, sem copiar
tokens e sem criar conta Clerk. O upload, o histórico e os resultados usam o banco
local. Para revisão, saia e entre como **Analista Bernhoeft**. Utilize somente dados
sintéticos. `textlayer` lê PDFs com texto digital; imagens digitalizadas exigem um
provedor OCR, como Gemini configurado com chave e cota disponíveis.

`NEXT_PUBLIC_DOCRISK_PUBLIC_DEMO=1` tem prioridade e mantém a publicação totalmente offline, mesmo se a opção de API estiver habilitada.

Sem `NEXT_PUBLIC_DEMO_API_ENABLED=1`, a demonstração continua offline. Se a conexão
falhar, a tela mostra o erro; não apresenta resultados fictícios como processamento
real. Esta conexão automática aceita somente API em loopback. Uma demo já compilada
precisa ser recompilada com essas variáveis; apontar para uma API remota exige uma
implantação autenticada. Se o front estiver em outra origem, inclua sua origem exata
em `CORS_ORIGINS` e verifique as restrições do navegador para acesso à rede local.

Roteiro de demonstração com API local: em `/demo` com a conexão acima habilitada, ou em `/operacao` com token, entre como **Operador da fornecedora** e envie
`api/scripts/lote_demo/lote_demo.pdf`; em *Pendências*, reenvie
`reenvio_holerite_T002.pdf` na pendência do holerite ilegível; entre como **Analista
Bernhoeft** e veja *Conciliações* (T001: 4 h a conferir; T003 bloqueado; T004 dados
insuficientes), aprove a anotação na *Fila de revisão*, busque "T001" em *Documentos* e
publique o parecer em *Pareceres*; entre como **Gestor da contratante** para ver só o
parecer publicado; **Administrador** vê a trilha de auditoria.
Para regenerar o lote: `python scripts/gerar_lote_demo.py`.

Smoke ponta a ponta (API em 8000 com `AI_PROVIDER=textlayer`, `DOCRISK_DEMO_MODE=1`,
banco limpo e `CORS_ORIGINS=http://127.0.0.1:4173`; front exportado em 4173):
`npm run build`, `python -m http.server 4173 --directory out` e `node scripts/smoke.cjs`.

Tesseract é **opcional** (o leitor principal é o Gemini). O teste de OCR local é
pulado automaticamente se o Tesseract não estiver instalado.

**Nunca** use `--host 0.0.0.0` nem publique a API: é um protótipo de hackathon.

## Limitações conhecidas

- Autenticação por token fixo de demonstração (`/api/demo/users` só com `DOCRISK_DEMO_MODE=1`); produção = SSO/OIDC.
- SQLite + fila em thread única por processo: rode **um** processo da API. Produção: PostgreSQL, fila externa (Celery/Redis) e armazenamento de objetos.
- Os testes automatizados usam o leitor offline. A qualidade visual do Gemini não é medida no CI nem pelo benchmark TextLayer; falta um relatório versionado da validação real relatada pela equipe. O holerite "ilegível" do lote é um corpo borrado.
- AEJ, anonimização e a base de 100 trabalhadores ainda não foram implementados.
- Pendência de `DOCUMENTO_AUSENTE` nasce `ABERTA` (aguarda o analista); não há notificação por e-mail.

## Regras do projeto

Analistas e operadores precisam de concessão individual de contratos. ADMIN_BH atribui contratos em **Gestão de Usuários**; GESTOR_FORN em **Operadores**. Atualizar uma instalação Clerk não concede acessos automaticamente aos usuários existentes. Veja [operação, migração e testes](docs/ACESSO_INDIVIDUAL_CONTRATOS.md).

- IA lê a página; **regras em Python decidem** fronteiras, bloqueios e conciliação.
- Toda rota confere organização + contrato + papel **no back-end**.
- Chave do Gemini só no `.env` (fora do Git).
- Resultado sempre com evidência (documento, versão, página). Divergência é **indício a conferir**, nunca passivo ou infração.

Documentação de arquitetura e tecnologias: doc "DocRisk AI — Tecnologias e Arquitetura" da equipe.
