# Padrões de código do Hardware

Status: rascunho em discussão. Nenhum padrão técnico foi fechado ainda.

## Objetivo

Definir os padrões de código do Hardware antes de começar a implementar o Harness.
As decisões serão discutidas com Viviane, incluindo o motivo e exemplos, e então
registradas aqui.

## Como vamos registrar cada padrão

Para cada proposta, anotar:

- **Padrão:** a regra em termos concretos.
- **Motivo:** o problema que resolve ou o valor que protege.
- **Exemplos:** código que segue a regra e, quando útil, código que não segue.
- **Estado:** em discussão, acordado ou descartado.
- **Questões abertas:** dúvidas que precisam ser resolvidas antes de fechar a regra.

## Direção de trabalho acordada

- Discutir e estabelecer padrões antes de implementar componentes do Harness.
- Viviane explica a intenção e o motivo de cada regra. O documento preserva essa
  explicação junto da formulação técnica.
- Quando o assunto for frontend, explicar as opções com linguagem clara e não
  presumir conhecimento prévio de implementação de interfaces.

## Padrões técnicos

### Proposta 001 — Remeda para transformações de dados

**Estado:** em discussão.

**Proposta:** avaliar Remeda como biblioteca preferida para compor transformações
de arrays e objetos em TypeScript, usando `pipe` quando a sequência ficar mais
clara como fluxo de dados.

**Motivo informado por Viviane:** o objetivo principal é padronizar a escrita
entre as pessoas e agentes que contribuem com o projeto. Se todos usam a mesma
convenção, os códigos ficam parecidos e o leitor não precisa reaprender o estilo
em cada módulo. Remeda oferece uma lógica compartilhada para compor
transformações, além de tornar o fluxo mais fácil de ler e organizar.

**Observação técnica:** Remeda foi desenhada para TypeScript, aceita estilos
data-first e data-last e documenta `pipe` e avaliação lazy. Isso a torna próxima
de bibliotecas utilitárias como Lodash, mas não significa que as APIs sejam
idênticas ou que toda função de uma exista na outra.

```ts
const activeNames = pipe(
  users,
  filter((user) => user.active),
  map((user) => user.name),
);
```

**Opinião do Nexo:** concordo que, em transformações compostas, `pipe` pode
mostrar com mais clareza o dado de entrada e cada etapa aplicada. A preferência
faz sentido como padrão para esse tipo de código e ajuda a manter um estilo comum
entre contribuições. Para realmente padronizar, a regra precisa dizer quando usar
Remeda e como conviver com utilitários nativos e Lodash já existente. Ainda
precisamos combinar esse alcance e evitar pipes que escondam etapas ou efeitos
colaterais.

**Questões abertas:**

- O padrão vale para código novo, para todo o repositório ou também orienta migrações?
- Em quais situações Remeda será obrigatória e quando métodos nativos serão preferidos?
- Permitimos Lodash em módulos novos ou apenas mantemos o que já existe?
- Em que ponto uma sequência de `pipe` fica menos legível que variáveis intermediárias?

### Proposta 002 — Um argumento objeto definido com Zod

**Estado:** em discussão.

**Proposta de Viviane:** funções, construtores e métodos recebem um único
argumento objeto, normalmente chamado `options`. O contrato desse objeto é
descrito com um schema Zod. Cada campo relevante também recebe uma descrição
com `.describe()` para explicar seu significado e orientar quem lê ou consome o
contrato. A regra não é apenas validar dados: o schema também documenta a API.

**Nota da documentação atual do Zod:** `.describe()` continua disponível e
associa uma descrição ao schema. A documentação atual recomenda `.meta()` como
interface mais geral de metadados; a escolha entre `.describe()` e
`.meta({ description: ... })` ainda precisa ser fechada para o padrão do projeto.

```ts
const CreateThreadOptionsSchema = z.object({
  workspaceId: z.string().describe("Identificador do workspace da thread."),
  title: z.string().optional().describe("Título inicial opcional da thread."),
});

type CreateThreadOptions = z.infer<typeof CreateThreadOptionsSchema>;

const CreateThreadContract = z.function({
  input: [CreateThreadOptionsSchema],
  output: z.object({
    id: z.string().describe("Identificador da thread criada."),
  }),
});

const createThread = CreateThreadContract.implement((options) => {
  // implementação
  return { id: "thread-id" };
});
```

O contrato Zod define a assinatura da função e fornece o tipo de `options` e do
retorno para o TypeScript. `.implement()` envolve a implementação com validação
de entrada e saída em tempo de execução. No Zod 4, `z.function()` é uma fábrica
de funções validadas, não um schema Zod comum; para funções assíncronas existe
`.implementAsync()`.

**Motivo informado por Viviane:** contratos baseados em objetos permitem
adicionar campos com clareza e ajudam a manter compatibilidade à medida que
interfaces evoluem, inclusive em estruturas com herança e polimorfismo.
As descrições tornam explícita a intenção de cada campo no próprio contrato;
assim, a documentação acompanha o código em vez de ficar restrita à validação.

**Opinião do Nexo:** concordo com o argumento objeto único como convenção geral.
Ele dá nomes aos valores, facilita adicionar opções e torna chamadas longas mais
legíveis. O schema Zod também pode validar entradas em tempo de execução. Para
herança e polimorfismo, o formato ajuda a evoluir contratos, mas não garante por
si só que subclasses preservem o comportamento esperado. Precisamos decidir onde
parsear e validar, para não repetir validações internas sem necessidade.

**Questões abertas:**

- Toda função privada também usa objeto e schema, ou isso vale para APIs públicas entre módulos?
- Fazemos `parse` em cada chamada ou validamos ao entrar numa fronteira confiável e usamos o tipo inferido internamente?
- Há exceções para funções pequenas e puras, callbacks de biblioteca ou parâmetros que naturalmente são um único valor?
- Em classes base, como schemas e opções de subclasses estendem o contrato sem quebrar substituibilidade?
- O padrão exige `.describe()` ou permite `.meta({ description: ... })` conforme a versão do Zod adotada?
- Vamos exigir `z.function(...).implement(...)` para contratos de função em fronteiras entre módulos, além de inferir os tipos do schema?

### Regra de documentação — referências de ferramentas e bibliotecas

**Estado:** proposta em discussão.

À medida que bibliotecas, ferramentas e protocolos forem escolhidos durante o
desenho do projeto, registrar em `docs/REFERENCES.md` o nome, o papel no projeto
e um link para a documentação oficial. Para cada decisão arquitetural, registrar
também a página específica que sustenta a decisão, quando houver. Isso deve
ajudar a entender e instalar os componentes sem depender de memória da conversa.

**Motivo informado por Viviane:** manter junto ao projeto o material consultado
e os links de documentação torna mais fácil retomar decisões e instalar as
dependências necessárias.

**Questões abertas:**

- A lista deve incluir apenas ferramentas adotadas ou também alternativas avaliadas?
- Registramos versões exatas junto de cada referência quando a biblioteca for adotada?
