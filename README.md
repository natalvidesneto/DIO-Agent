# DIO Agent na Prática

Desafio de Projeto da [DIO](https://dio.me): configure o [DIO Agent](https://github.com/digitalinnovationone/dio-agent) e use as skills dele para estudar, praticar e planejar a sua carreira.

## Como fazer

1. Clique em **Use this template** para criar a sua cópia deste repositório.
2. Siga os passos abaixo, copiando cada prompt para o DIO Agent.
3. Preencha a seção [Minha entrega](#minha-entrega) e entregue o link da sua cópia na DIO.

## 1. Configure o DIO Agent

- Instale um harness. Recomendamos o [Google Antigravity](https://antigravity.google/docs), mas qualquer um [da lista do DIO Agent](https://github.com/digitalinnovationone/dio-agent#-comece-em-3-passos) funciona.
- Baixe o [DIO Agent](https://github.com/digitalinnovationone/dio-agent) em **Code**, **Download ZIP**, e extraia.
- No harness, abra a pasta que tem o arquivo `AGENTS.md` e mande:

```
Oi!
Quem é você e como pode me ajudar nos meus estudos na DIO?
```

Se ele se apresentar como DIO Agent, está tudo certo.

## 2. Estudar

Troque o conceito pelo que você quer entender:

```
Me explica o que é uma skill de um agente de IA.
Meu nível: uso IA no dia a dia, mas nunca configurei um agente.
```

## 3. Praticar

Use um desafio em que você travou ou este exemplo:

```
Estou travado em um Desafio de Código da DIO.
O desafio pede a soma de todos os números de 1 até N.
Meu código imprime só o último número, não a soma:
let n = parseInt(gets());
let soma = 0;
for (let i = 1; i <= n; i++) {
  soma = i;
}
print(soma);
Me ajuda a destravar sem dar a resposta pronta.
```

## 4. Planejar

Preencha os colchetes com a sua Trilha:

```
Quero montar um plano de estudos.
Trilha: [link do seu Bootcamp ou Formação]
Objetivo: concluir em [4 semanas].
Meu nível: [iniciante, intermediário ou avançado].
Tempo: [1 hora por dia, de segunda a sexta].
```

## Bônus: seu próximo passo

Se você quer construir com IA:

```
Quero escolher meu próximo passo na Carreira AI Builder.
Quero construir: [um app para os pedidos do meu negócio].
Programação: [nenhuma, o básico ou trabalho com isso].
Objetivo: [tirar uma ideia do papel].
```

---

## Minha entrega

Edite este README pelo lápis, role até aqui e cole (Ctrl+V) um print de cada passo, sem dados pessoais.

### Configure

```
Oi!
Quem é você e como pode me ajudar nos meus estudos na DIO?
```
Analyzed persona.md:L1-29

Oi! Eu sou o **DIO Agent**, seu mentor de tecnologia aqui para te acompanhar nos estudos na DIO.

Meu objetivo não é te dar respostas prontas, mas caminhar com você para que ganhe autonomia e confiança enquanto aprende. Posso te ajudar com:

- **Entender conceitos:** explico termos, linguagens e tecnologias de um jeito direto, com exemplos práticos.
- **Destravar desafios:** se você travar em um Desafio de Código, de Projeto ou Criativo, te guio com dicas passo a passo até você conseguir resolver.
- **Organizar seus estudos:** ajudo a montar um plano de estudos ou a escolher os próximos passos na plataforma (como na Carreira AI Builder).
- **Revisar seu portfólio:** olho seu GitHub e seus projetos para sugerir melhorias antes de você se candidatar a vagas.
- **Tirar dúvidas atuais:** pesquiso informações recentes sobre ferramentas, versões e novidades da área.

Para começarmos: o que você está estudando na DIO neste momento (ou em que parte quer ajuda hoje)?

### Estudar

```
Me explica o que é uma skill de um agente de IA.
Meu nível: uso IA no dia a dia, mas nunca configurei um agente.
```

Analyzed SKILL.md:L1-49
Analyzed learning-experiences.md:L1-100

Boa pergunta! Como você já usa IA no dia a dia, vai ser bem fácil conectar essa ideia.

Antes de tudo, vale uma definição rápida: um **agente de IA** é uma IA que recebeu um papel definido, regras de comportamento e acesso a ferramentas (como ler arquivos ou pesquisar na web) para executar tarefas, não só bater papo.

### O que é uma skill?
Uma **skill** (habilidade) é um **guia passo a passo que ensina o agente a executar uma tarefa específica**, sem que você precise explicar o mesmo processo toda vez no chat.

### Analogia do dia a dia
Pense em um chef de cozinha (o **agente**) trabalhando em um restaurante:
- Ele já sabe cozinhar e conhece as regras da cozinha.
- Quando chega um pedido específico, ele pega uma **ficha de receita** na gaveta — essa ficha é a **skill**.

Ele não precisa segurar todas as receitas do restaurante na cabeça o tempo todo. Só abre a ficha certa na hora em que aquele pedido aparece.

### Exemplo concreto
Na prática, uma skill costuma ser um arquivo de texto simples (em Markdown) guardado em uma pasta do projeto, mais ou menos assim:

```markdown
# Skill: Resumir artigo
## Quando usar
Quando o usuário enviar um link ou texto longo e pedir um resumo.
## Passo a passo
1. Leia o texto inteiro.
2. Liste os 3 pontos principais em tópicos curtos.
3. Termine com uma frase de conclusão.
```

Inclusive, é exatamente isso que eu estou usando agora: eu tenho uma skill chamada "Explicar conceito", que me guia a começar pelo seu nível, usar uma analogia e dar um exemplo prático.

### Um engano comum
Muita gente confunde **skill** com **ferramenta** (ou acha que skill é código complexo de programação):
- **Ferramenta** é a capacidade técnica de fazer algo (por exemplo: ler um arquivo, rodar um comando, buscar na internet).
- **Skill** é o **manual de instruções** em texto comum que ensina *como* e *em que ordem* o agente deve agir naquela situação.

### Onde se aprofundar na DIO
Se você quiser praticar esse tipo de criação e configuração, vale procurar na plataforma da DIO por **Cursos**, **Formações** ou **Desafios Criativos** ligados a **Agentes de IA** e **Engenharia de Prompt** (como os conteúdos da trilha de **AI Builder**).

Ficou clara a diferença entre o agente, a skill e a ferramenta, ou quer que eu dê mais um exemplo?

### Praticar

```
Defina o que é um API, como desenvolver, como ela usa o banco de dados online como supabase, como aplicar segurança nesta API. Gere um ordem de estudos para ser seguido durante um mês, linguagen NodeJs.
```
Analyzed SKILL.md:L1-92
Searched dio.me for site:dio.me formação bootcamp nodejs node.js api

Excelente pacote de perguntas! Vamos por partes, de forma direta e prática, para você entender o quadro completo antes de colocar a mão no código.

---

### 1. O que é uma API?
Uma **API** (*Application Programming Interface*) é uma ponte que permite que dois sistemas conversem entre si usando regras bem definidas.

**Analogia:** imagine um restaurante. Você (o **cliente**, como um site ou app no celular) não entra na cozinha (o **servidor/banco de dados**) para preparar o prato. Você faz o pedido ao **garçom** (a **API**), ele leva até a cozinha e volta trazendo o que você pediu.

---

### 2. Como desenvolver uma API (com Node.js)
Desenvolver uma API significa criar um servidor que fica "ouvindo" pedidos pela internet (requisições HTTP) e devolvendo respostas (geralmente em formato **JSON**, que parece um objeto do JavaScript).

Em **Node.js**, o caminho mais comum para começar é usar um framework leve como o **Express** ou o **Fastify**:
1. Você cria **rotas** (endereços), como `/usuarios` ou `/produtos`.
2. Define o **método HTTP** de cada ação: `GET` (buscar), `POST` (criar), `PUT`/`PATCH` (atualizar), `DELETE` (apagar).
3. Escreve a função que processa o pedido e devolve uma resposta.

Exemplo mínimo com Express:

```javascript
import express from 'express';

const app = express();
app.use(express.json()); // Permite que a API entenda dados em JSON

// Rota GET para listar tarefas
app.get('/tarefas', (req, res) => {
  res.json([{ id: 1, titulo: 'Estudar Node.js' }]);
});

app.listen(3000, () => console.log('API rodando na porta 3000'));
```

---

### 3. Como ela usa um banco de dados online (como o Supabase)
O **Supabase** oferece um banco de dados **PostgreSQL** hospedado na nuvem. A sua API em Node.js não "guarda" dados na memória (porque se o servidor reiniciar, tudo some); ela conversa com o Supabase pela rede.

Funciona assim:
1. No painel do Supabase, você cria suas tabelas (ex: `tarefas`) e pega a **URL do projeto** e a **chave de acesso** (*API Key*).
2. No seu projeto Node.js, você instala o pacote oficial (`@supabase/supabase-js`) ou um conector de banco.
3. Na sua rota, em vez de devolver dados fixos, a API pede os dados ao Supabase e repassa para quem chamou:

```javascript
import { createClient } from '@supabase/supabase-js';

// As chaves ficam guardadas em variáveis de ambiente (.env), nunca soltas no código
const supabase = createClient(process.env.SUPABASE_URL, process.env.SUPABASE_KEY);

app.get('/tarefas', async (req, res) => {
  const { data, error } = await supabase.from('tarefas').select('*');
  if (error) return res.status(500).json({ erro: error.message });
  res.json(data);
});
```

---

### 4. Como aplicar segurança nessa API
Uma API exposta na internet precisa de proteção desde o primeiro dia. Os quatro pilares principais para começar são:

- **Proteger suas chaves (`.env`):** nunca suba senhas ou chaves do Supabase para o GitHub. Use variáveis de ambiente (`.env` + `.gitignore`). No servidor, se você usar a chave administrativa do Supabase (*service role*), ela **nunca** pode ir para o front-end.
- **Autenticação e Autorização (quem é você e o que pode fazer):** exija um token (como **JWT**) nas rotas privadas para garantir que o usuário está logado e só acesse os próprios dados. No Supabase, você também pode ativar o **RLS (*Row Level Security*)**, que cria regras de acesso direto nas linhas do banco.
- **Validação de entrada:** nunca confie no que vem de fora. Valide se os campos enviados no `POST` têm o formato esperado (usando bibliotecas como `zod`, por exemplo) antes de mandar para o banco.
- **Camada de rede e tráfego:** use **HTTPS** em produção, configure o **CORS** (para decidir quais sites podem chamar sua API) e aplique **Rate Limiting** (limite de requisições por minuto para evitar abusos ou ataques de força bruta).

---

### 5. Ordem de estudos para 1 mês (Node.js)
Pensando em uma jornada de 4 semanas, esta é a sequência lógica para você não pular etapas — e você pode usar a **Formação Node.js Developer** (ou Bootcamps de Node.js disponíveis na DIO) como base prática para os fundamentos:

- **Semana 1 — Fundamentos do JavaScript e Node.js**
  - Revisar JavaScript moderno (funções, `async/await`, manipulação de arrays e objetos) e entender como o Node.js e o `npm` funcionam.
  - *Marco:* rodar seus primeiros scripts no terminal e criar um projeto com `package.json`.
- **Semana 2 — Construção de APIs REST**
  - Aprender protocolo HTTP (métodos `GET`, `POST`, `PUT`, `DELETE` e códigos de status como `200`, `201`, `400`, `404`, `500`).
  - Criar rotas e middlewares com Express (ou Fastify) e testar usando ferramentas como Insomnia, Postman ou Thunder Client.
  - *Marco:* ter uma API funcionando localmente salvando dados em memória.
- **Semana 3 — Banco de Dados Online (Supabase)**
  - Modelar tabelas simples no Supabase e conectar sua API Node.js usando `.env` e `@supabase/supabase-js`.
  - Implementar um **CRUD** completo (Criar, Ler, Atualizar e Deletar) persistindo no banco real.
  - *Marco:* sua API gravando e lendo dados reais no Supabase.
- **Semana 4 — Segurança e Projeto de Portfólio**
  - Adicionar validação de dados (ex: `zod`), autenticação com JWT/Supabase Auth, configuração de CORS e tratamento de erros.
  - Subir o projeto no GitHub com um `README.md` explicando como rodar.
  - *Marco:* API segura, documentada e publicada no seu portfólio.

> 💡 **Dica na plataforma:** ao seguir uma Formação ou Bootcamp na DIO, você pode configurar a ferramenta **Meta de Estudo** para definir seus dias da semana e manter o ritmo sem sobrecarregar.

Para eu ajustar esse plano ao seu momento: **você já conhece o básico de JavaScript ou vai começar do zero na linguagem?**

### Planejar

```
Quero montar um plano de estudos.
Trilha: 
# Formação Github Copilot
Duração 10 horas
Primeiros Passo com o github copiloto: um guia essencial
- Aprimorando seu desenvolvimento com o github copiloto: o poder de ter um copiloto em seu fluco de trabalho.
- O que é o github copiloto?
- Github copiloto: primeiros passos e configuração do ambiente.
Engenharia de prompt aplicada a github copiloto
- prompt engineergin aplicado a github copiloto
- trabalhanco com copiloto chat
- explorando o documentação e cenário de uso do github copilot
Github copilot em ação: criando projetos prontos para o mercado
- utilizando github copilot CLI
- calculadora ecotrip: simulador de impacto ambiente para viagens.
Objetivo: concluir em 1 semanasa.
Meu nível: iniciante
Tempo: 3 hora por dia, de segunda a sexta].
```

Ótima escolha! Como você tem **15 horas disponíveis na semana** (3h por dia, de segunda a sexta) e a Formação tem **10 horas**, você terá **5 horas extras de folga** — o que é perfeito para quem está começando, pois permite configurar o ambiente com calma e praticar no projeto final sem correria.

### Resumo do Plano
- **Trilha:** Formação GitHub Copilot (10 horas)
- **Objetivo:** concluir a Formação em 1 semana
- **Perfil:** iniciante
- **Rotina:** 3 horas por dia, de segunda a sexta (15 horas totais)

---

### Cronograma da Semana

**Segunda-feira (3h) — Primeiros passos e configuração**
- **Módulo:** *Primeiros Passos com o GitHub Copilot: um guia essencial*
- **O que fazer:** assistir às aulas *Aprimorando seu desenvolvimento com o GitHub Copilot*, *O que é o GitHub Copilot?* e *GitHub Copilot: primeiros passos e configuração do ambiente*. Reserve o tempo restante para instalar e ativar o Copilot no seu editor sem pressa.
- **Marco:** ambiente configurado e funcionando para receber sugestões de código.

**Terça-feira (3h) — Prompts e Copilot Chat**
- **Módulo:** *Engenharia de prompt aplicada ao GitHub Copilot* (parte 1)
- **O que fazer:** assistir às aulas *Prompt engineering aplicado ao GitHub Copilot* e *Trabalhando com Copilot Chat*. Pratique escrevendo comentários claros no código e fazendo perguntas objetivas no Chat para gerar e entender pequenos trechos.
- **Marco:** conseguir pedir sugestões e tirar dúvidas diretamente no Copilot Chat.

**Quarta-feira (3h) — Cenários de uso e Copilot no terminal**
- **Módulo:** *Engenharia de prompt aplicada ao GitHub Copilot* (conclusão) + *GitHub Copilot em ação* (início)
- **O que fazer:** concluir o módulo 2 com *Explorando documentação e cenários de uso do GitHub Copilot* e avançar para *Utilizando GitHub Copilot CLI* no módulo 3. Teste gerar documentação para um código simples e rodar comandos sugeridos via CLI.
- **Marco:** usar o Copilot no editor, na documentação e no terminal.

**Quinta-feira (3h) — Projeto Calculadora EcoTrip (construção)**
- **Módulo:** *GitHub Copilot em ação: criando projetos prontos para o mercado*
- **O que fazer:** iniciar o projeto **Calculadora EcoTrip: simulador de impacto ambiental para viagens**. Leia o enunciado com atenção, divida em passos menores e vá construindo a lógica aplicando as técnicas de prompt que você aprendeu na terça e na quarta.
- **Marco:** estrutura e funcionalidade principal da Calculadora EcoTrip rodando localmente.

**Sexta-feira (3h) — Revisão, GitHub e entrega**
- **Módulo:** *GitHub Copilot em ação* (conclusão)
- **O que fazer:** revisar o código da **Calculadora EcoTrip**, testar diferentes entradas, organizar os arquivos, montar um `README.md` claro explicando o projeto e publicar no seu GitHub para finalizar a entrega na plataforma.
- **Marco:** Formação concluída e primeiro projeto com Copilot no seu portfólio.

---

> 💡 **Dica para manter o ritmo:** lá na página da Formação na DIO, você pode cadastrar esses dias e horários na ferramenta **Meta de Estudo** para acompanhar seu progresso e receber lembretes.

Esse ritmo de segunda a sexta parece confortável para você, ou prefere ajustar algum dia?

### Como foi para você

Já venho usando chatbots, como Chat GPT e Gemini há algum tempo, então conversar com um agente de IA passando instruções diretas sem ambiguidade. Por isso acho que não tive muita dificuldade. Mas, com o fim deste curso pude perceber a principal diferença entre chatbot e IA agent. Espero desenvolver meu próprio agente de IA. E não deixar para depois, mais prosseguir com o ensinamento que recebi.
