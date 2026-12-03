# Método de desenvolvimento

**Estado:** direção arquitetural proposta por Viviane; detalhes ainda serão
discutidos antes da implementação do harness.

## Direção principal

O projeto será implementado principalmente com programação funcional. O código
deve favorecer funções pequenas, composição, dados imutáveis e efeitos colaterais
explícitos nas bordas do sistema. Clojure será uma referência forte para esse
estilo, mesmo que a linguagem de implementação escolhida para os pacotes seja
TypeScript.

Os contratos de entrada e saída serão descritos com Zod. A proposta de Viviane é
manter a forma de objeto nos contratos do Zod e deixar a implementação trabalhar
com funções e transformações funcionais. Schemas devem descrever a intenção dos
campos, além de validá-los; contratos de função podem tipar e validar entrada e
saída com `z.function()` e `.implement()`.

## Precisão sobre orientação a objetos e Zod

Zod descreve e valida formas de dados e contratos de funções. Ele não fornece,
por si só, encapsulamento, estado de instância, herança de classes nem
polimorfismo comportamental. Portanto, a expressão de Viviane “a orientação a
objeto fica sempre no Zod” fica registrada aqui como a intenção de concentrar
contratos estruturados no Zod, enquanto a implementação segue o estilo
funcional. Quando surgir necessidade de substituição ou polimorfismo, vamos
decidir explicitamente o mecanismo — por exemplo, composição, funções
intercambiáveis ou dispatch — sem presumir que o schema resolva isso sozinho.

## Princípios de implementação propostos

- Modelar entradas e saídas como valores explícitos, com schemas Zod nomeados.
- Preferir transformações puras e pequenas; compor etapas quando isso melhorar a
  leitura.
- Preservar dados imutáveis e criar novos valores para representar mudanças.
- Isolar I/O, filesystem, rede, banco de dados, relógio e processos nas bordas.
- Passar dependências e efeitos como funções ou capacidades explícitas para que
  o núcleo funcional permaneça fácil de entender.
- Usar eventos para comunicar mudanças de ciclo de vida quando isso fizer parte
  do desenho do runtime; eventos não substituem contratos nem regras de domínio.
- Usar Remeda e `pipe` como opção em avaliação, conforme a proposta registrada
  em `CODE-STANDARDS.md`.

## Fluxo de trabalho com Git Flow

- `main` representa a linha estável e publicável.
- `develop` recebe o trabalho integrado em andamento.
- Cada mudança começa numa branch `feature/<nome-curto>` criada a partir de
  `develop` e retorna para `develop` depois de revisão.
- Correções urgentes partem de `main` em `hotfix/<nome-curto>` e são integradas
  de volta em `main` e `develop`.
- Uma preparação de versão pode usar `release/<versão>`; a decisão de adotar
  branches `release/` será tomada quando houver uma primeira versão a publicar.

## Ordem de trabalho

1. Discutir o problema e registrar a decisão arquitetural e as referências
   consultadas.
2. Desenhar o contrato e os fluxos antes de escolher detalhes de implementação.
3. Implementar a menor unidade funcional que demonstra a decisão.
4. Integrar efeitos externos nas bordas e conectar os contratos ao runtime.
5. Revisar legibilidade, descrições Zod, comportamento de erro e documentação.

Esse fluxo orienta o trabalho; propostas marcadas como “em discussão” não devem
ser tratadas como decisões finais.
