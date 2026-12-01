# Caso de Uso 06 — Falha de sistema e recuperação por backup

## 1. Cenário

Um sistema municipal utilizado para registrar atendimentos fica indisponível após uma falha técnica. A equipe de TI identifica que pode ser necessário recuperar dados a partir de uma cópia de segurança.

Em um cenário mais grave, um ataque bloqueia arquivos ou bancos de dados utilizados por um serviço municipal.

## 2. Objetivo

Demonstrar como o Município deve verificar a existência e a integridade das cópias de segurança e organizar a recuperação, priorizando os serviços essenciais.

## 3. Pessoas e áreas envolvidas

- Setor responsável pela TI;
- responsável pela segurança da informação;
- gestor da unidade usuária do sistema;
- autoridade máxima, quando houver ativação do plano de continuidade;
- fornecedor do sistema, quando contratado;
- equipes responsáveis pelo atendimento ao cidadão.

## 4. Fluxo de atuação

### Etapa 1 — Identificação e comunicação

1. A unidade afetada comunica a indisponibilidade ao canal definido pelo Município.
2. O setor de TI verifica a extensão da falha e se há indícios de incidente de segurança.
3. Se houver suspeita de ataque, acesso indevido ou perda de dados, aplica-se também o procedimento de comunicação e resposta a incidentes.
4. O gestor informa quais atividades e atendimentos foram afetados.

### Etapa 2 — Verificação das cópias

1. O setor de TI consulta a relação de sistemas e informações incluídos nas rotinas de backup.
2. Verifica a data e o resultado da última cópia concluída.
3. Confirma se há cópia separada da rede principal e protegida contra acesso indevido.
4. Avalia se a cópia está íntegra e adequada para recuperação.
5. Se o sistema for de fornecedor, consulta o contrato e aciona o suporte previsto.

### Etapa 3 — Recuperação

1. O responsável técnico define, com o gestor da unidade, a ordem de recuperação.
2. Os serviços essenciais recebem prioridade.
3. A restauração é realizada a partir de cópia segura e verificada.
4. São verificadas a integridade dos dados e a disponibilidade do sistema antes da retomada do uso.
5. Credenciais que possam ter sido expostas são substituídas, quando aplicável.
6. A unidade confirma que consegue retomar suas atividades.

### Etapa 4 — Continuidade durante a indisponibilidade

Se o sistema não puder ser recuperado imediatamente:

1. A administração avalia a ativação do plano de continuidade.
2. A unidade utiliza o procedimento alternativo previamente definido, como formulários em papel para registrar atendimentos.
3. Os registros temporários são protegidos e guardados adequadamente.
4. Após o retorno do sistema, as informações são lançadas conforme procedimento definido pelo Município, evitando duplicidade ou perda.

### Etapa 5 — Registro e melhoria

1. O setor de TI registra a falha, as cópias utilizadas, os resultados e as correções.
2. O responsável pela segurança da informação acompanha as providências.
3. Se houve incidente grave, é elaborado relatório com causas, impactos e melhorias.
4. Problemas identificados nas rotinas de backup são corrigidos e os testes de recuperação são mantidos.

## 5. Cuidados importantes

- Fazer backup não é suficiente: é necessário verificar falhas e testar a recuperação.
- Pelo menos uma cópia deve permanecer separada da rede principal e do local dos equipamentos, conforme o modelo.
- O acesso às cópias deve ser restrito.
- A periodicidade mínima sugerida no modelo é semanal para informações em geral e diária para sistemas críticos, sujeita à adaptação municipal.
- O modelo prevê teste de recuperação de amostra ao menos a cada `[6 (seis) meses]`.
- O plano e os contatos de emergência devem estar disponíveis mesmo quando os sistemas estiverem fora do ar.

## 6. Resultado esperado

O Município recupera os dados e os serviços de forma controlada, reduz o tempo de indisponibilidade e mantém, quando necessário, uma alternativa para que serviços essenciais continuem funcionando.

## 7. Relação com a PMSI

- Arts. 80 a 87: cópias de segurança e recuperação;
- Arts. 134 a 141: resposta a incidentes e restauração dos serviços;
- Arts. 142 a 148: continuidade dos serviços públicos.

## 8. Adaptações necessárias pelo município

Identificar sistemas críticos, responsáveis, fornecedores, periodicidade de backup, local das cópias, procedimento de teste e ordem de recuperação. Cada unidade deve definir alternativas viáveis para manter os serviços essenciais, com atenção à proteção dos registros em papel e ao lançamento posterior nos sistemas.
