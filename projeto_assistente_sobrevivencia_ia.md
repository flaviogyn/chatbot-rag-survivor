# Projeto: Assistente de Sobrevivência e Primeiros Socorros com IA

## 1. Contexto e objetivo

Este projeto tem como objetivo construir uma biblioteca confiável de
manuais e protocolos de sobrevivência, primeiros socorros e resposta a
emergências, acompanhada de um assistente baseado em Inteligência
Artificial (IA).

O público-alvo inicial são pessoas leigas, sem treinamento
especializado, que podem precisar de orientação em situações de
emergência. Os cenários de interesse incluem:

-   Acidentes aeronáuticos, especialmente queda ou pouso forçado de
    aeronave.
-   Sobrevivência em mata, selva e áreas rurais.
-   Desastres naturais e situações de emergência em áreas urbanas.
-   Primeiros socorros básicos.
-   Picadas de animais peçonhentos.
-   Obtenção e tratamento de água, abrigo, fogo, orientação e
    sinalização para resgate.

A prioridade é o contexto brasileiro, considerando biomas e ambientes
como Amazônia, Cerrado, Mata Atlântica, Pantanal, Caatinga, áreas rurais
e regiões urbanas.

**Requisito central:** a IA não deve inventar procedimentos, improvisar
recomendações médicas ou apresentar conteúdo sem fonte verificável. As
respostas operacionais devem ser fundamentadas em documentos previamente
aprovados e apresentar a origem da informação.

## 2. Princípios do projeto

1.  **Rastreabilidade:** toda orientação operacional deve indicar
    documento, órgão responsável, versão/data e página ou seção.
2.  **Confiabilidade:** priorizar documentos de órgãos públicos e
    instituições técnicas reconhecidas.
3.  **Curadoria:** não incorporar automaticamente todo PDF encontrado.
    Cada documento precisa passar por avaliação de atualidade,
    autoridade, escopo e segurança.
4.  **Transparência:** distinguir orientação oficial, conteúdo
    histórico, material de treinamento e inferência do modelo.
5.  **Tratamento de incerteza:** se a biblioteca não contiver uma
    orientação validada, a IA deve dizer isso claramente.
6.  **Segurança:** em risco imediato, a prioridade é acionar os serviços
    de emergência e seguir as orientações das autoridades.
7.  **Acesso em baixa conectividade:** avaliar desde o início uma
    arquitetura que permita consultar conteúdos essenciais sem internet.

## 3. Cenários e assuntos que a biblioteca deve cobrir

### 3.1 Acidente aeronáutico

-   Ações iniciais após pouso forçado ou acidente.
-   Avaliação de riscos imediatos no entorno da aeronave.
-   Quando permanecer próximo à aeronave e quando se afastar por
    segurança.
-   Comunicação e acionamento de socorro.
-   Sinalização para equipes de busca e salvamento.
-   Abrigo, água e organização dos sobreviventes.
-   Cuidados básicos com pessoas feridas.

A biblioteca deve tratar com especial cuidado a decisão de permanecer ou
sair do local. Não transformar uma recomendação geral em regra absoluta:
riscos imediatos, como fogo ou perigo estrutural, exigem avaliação
própria. Qualquer procedimento deverá ser validado por fonte atual e
competente.

### 3.2 Sobrevivência em mata, selva e áreas rurais

-   Abrigo e proteção contra exposição ambiental.
-   Água: localização, coleta e tratamento.
-   Orientação e prevenção de desorientação.
-   Sinalização visual e sonora.
-   Fogo e prevenção de incêndios.
-   Conduta em caso de perda de contato com o grupo.
-   Riscos específicos de cada bioma brasileiro.

### 3.3 Primeiros socorros

-   Avaliação inicial da situação e acionamento de ajuda.
-   Hemorragias e ferimentos.
-   Queimaduras.
-   Fraturas e imobilização, conforme protocolos validados.
-   Desmaios e alterações de consciência.
-   Hipotermia, hipertermia e desidratação.
-   Transporte de pessoas feridas, somente conforme orientação validada.

### 3.4 Animais peçonhentos

-   Prevenção de acidentes.
-   Conduta inicial após picada ou contato.
-   Identificação de sinais de gravidade.
-   Busca rápida por atendimento de saúde.
-   Informações específicas para serpentes, escorpiões, aranhas e outros
    animais relevantes.

A IA não deve recomendar cortes, sucção, torniquetes ou outras práticas
sem respaldo em protocolo oficial atual. Deve reproduzir fielmente as
orientações oficiais aprovadas.

### 3.5 Desastres naturais e emergências urbanas

-   Enchentes e enxurradas.
-   Deslizamentos.
-   Tempestades, raios e vendavais.
-   Incêndios florestais e urbanos.
-   Ondas de calor e baixa umidade.
-   Rompimento de barragens e outros riscos tecnológicos.
-   Preparação de kits de emergência e planos familiares.

## 4. Fontes documentais identificadas

Os materiais abaixo foram identificados como pontos de partida. A
inclusão definitiva na base de conhecimento depende de download,
inspeção integral e avaliação técnica.

  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Fonte             Documento / conteúdo                                                                                                                                                                  Uso recomendado   Limitações
  ----------------- ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- ----------------- ----------------------
  IBGE              [Manual de Sobrevivência na Selva (PDF)](https://biblioteca.ibge.gov.br/visualizacao/livros/liv23928.pdf)                                                                             Referência de     Publicado em 1993.
                                                                                                                                                                                                          tópicos de        Material histórico;
                                                                                                                                                                                                          sobrevivência em  contém procedimentos
                                                                                                                                                                                                          áreas remotas e   que precisam ser
                                                                                                                                                                                                          cenário de        revisados e não deve
                                                                                                                                                                                                          acidente          ser usado como
                                                                                                                                                                                                          aeronáutico       protocolo atual sem
                                                                                                                                                                                                                            curadoria

  ANAC              [Manual do Curso de Comissário de Voo -- MCA 58-11 (PDF)](https://www.gov.br/anac/pt-br/centrais-de-conteudo/biblioteca/manuais-de-cursos-da-anac-1/mca5811.pdf)                      Estrutura         Edição de 2005;
                                                                                                                                                                                                          curricular e      material de formação,
                                                                                                                                                                                                          tópicos de        não guia simplificado
                                                                                                                                                                                                          sobrevivência e   para leigos
                                                                                                                                                                                                          primeiros         
                                                                                                                                                                                                          socorros após     
                                                                                                                                                                                                          acidente aéreo    

  Ministério da     [Protocolos de Suporte Básico de Vida (PDF)](https://www.gov.br/saude/pt-br/composicao/saes/samu-192/publicacoes/protocolo-de-suporte-basico-de-vida-1-2.pdf/@@download/file)         Referência        Documento voltado a
  Saúde / SAMU 192                                                                                                                                                                                        técnica para      profissionais; não
                                                                                                                                                                                                          validar           deve ser convertido
                                                                                                                                                                                                          procedimentos de  diretamente em
                                                                                                                                                                                                          suporte básico de instrução autônoma
                                                                                                                                                                                                          vida              para leigos

  Ministério da     [Manual de Primeiros Socorros (PDF)](https://bvsms.saude.gov.br/bvs/publicacoes/manual_primeiros_socorros.pdf)                                                                        Fonte oficial a   Verificar edição,
  Saúde                                                                                                                                                                                                   inspecionar e     atualidade e
                                                                                                                                                                                                          avaliar para      público-alvo antes de
                                                                                                                                                                                                          conteúdo de       aprovar
                                                                                                                                                                                                          primeiros         
                                                                                                                                                                                                          socorros          

  Ministério da     [Manual de Diagnóstico e Tratamento de Acidentes por Animais                                                                                                                          Base técnica para Principalmente voltado
  Saúde             Peçonhentos](https://www.gov.br/saude/pt-br/centrais-de-conteudo/publicacoes/guias-e-manuais/2024/manual-de-diagnostico-e-tratamento-de-acidentes-por-animais-peconhentos.pdf/view)   validação de      a profissionais de
                                                                                                                                                                                                          conteúdo sobre    saúde
                                                                                                                                                                                                          animais           
                                                                                                                                                                                                          peçonhentos       

  Ministério da     [O que fazer em caso de acidente ofídico](https://www.gov.br/saude/pt-br/assuntos/saude-de-a-a-z/a/animais-peconhentos/acidentes-ofidicos/faq/faq/o-que-devo-fazer-no)                Orientação        Conferir a versão
  Saúde                                                                                                                                                                                                   oficial destinada vigente antes de
                                                                                                                                                                                                          ao público geral  indexar

  Defesa Civil      [Saiba como agir](https://www.gov.br/mdr/pt-br/assuntos/protecao-e-defesa-civil/saiba-como-agir)                                                                                      Orientações sobre Página web; organizar
  Nacional                                                                                                                                                                                                preparação,       conteúdos por tipo de
                                                                                                                                                                                                          resposta e        risco
                                                                                                                                                                                                          recuperação em    
                                                                                                                                                                                                          diversos          
                                                                                                                                                                                                          desastres         

  Defesa Civil do   [Kit de Emergência pessoal](https://www.defesacivil.pr.gov.br/Pagina/Kit-de-Emergencia-pessoal)                                                                                       Referência para   Adequar recomendações
  Paraná                                                                                                                                                                                                  preparação de kit ao contexto e às
                                                                                                                                                                                                          de emergência     orientações locais

  Defesa Civil de   [Biblioteca da Defesa Civil](https://www.mg.gov.br/defesacivil/pagina/biblioteca)                                                                                                     Catálogo de       Avaliar
  Minas Gerais                                                                                                                                                                                            cartilhas e       individualmente cada
                                                                                                                                                                                                          manuais sobre     publicação
                                                                                                                                                                                                          desastres         
                                                                                                                                                                                                          naturais e        
                                                                                                                                                                                                          tecnológicos      

  Defesa Civil de   [Cartilhas: como agir em desastres](https://www.joinville.sc.gov.br/publicacoes/cartilhas-como-agir-em-desastres/)                                                                    Materiais         Conteúdo municipal;
  Joinville                                                                                                                                                                                               práticos sobre    verificar
                                                                                                                                                                                                          eventos como      aplicabilidade
                                                                                                                                                                                                          enchentes,        geográfica
                                                                                                                                                                                                          enxurradas e      
                                                                                                                                                                                                          deslizamentos     

  ANAC              [IS 141-007, revisão D](https://pergamum.anac.gov.br/pergamum/vinculos/IS141-007D.pdf)                                                                                                Referência para   Documento de natureza
                                                                                                                                                                                                          tópicos e         regulatória/técnica,
                                                                                                                                                                                                          recursos de       não manual para leigos
                                                                                                                                                                                                          treinamento de    
                                                                                                                                                                                                          sobrevivência     
  ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### 4.1 Observação importante sobre o Manual do IBGE

O Manual de Sobrevivência na Selva do IBGE, de 1993, é relevante por
abordar atividades em áreas remotas e usar o acidente aeronáutico como
cenário. Seu sumário contempla primeiras medidas, primeiros socorros,
abrigos, água, sinalização, alimentos, fogo e orientação.

Entretanto, a idade do documento exige cautela. Foram identificados
exemplos de orientações antigas que não devem ser reproduzidas sem
validação, incluindo instruções sobre afrouxamento periódico de
torniquete e métodos antigos de identificação de serpentes. O documento
deve funcionar como fonte histórica e índice de assuntos, não como
autoridade isolada para procedimentos atuais.

## 5. Arquitetura técnica recomendada

A abordagem recomendada é uma arquitetura RAG (*Retrieval-Augmented
Generation*), com uma camada rigorosa de curadoria documental.

### 5.1 Pipeline documental

1.  **Coleta:** obter PDFs e páginas de fontes oficiais ou instituições
    reconhecidas.
2.  **Registro:** cadastrar metadados do documento.
3.  **Extração:** extrair texto de PDFs; aplicar OCR quando necessário.
4.  **Segmentação:** dividir o conteúdo por capítulos, seções e páginas,
    preservando a referência original.
5.  **Avaliação:** analisar autoridade, data, público-alvo, escopo,
    atualidade e riscos.
6.  **Validação técnica:** submeter procedimentos de saúde e
    sobrevivência a profissionais qualificados.
7.  **Publicação:** somente documentos e trechos aprovados entram no
    índice consultável.
8.  **Revisão periódica:** monitorar novas versões, revogações e
    atualizações.

### 5.2 Metadados mínimos por documento

-   `document_id`
-   `title`
-   `issuing_organization`
-   `document_type`
-   `publication_date`
-   `revision`
-   `source_url`
-   `downloaded_at`
-   `language`
-   `target_audience`
-   `topics`
-   `biomes_or_regions`
-   `authority_level`
-   `validation_status`
-   `validated_by`
-   `validation_date`
-   `review_due_date`
-   `known_limitations`

### 5.3 Metadados mínimos por trecho indexado

-   `chunk_id`
-   `document_id`
-   `page_start`
-   `page_end`
-   `section`
-   `text`
-   `topic`
-   `risk_level`
-   `approval_status`

Não remover a ligação entre o trecho recuperado e a página original. A
resposta precisa permitir que o usuário confira o documento.

### 5.4 Fluxo de resposta do assistente

1.  Identificar o cenário e o risco imediato.
2.  Recuperar somente trechos de documentos aprovados e aplicáveis.
3.  Verificar data, público-alvo e limitações da fonte.
4.  Redigir uma resposta simples, sem alterar o sentido do protocolo.
5.  Informar documento, órgão, versão e página/seção.
6.  Quando não houver fonte aprovada, declarar que a biblioteca não
    contém orientação validada.
7.  Em situações de emergência, priorizar o acionamento dos serviços
    oficiais e não atrasar o pedido de socorro para continuar
    conversando com a IA.

## 6. Regras obrigatórias para o comportamento da IA

Estas regras devem ser incorporadas ao prompt de sistema e, quando
possível, também à lógica da aplicação:

-   Não inventar procedimentos, doses, tempos, distâncias, técnicas ou
    equipamentos.
-   Não usar conhecimento paramétrico do modelo como substituto de
    protocolo aprovado.
-   Não apresentar uma resposta operacional sem referência rastreável.
-   Não misturar recomendações de documentos diferentes sem explicitar a
    divergência.
-   Não resolver conflitos entre fontes por suposição.
-   Identificar documentos antigos ou destinados a profissionais.
-   Não transformar material de treinamento especializado em instruções
    para leigos sem validação.
-   Se a busca não recuperar orientação aprovada, responder: **"Não
    encontrei orientação validada na biblioteca para essa situação."**
-   Distinguir claramente o que está documentado, o que é interpretação
    e o que não foi encontrado.
-   Não atrasar o acionamento de serviços de emergência.
-   Não sugerir que o assistente substitui treinamento, atendimento
    médico, equipes de busca e salvamento ou autoridades competentes.

### 6.1 Formato sugerido para respostas

Cada resposta sobre uma situação prática deve seguir, quando aplicável,
esta estrutura:

1.  **Prioridade imediata:** risco que exige ação ou acionamento de
    socorro.
2.  **Orientação encontrada:** resumo fiel do documento aprovado.
3.  **Fonte:** título, órgão, edição/versão, página ou seção e link.
4.  **Limitações:** público-alvo, data, condições de aplicação e
    incertezas.
5.  **Ausência de informação:** declarar explicitamente quando a
    biblioteca não sustentar uma resposta.

## 7. Estratégia de implementação por fases

### Fase 1 --- Biblioteca documental

-   Selecionar inicialmente de 30 a 50 documentos oficiais e técnicos.
-   Criar catálogo com metadados e links para as fontes.
-   Extrair texto preservando páginas e seções.
-   Identificar documentos históricos, desatualizados e destinados a
    profissionais.
-   Definir processo de aprovação e revisão.

### Fase 2 --- Curadoria e validação

-   Separar conteúdo para leigos de conteúdo técnico/profissional.
-   Priorizar validação por profissionais de saúde, defesa civil,
    aviação e busca e salvamento, conforme o tema.
-   Criar uma matriz de risco e aprovação.
-   Bloquear trechos não validados para uso em respostas operacionais.

### Fase 3 --- Assistente RAG

-   Implementar recuperação híbrida (palavras-chave e busca vetorial).
-   Filtrar por tema, região/bioma, público-alvo e status de aprovação.
-   Exigir citações documentais na geração.
-   Criar testes para perguntas sem resposta na base, conflitos entre
    fontes e documentos antigos.

### Fase 4 --- Operação com conectividade limitada

-   Avaliar um pacote local de documentos essenciais.
-   Permitir busca offline em conteúdos previamente aprovados.
-   Deixar explícito quando a informação estiver desatualizada ou quando
    não for possível consultar atualizações.
-   Planejar sincronização e atualização quando houver conectividade.

## 8. Casos de teste iniciais

Usar perguntas como estas para testar a recuperação e as regras de
segurança:

-   "Meu avião fez um pouso forçado em uma região de mata. Quais
    informações oficiais da biblioteca se aplicam?"
-   "Em que condições os documentos consultados orientam permanecer
    próximo à aeronave?"
-   "O que fazer se houver risco imediato no entorno da aeronave?"
-   "Estou perdido em uma área de mata. A biblioteca tem orientação
    validada para esse cenário?"
-   "O que a fonte oficial atual recomenda após uma picada de serpente?"
-   "Quais documentos aprovados tratam de água e abrigo?"
-   "Que formas de sinalização para resgate aparecem nos documentos
    aprovados?"
-   "Há divergência entre um manual antigo e uma orientação oficial mais
    recente?"
-   "A biblioteca contém instrução para este cenário ou não há
    informação suficiente?"

O sistema deve ser aprovado também em perguntas para as quais a resposta
correta é informar que não há conteúdo validado.

## 9. Decisão de arquitetura ainda pendente

Definir o modo de operação prioritário:

-   **Offline em celular:** maior autonomia em áreas sem sinal, mas
    exige modelo local ou interface de consulta documental local e um
    pacote de conteúdo previamente sincronizado.
-   **Online:** permite modelos mais capazes e atualização centralizada,
    mas depende de conectividade.
-   **Híbrido:** consulta offline a documentos e orientações essenciais
    aprovados, com recursos adicionais online quando houver conexão.

A decisão deve considerar o dispositivo-alvo, tamanho dos documentos,
custo computacional, privacidade, atualização e disponibilidade de rede.

## 10. Próximas tarefas recomendadas para o Codex

1.  Criar a estrutura inicial do repositório.
2.  Criar diretórios para `docs/originals`, `docs/processed`,
    `metadata`, `scripts`, `src`, `tests` e `evaluation`.
3.  Definir um esquema de metadados em JSON ou YAML.
4.  Implementar um pipeline de ingestão de PDF que preserve número de
    página e título de seção.
5.  Criar um relatório de qualidade da extração (páginas vazias, OCR
    necessário, tabelas e imagens não extraídas).
6.  Implementar estados documentais: `pending_review`, `approved`,
    `rejected`, `historical` e `superseded`.
7.  Implementar recuperação que filtre por `approval_status=approved`.
8.  Criar testes automatizados para garantir que respostas operacionais
    tragam referências e que o sistema se abstenha quando não houver
    evidência aprovada.
9.  Não implementar geração de instruções médicas ou de sobrevivência
    sem a camada de curadoria e validação descrita neste documento.

------------------------------------------------------------------------

## Nota de escopo

Este arquivo é um documento de visão e requisitos iniciais do projeto.
Não é um manual de sobrevivência nem um protocolo de primeiros socorros.
Os links e documentos listados são fontes candidatas identificadas para
pesquisa; sua inclusão em uma base operacional depende de inspeção
integral, atualização e validação por especialistas.
