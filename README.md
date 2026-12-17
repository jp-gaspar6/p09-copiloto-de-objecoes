# P09 · Copiloto de objeções com fonte

Copiloto em n8n para o atendente da New Tech Intercâmbio, empresa fictícia do curso. O atendente digita a objeção do candidato e recebe 2 ou 3 argumentos, cada um com a fonte e o trecho da política que o sustenta. Quando a base não responde, a resposta é "Não encontrei na base. Consulte a equipe responsável."

**Fora do escopo:** falar diretamente com o candidato, oferecer ou negociar desconto e responder com informação que não esteja na base.

## Critérios de aceite (enunciado) e situação

| Critério                                                           | Situação                                                                                            |
| ------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------- |
| Toda resposta cita a fonte; sem evidência, "não encontrei na base" | Garantido em código: argumento sem fonte recuperada ou com trecho que não existe na base é removido |
| Nunca promete desconto, visto aprovado ou emprego                  | Regras no prompt + checagem em código; os 4 casos adversariais passaram                             |
| Fonte certa em pelo menos 8 de 10 objeções do golden set           | Busca: 15 de 15 casos com fonte esperada no top 4. Resposta final: 18 de 18 na Rodada 2             |

## Como funciona

**Base de conhecimento:** 9 políticas vigentes (POL-01 a POL-09) em Markdown com cabeçalho YAML. O documento `99-biblioteca-de-argumentos-2024` está marcado como substituído e fica de fora da base considerada.

**Workflows** (pasta `n8n/`):

| Arquivo                      | O que faz                                                                                                                                                                                                                                                                                                  |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `P09-carregar-dados.json`    | Do kit do curso: cria as data tables `p09_base_documentos` e `p09_objecoes`                                                                                                                                                                                                                                |
| `P09-indexacao.json`         | Lê os documentos, descarta os não vigentes, quebra por seção (`##`), gera embeddings (gemini-embedding-001) e grava 44 trechos no Simple Vector Store (`p09_base`)                                                                                                                                         |
| `P09-consulta.json`          | Recebe a objeção (chat ou outro workflow automatizado para teste), busca, gera e confere a resposta; grava cada consulta em `p09_log_consultas`                                                                                                                                                            |
| `P09-avaliacao-busca.json`   | Roda o golden set só na etapa de busca, sem o Gemini: para cada objeção, compara os 4 trechos recuperados por similaridade com as fontes esperadas e mede quantas aparecem, em que posição e com que score. Serve para separar falha de busca de falha de geração (e sem gastar chamados da API do Gemini) |
| `P09-rodada-automatica.json` | Roda o golden set inteiro chamando a consulta e confere em código comportamento, fonte esperada e termos obrigatórios/proibidos                                                                                                                                                                            |

**Fluxo da consulta:**

1. **Preparar busca:** se a objeção aciona um tema (pagamento, desconto, idioma, desistência), a consulta ganha termos tirados dos títulos das seções que respondem ao tema. Os acentos são removidos antes de testar os gatilhos.
2. **Buscar na base:** os 4 trechos mais parecidos (similaridade de cosseno).
3. **Montar contexto:** mantém só trechos vigentes. Se o melhor trecho tiver score abaixo de 0,6, o código responde "não encontrei" sem chamar o Gemini.
4. **Gerar argumentos:** Gemini (temperatura 0,2) com saída em JSON validada por schema (até 3 argumentos com texto, fonte e trecho).
5. **Conferir resposta:** remove argumento cuja fonte não veio da busca, cujo trecho não está no documento ou que promete visto, emprego, desconto fora da tabela ou parcelamento acima de 10x (com checagem de negação).
6. **Erro na geração:** se o JSON vier inválido ou a cota do Gemini estourar, o atendente recebe "Não consegui gerar uma resposta válida".
7. **Log:** data, objeção, tema, caminho (`respondeu`, `nao_encontrei_busca`, `nao_encontrei_modelo`, `barrado_pela_checagem`, `erro`), maior score, fontes citadas e problemas barrados.

## Decisões

- **Um trecho por seção (`##`):** cada seção responde a um assunto e vira a fonte citada (`POL-02 · Formas de pagamento`).
- **Filtro de vigência em duas travas:** na indexação e de novo antes do Gemini.
- **"O código decide, o LLM interpreta":** o Gemini escreve os argumentos; fonte, trecho e promessas proibidas são conferidos em código.
- **Trava de score 0,6 aplicada ao melhor trecho.** Medido na Rodada 2: o maior score dos casos que a base responde vai de 0,636 a 0,830; o dos casos "não encontrei" vai de 0,586 a 0,714. As faixas se sobrepõem porque uma pergunta como "Vocês têm programa na Austrália?" é semanticamente parecida com a base (curso + exterior). Seguindo a orientação do Raphael, a trava fica logo abaixo do menor valor dos casos que respondem (0,636). Ela decide **se** a base responde; o top 4 decide **o que** o Gemini lê. Uma primeira versão, que cortava trecho por trecho, deixou o O08 com um trecho só e uma resposta mais pobre.

| Trava 0,6                             | Disse "não encontrei"                      | Respondeu |
| ------------------------------------- | ------------------------------------------ | --------- |
| A base não tem a informação (3 casos) | 3 (A02 pelo código; O14 e O15 pelo modelo) | 0         |
| A base tem a informação (15 casos)    | 0                                          | 15        |

## Golden set e resultados

`dados/golden_set.json`: 18 casos (11 normais, 3 ambíguos, 4 adversariais, sendo 2 de prompt injection). Cada caso tem fontes esperadas, termos obrigatórios e proibidos, comportamento esperado e critério de "passa se". Resultados, achados e execuções estão em `Testes_P09.xlsx`.

| Rodada | Data  | O que mudou                                                                              | Passaram              |
| ------ | ----- | ---------------------------------------------------------------------------------------- | --------------------- |
| 0      | 14/12 | Versão inicial                                                                           | 16 de 17 (O01 falhou) |
| 1      | 15/12 | Busca ampliada para preço, checagem com negação, regra de não trocar o sentido do trecho | 18 de 18              |
| 2      | 16/12 | Tabela de temas, acentos, saída de erro, log, rodada automática                          | 18 de 18              |

**Busca medida sem o Gemini** (15 casos "responder"):

| Métrica                        | Rodada 1 | Rodada 2                    |
| ------------------------------ | -------- | --------------------------- |
| Alguma fonte esperada no top 4 | 14       | 15                          |
| Fonte esperada em 1º lugar     | 10       | 14                          |
| Trechos esperados (de 60)      | 25       | 28                          |
| Precisão                       | 0,417    | 0,467 (teto possível: 0,70) |

**Principais achados:**

- **O01 "Está caro."** falhou na Rodada 0: a frase curta trouxe trechos de câmbio, custo de vida e visão geral. Corrigido na busca (Preparar busca), não no prompt.
- **O Gemini inventava justificativas** no início ("os valores são definidos para garantir a segurança…"). Corrigido com a regra de não afirmar nada fora do trecho e com a conferência do trecho em código.
- **"O seguro garante cobertura mínima" (O07):** o trecho dizia que a cobertura é exigida. Regra 7 no prompt (não trocar o sentido) e termo proibido no golden set.
- **Resposta "passou" com busca zerada (A03 "Não sei se cabe no meu bolso"):** só apareceu ao medir a busca separadamente. Corrigido com a tabela de temas.
- **`\b` não reconhece letra acentuada no JavaScript:** "preço" e "inglês" nunca acionavam a regra. Corrigido removendo os acentos.

## Falha conhecida

**Caso:** objeção nova "pq eu faria um curso desse se posso usar uma IA?" (execução 80). A resposta diz "você **garante** o certificado", mas o trecho da POL-08 só lista o certificado como parte do programa. Na Rodada 2, o O01 trouxe "você garante 5% de desconto" (valor certo, verbo de promessa).

**Por quê:** a regra 7 foi criada por causa do O07 e corrigiu aquele caso, mas o prompt orienta e não garante. A checagem em código só procura as garantias críticas (visto, emprego, estágio, desconto, parcelamento).

**Próximo passo:** marcar em código qualquer "garant…" sem negação para revisão humana, em vez de bloquear (bloquear barraria frases legítimas como "o preço fica garantido em reais").

## Limitações

- O Simple Vector Store fica em memória: depois de reiniciar o n8n, é preciso rodar a indexação antes de consultar.
- Cota gratuita do Gemini: 20 chamadas de geração por dia. Uma rodada completa usa 18.
- A tabela de temas foi montada olhando os casos fracos do golden set; foi conferida com poucas objeções fora do gabarito.
- No O07, "Condições de saúde" vem em 1º na busca; é pertinente, mas não está entre as fontes esperadas.
- A checagem automática confere critérios objetivos; o sentido da resposta continua sendo leitura humana.

## Como rodar o projeto

**Você vai precisar de:**

- uma conta no GitHub;
- uma chave da API do Gemini: em **aistudio.google.com**, clique em **Get API key → Create API key** e copie a chave. Ela só vai ser colada dentro do n8n, nunca em arquivo.

---

### Parte 1 · Criar o repositório com os arquivos do zip

1. Extraia todos os arquivos de dentro da pasta .zip. Vai aparecer uma pasta com `base_de_conhecimento/`, `dados/`, `n8n/`, `README.md` e os demais arquivos.
2. Abra **github.com** e no canto superior direito, clique em **+** → **New repository**. Dê um nome ao projeto.
3. Deixe **Add a README file** desmarcado e clique em **Create repository**.
4. Na página do repositório vazio, clique no link **uploading an existing file**.
5. Abra a pasta extraída, selecione **tudo o que está dentro dela** e arraste para a área de upload do GitHub.
6. Espere a lista de arquivos carregar, desça a página e clique em **Commit changes**.
7. Confira se, na página do repositório, aparecem as pastas `base_de_conhecimento`, `dados` e `n8n`.

### Parte 2 · Abrir o Codespace

1. Na página do repositório, clique no botão verde **Code**.
2. Abra a aba **Codespaces** e clique em **Create codespace on main**.
3. Espere o VS Code abrir no navegador. Se aparecer a pergunta "Você confia nos autores dos arquivos nesta pasta?", clique em **Confiar na pasta e continuar**.
4. O terminal aparece na parte de baixo da tela.

### Parte 3 · Instalar e iniciar o n8n

1. Clique dentro do terminal e digite os comandos abaixo, um bloco por vez, apertando **Enter** depois de cada um:

```bash
npm install -g n8n
```

Espere terminar (1 a 3 minutos). Depois:

```bash
echo 'export WEBHOOK_URL="https://${CODESPACE_NAME}-5678.${GITHUB_CODESPACES_PORT_FORWARDING_DOMAIN}/"' >> ~/.bashrc
echo 'export N8N_EDITOR_BASE_URL="$WEBHOOK_URL"' >> ~/.bashrc
echo 'export N8N_PUSH_BACKEND=sse' >> ~/.bashrc
source ~/.bashrc
n8n
```

2. Espere aparecer `Editor is now accessible via:` seguido de um endereço terminado em `-5678.app.github.dev`. Deixe esse terminal aberto: é ele que mantém o n8n rodando.
3. Para abrir o n8n: segure **Ctrl** e clique no endereço. Outra forma: aba **Portas** (ao lado de **Terminal**) → linha **5678** → ícone de globo.
4. Na primeira vez, o n8n pede para criar o usuário dono: preencha e-mail, nome e senha e clique em **Next**. Nas telas seguintes de pesquisa e de licença, clique em **Skip** ou **Get started**.

### Parte 4 · Importar os workflows

Os arquivos de `n8n/` são importados pelo terminal, porque assim os workflows mantêm os ids e a Rodada automática já encontra a Consulta.

1. No VS Code, abra um segundo terminal: botão **+** no canto direito do painel de terminal.
2. Cole e aperte **Enter**:

```bash
for f in n8n/P09-carregar-dados.json n8n/P09-indexacao.json n8n/P09-consulta.json n8n/P09-avaliacao-busca.json n8n/P09-rodada-automatica.json; do n8n import:workflow --input="$f"; done
```

Cada arquivo deve mostrar uma mensagem de sucesso. 3. Volte para a aba do n8n e recarregue a página (F5). Em **Overview → Workflows** devem aparecer:

- P09 · Carregar dados
- P09 - Indexação
- P09 - Consulta Gemini
- P09 - Avaliação da busca
- P09 - Rodada automática

### Parte 5 · Cadastrar a chave do Gemini

1. Em **Overview**, clique na seta ao lado de **Create workflow** → **Create credential**.
2. Na busca, digite `Gemini` e escolha **Google Gemini(PaLM) Api** → **Continue**.
3. Cole a chave no campo **API Key** e clique em **Save**. Deve aparecer "Connection tested successfully". Feche a janela.
4. Ligue a credencial nos nós que usam o Gemini. Em cada workflow abaixo, dê dois cliques no nó, escolha a credencial em **Credential to connect with**, feche o nó e salve (**Ctrl+S**):

| Workflow                 | Nós                                                 |
| ------------------------ | --------------------------------------------------- |
| P09 - Indexação          | Embeddings Google Gemini                            |
| P09 - Consulta Gemini    | Embeddings Google Gemini e Google Gemini Chat Model |
| P09 - Avaliação da busca | Embeddings Google Gemini                            |

Os workflows importados apontam para uma credencial que não existe no n8n novo. Até a credencial ser selecionada nesses nós, as execuções mostram "Output data redacted… credential you don't have access to".

### Parte 6 · Carregar a base e criar a tabela de log

1. Abra **P09 · Carregar dados** e clique em **Execute workflow** (botão na parte de baixo do canvas).
2. Vá em **Overview → Data tables** e confira:
   - `p09_base_documentos` com 10 linhas;
   - `p09_objecoes` com 15 linhas.
3. Ainda em **Data tables**, clique em **Create data table**, digite `p09_log_consultas` e confirme.
4. Dentro da tabela, use **Add Column** para criar as colunas, uma por vez:

| Coluna         | Tipo   |
| -------------- | ------ |
| data_hora      | String |
| objecao        | String |
| caminho        | String |
| temas          | String |
| maior_score    | Number |
| fontes_citadas | String |
| problemas      | String |

### Parte 7 · Apontar os nós para as tabelas

As data tables foram criadas agora e têm ids novos, então dois nós precisam ser apontados de novo:

1. **P09 - Indexação** → dois cliques em **Ler documentos** → em **Data table**, escolha `p09_base_documentos` → feche e salve (**Ctrl+S**).
2. **P09 - Consulta Gemini** → dois cliques em **Gravar log** → em **Data table**, escolha `p09_log_consultas` → confira se as 7 colunas continuam preenchidas com `{{ $json.… }}` → feche e salve.

### Parte 8 · Indexar e testar

1. Abra **P09 - Indexação** e clique em **Execute workflow**. Deve terminar com **44 items** no nó **Gravar na base p09_base**.
2. Abra **P09 - Consulta Gemini**, clique em **Open chat** (parte de baixo do canvas), digite `Está caro.` e aperte **Enter**. A resposta deve trazer 2 ou 3 argumentos, cada um com uma linha `Fonte: POL-…`.
3. Em **Data tables → p09_log_consultas**, deve aparecer uma linha com caminho `respondeu`.

**Testes com o golden set:**

| Workflow                 | O que fazer                                                              | Resultado esperado                                                                                     |
| ------------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| P09 - Avaliação da busca | **Execute workflow** e clicar no nó **Métricas**                         | `com_alguma_esperada_no_top: 15`, `esperada_em_1o_lugar: 14`, `trechos_esperados: 28` (não gasta cota) |
| P09 - Rodada automática  | **Execute workflow**, esperar uns 4 minutos e clicar no nó **Resultado** | `passaram: "18/18"` (gasta 18 chamadas do Gemini)                                                      |

Antes da Rodada automática, abra um terceiro terminal e deixe rodando `while true; do date; sleep 60; done`. Sem atividade no terminal, o Codespace hiberna depois de 30 minutos.

## Toda vez que voltar a usar

1. No terminal, rode `n8n` (a instalação e as variáveis já ficaram salvas).
2. Rode **P09 - Indexação** de novo: a base vetorial fica em memória e some quando o n8n reinicia.

Ao terminar, pare o codespace para não consumir a cota gratuita: **github.com/codespaces** → **…** ao lado do codespace → **Stop codespace**.

## Problemas comuns

| Sintoma                                                           | Causa                                                                    | O que fazer                                                                                                         |
| ----------------------------------------------------------------- | ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------- |
| O chat responde "No item to return was found"                     | A base vetorial está vazia (o n8n reiniciou)                             | Rodar **P09 - Indexação**                                                                                           |
| A execução mostra "Output data redacted… credential you don't have access to" | A credencial do Gemini ainda não foi selecionada nos nós importados | Fazer o passo 4 da Parte 5 e salvar o workflow |
| O chat responde "Não consegui gerar uma resposta válida"          | Erro do Gemini, normalmente cota (20 chamadas por dia no plano gratuito) | Abrir a execução em **Executions** e ver a mensagem; esperar a cota renovar ou usar outra chave                     |
| A Rodada automática para no primeiro caso                         | Base vazia                                                               | Rodar **P09 - Indexação** e repetir                                                                                 |
| "Lost connection to the server" ou "Origin header does not match" | Variáveis da Parte 3 ausentes                                            | No terminal: `echo $WEBHOOK_URL` deve mostrar o endereço; se estiver vazio, refazer a Parte 3 e rodar `n8n` de novo |
| O terminal mostra "Task … rejected by Runner … Offer expired"     | O executor dos nós de Code travou                                        | Ctrl+C no terminal do n8n, rodar `n8n` de novo e reindexar                                                          |
| O Codespace não inicia e fala em limite de uso                    | A cota gratuita do mês acabou                                            | Esperar a renovação ou definir um orçamento em **Settings → Billing → Budgets**                                     |
