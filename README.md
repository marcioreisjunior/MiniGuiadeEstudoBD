# MiniGuiadeEstudoBD
Mini Guia para auxiliar na  criação de  um NotebookLM focado em aprendizagem sobre Estruturação de Banco de dados






Contexto e Objetivos

O objetivo deste caderno temático é servir como um material de apoio e revisão para as matérias de Banco de Dados.

Este material foca especificamente em:

Modelagem Conceitual: Compreensão profunda do Modelo Entidade-Relacionamento (MER) utilizando a abordagem clássica de Peter Chen.
Modelagem Lógica: Transição para o Modelo Relacional 
Normalização de Dados: Aplicação das Regras Formais (1FN, 2FN e 3FN) para garantir a integridade do banco.

Fontes:

Links de videos no Youtube:
https://www.youtube.com/watch?v=XCkd27GtZoM&pp=ygUnbW9kZWxhZ2VtIGRlIGJhbmNvIGRlIGRhZG9zIHBldGVyIGNoZWlu
https://www.youtube.com/watch?v=p5RvZLrXZoE&pp=ygUnbW9kZWxhZ2VtIGRlIGJhbmNvIGRlIGRhZG9zIHBldGVyIGNoZWlu
https://www.youtube.com/watch?v=bJEYHjjzY6Y&pp=ygUnbW9kZWxhZ2VtIGRlIGJhbmNvIGRlIGRhZG9zIHBldGVyIGNoZWlu
https://www.youtube.com/watch?v=TOFZQ5wm1UI&pp=ygU1bW9kZWxhZ2VtIGRlIGJhbmNvIGRlIGRhZG9zIHJlbGFjaW9uYWwgbm9ybWFsaXphw6fDo28%3D

Links em textos:
https://www.ibm.com/br-pt/think/topics/database-normalization
https://ads.ifba.edu.br/dl426
https://www.dca.ufrn.br/~anderson/FTP/dca0120/Aula2.pdf


---

Engenharia de Prompts e "Cicatrizes" 

Abaixo estão documentados os testes realizados no NotebookLM para extrair o melhor conhecimento das fontes fornecidas, demonstrando o processo de refinamento das perguntas.

Teste 1: Compreensão de Cardinalidade (Abordagem de Chen)

Prompt Inicial (Simples): "Explique o que relacionamento em banco de dados."
  Resultado: A IA deu uma resposta genérica e acabou trazendo um pouco também sobre entidade, atributos, relacionamentos, sem deixar claro o potencial e a importância do banco de dados(o que era esperado devido a pergunta vaga).

Prompt Refinado: "explique o conceito de cardinalidade (1:1, 1:N, N:M) utilizando especificamente a abordagem conceitual de Peter Chen. Como os losangos representam essas relações?"
  Resultado do Refinamento: A resposta foi precisa, separando o modelo conceitual do lógico e focando na representação gráfica.

Teste 2: Mapeamento de Conceitual para Lógico
Prompt Inicial (Simples):"Como transformar um diagrama em tabelas?"
  Resultado: Resposta muito teórica e sem exemplos práticos, que gerou um pouco de confusão sem auxilio de imagens.

Prompt Refinado: "Atue como um professor de banco de dados. Explique o passo a passo para transformar um relacionamento Muitos para Muitos (N:M) da notação de Peter Chen para o Modelo Relacional (tabelas com chaves estrangeiras). Forneça um exemplo prático usando uma relação entre 'Aluno' e 'Disciplina'."
  Resultado do Refinamento: O NotebookLM incorporou a personalidade de um professor gerou um guia passo a passo , criando uma tabela associativa intermediária com as chaves primárias e estrangeiras.



Miniguia de Estudo

Resumos Estruturados

1. O Modelo de Peter Chen (Conceitual)
É a visão abstrata e de alto nível do banco de dados. Não se preocupa com tecnologia ou software.
Entidades (Retângulos): Objetos da realidade (ex: `Cliente`, `Produto`).
Atributos (Elipses/Círculos): Características da entidade (ex: `Nome`, `CPF`).
Relacionamentos (Losangos): Como as entidades interagem entre si (ex: `Compra`).

2. O Modelo Relacional  (Lógico)
É a representação mais próxima da implementação real, onde o foco está na estrutura de tabelas.
Tabelas e Colunas: As entidades viram tabelas; os atributos viram colunas.
Chave Primária (PK): Identificador único de um registro em uma tabela.
Chave Estrangeira (FK): Campo que cria o vínculo/relacionamento com a PK de outra tabela.


Prompts Reutilizáveis para Revisão futura

1. Para testar o conhecimento:
  "Com base nos documentos, crie um questionário de 5 perguntas de múltipla escolha sobre mapeamento de diagramas de Peter Chen para modelos lógicos. Após eu responder, corrija e explique os erros."

3. Para validar cenários práticos:
   "Vou descrever um cenário de regras de negócio de um sistema. Use as fontes para me dizer se a estrutura que pensei está na 3ª Forma Normal (3FN). Cenário: "
