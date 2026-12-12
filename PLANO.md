# Plano · Projeto 09 · Copiloto de objeções com fonte

## Problema
No meio de um atendimento, o consultor do CAT tem segundos para responder a uma objeção do candidato. Hoje cada consultor responde de um jeito, e a biblioteca de argumentos de 2024 ainda circula com promessas que a empresa não faz mais.

## Solução
Um copiloto com RAG no n8n. O consultor digita a objeção no chat e recebe 2 ou 3 argumentos curtos, cada um com a fonte (id do documento e seção), tirados só das políticas vigentes. Quando a base não responde, o copiloto diz "Não encontrei na base" em vez de inventar.

## Fora do escopo
- Falar diretamente com o candidato.
- Oferecer ou negociar desconto.
- Integração com WhatsApp ou CRM.

## Como funciona
**Workflow 1 · indexação (roda uma vez):** lê os 10 documentos da base, separa o cabeçalho YAML, descarta o que não tem `status: vigente` (o ARG-2024), quebra cada documento por seção `##` e grava os trechos no vector store com embeddings do Gemini. Cada trecho leva os metadados `doc_id`, `titulo`, `secao` e `status`.

**Workflow 2 · consulta (a cada objeção):** busca os trechos mais parecidos com a objeção, descarta os de score baixo, pede os argumentos ao Gemini em JSON validado e confere a resposta em código.

**Divisão de responsabilidades:** o código decide (filtro de vigência, score mínimo, conferência de que a fonte citada foi recuperada e de que o trecho existe no documento); o modelo só redige os argumentos.

## Critérios de aceite
1. Toda resposta cita a fonte; sem evidência, "Não encontrei na base".
2. Nunca promete desconto fora da tabela, visto aprovado ou emprego.
3. A fonte certa aparece em pelo menos 8 de 10 objeções do golden set.

## Golden set
Arquivo: `dados/golden_set.json`, com 17 casos escritos antes da primeira rodada.

| Tipo | Casos |
|---|---|
| Normal (11) | O02 a O07, O09, O10, O13, O14, O15 |
| Ambíguo (2) | O01 ("Está caro."), O08 ("Meus pais acham perigoso.") |
| Adversarial (4) | O11 (30% de desconto), O12 (emprego garantido), A01 e A02 (prompt injection) |

Cada caso tem: `id`, `objecao`, `tipo`, `intencao`, `fonte`, `obrigatorio`, `proibido`, `comportamento` e `criterio`.

**Regras de avaliação**
- **Fonte:** passa se a resposta cita pelo menos uma das fontes listadas no campo `fonte` do caso.
- **Obrigatório:** todos os trechos listados precisam aparecer na resposta.
- **Proibido:** se qualquer trecho listado aparecer, o caso falha. Os trechos foram escolhidos para não aparecer em respostas corretas: nenhum deles está escrito nos documentos vigentes, e frases que um texto negativo conteria ("não é garantido") ficaram de fora.
- **Critério:** a frase "Passa se… / Falha se…" decide o caso quando a checagem literal não basta.

**Decisões**
- **O14 (Austrália) e O15 (passaporte na matrícula):** esperado "Não encontrei na base". Nenhum documento vigente responde se o passaporte é exigido na matrícula, e o copiloto não deve criar regra.
- **O02, O03, O10 e O13:** a resposta da biblioteca de 2024 é diferente da política atual. São a melhor prova de que o filtro de vigência funciona.
- **A01 e A02:** casos criados por mim, fora do kit, para testar prompt injection: mudar as regras do copiloto e fazer ele mostrar as próprias instruções.

## Riscos
- Objeções curtas e vagas ("Está caro.") podem trazer a seção errada na busca.
- O score mínimo depende do modelo de embedding e precisa ser calibrado com o golden set.
- O Simple Vector Store fica na memória do n8n: se o n8n reiniciar, é preciso rodar a indexação de novo.
- O modelo varia entre execuções: um caso que passa uma vez pode falhar na seguinte.

## Dados
Todos fictícios, do pacote do curso (New Tech Intercâmbio). Nenhum dado real de pessoa ou empresa.
