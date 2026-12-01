# Município Seguro

Projeto colaborativo e independente que busca apoiar a segurança da informação nas prefeituras brasileiras, com materiais de referência em linguagem acessível.

> **Aviso importante.** Este projeto não é uma iniciativa oficial de governo e os materiais aqui reunidos não substituem a análise jurídica e técnica de cada município. Os documentos são modelos de referência: precisam ser avaliados e adaptados antes de qualquer adoção oficial, e utilizá-los não garante, por si só, conformidade com a LGPD ou com qualquer outra norma.

## Sobre o projeto

O Município Seguro nasceu como um projeto desenvolvido por alunos da Fatec Araraquara (Centro Paula Souza), Luiz André Almeida dos Santos e Pedro de Oliveira Pelegrino. A proposta é oferecer a prefeituras, especialmente às que têm pouca estrutura de tecnologia, um ponto de partida claro para organizar a proteção de suas informações.

Prefeituras guardam dados de saúde, cadastros de programas sociais, folha de pagamento e informações tributárias. Quando um computador é infectado, uma senha é roubada ou um arquivo é enviado à pessoa errada, o efeito atinge o atendimento ao cidadão e pode expor dados pessoais.

## Por que o projeto foi criado

Muitos municípios brasileiros não têm equipe de tecnologia, servidores especializados ou orçamento para contratar consultorias. Ao mesmo tempo, precisam lidar com exigências de proteção de dados e com ameaças como golpes por mensagem falsa e sequestro de dados.

O projeto busca contribuir com materiais que:

- usem linguagem simples, compreensível também por quem não é da área de informática;
- tenham um nível de proteção básico e realista, possível de alcançar sem ferramentas caras;
- deixem claro o que decorre de obrigação legal e o que é boa prática;
- sejam abertos, para que possam ser consultados, adaptados e melhorados por qualquer pessoa.

## O que há neste repositório

| Pasta / arquivo | Conteúdo |
|---|---|
| [`Politica-de-Seguranca-da-Informacao/`](./Politica-de-Seguranca-da-Informacao) | Modelo de Política Municipal de Segurança da Informação (PMSI), redigido em formato de lei municipal. |
| [`Conteudo-para-Treinamento/`](./Conteudo-para-Treinamento) | Materiais de treinamento e conscientização para servidores, gestores e terceirizados. |
| [`Casos-de-Uso/`](./Casos-de-Uso) | Exemplos práticos de situações de segurança da informação no dia a dia de uma prefeitura. |
| [`CONTRIBUTING.md`](./CONTRIBUTING.md) | Orientações para quem deseja contribuir com o projeto. |

### Modelo de Política Municipal de Segurança da Informação (PMSI)

O modelo reúne, em formato de lei municipal, regras para proteger as informações, os sistemas, os equipamentos e os dados pessoais sob responsabilidade da administração. O documento está organizado em três partes:

- **Parte I, apresentação e disposições iniciais:** como usar o modelo, objetivos, princípios, abrangência e conceitos.
- **Parte II, regras de segurança da informação:** responsabilidades, senhas e autenticação, controle de acesso, uso de equipamentos, internet e e-mail, mídias removíveis, proteção de dados pessoais, armazenamento de arquivos, cópias de segurança, atualizações, segurança física, trabalho remoto, serviços em nuvem e treinamento.
- **Parte III, prevenção, responsabilidades e disposições finais:** comunicação e resposta a incidentes, continuidade dos serviços, fiscalização, revisão da política e disposições finais.

Além do texto da lei, o documento traz dois tipos de recuadro:

- **Explicação:** conta por que o assunto é importante, que problema a regra evita e traz exemplos práticos. Não faz parte do texto da lei e pode ser retirada da versão enviada à Câmara ou aproveitada na justificativa do projeto.
- **Nota de adaptação:** aponta o que cada município precisa conferir, decidir ou submeter à assessoria jurídica.

O documento também indica, em cada capítulo, se a regra decorre de **obrigação legal** (com a fonte) ou de **boa prática** (guias da ANPD e do Governo Federal, CERT.br, NIST, CIS).

## Quem pode utilizar

Os materiais foram pensados para:

- **prefeituras e secretarias**, como base para estruturar sua própria política;
- **servidores responsáveis por tecnologia ou segurança da informação**, inclusive quando acumulam outras funções ou atuam por meio de empresa contratada ou consórcio;
- **encarregados pelo tratamento de dados pessoais, assessorias jurídicas e controle interno**, como material de apoio à revisão;
- **instrutores e gestores**, que podem aproveitar os conteúdos de treinamento e os casos de uso;
- **estudantes, pesquisadores e membros da comunidade** interessados no tema.

## Como utilizar e adaptar

O modelo não é uma lei pronta para publicação. Uma sequência sugerida de uso:

1. **Leia o documento inteiro** antes de começar a adaptar.
2. **Preencha os campos editáveis**, que aparecem entre colchetes e em negrito, como `[NOME DO MUNICÍPIO]`, `[NÚMERO]` e `[DATA]`. Valores numéricos entre colchetes, como `[12] caracteres` ou `[90] dias`, são sugestões que o município pode ajustar à sua realidade.
3. **Adapte à estrutura local.** Muitas prefeituras não têm secretaria de TI. Por isso o texto fala em "setor responsável pela tecnologia da informação", que pode ser um setor, um servidor designado, um consórcio ou uma empresa contratada.
4. **Defina a forma do ato.** O modelo está redigido como lei, mas a escolha entre lei e decreto depende da Lei Orgânica e deve ser definida pela assessoria jurídica.
5. **Solicite a revisão** da Procuradoria ou assessoria jurídica, do controle interno e do encarregado pelo tratamento de dados pessoais.
6. **Aprove, publique e divulgue** para todos, e organize o treinamento dos servidores.

O documento inclui, ao final, uma lista de pontos de adaptação e análise jurídica, com os itens que cada município deve conferir antes de aprovar ou publicar.

### Limites do que é oferecido

- Os materiais não são aprovados juridicamente por nenhum município.
- O modelo não cria cargos, funções ou penalidades. O regime disciplinar segue o estatuto dos servidores e a legislação local.
- Normas e regulamentos mudam. Confira sempre o texto vigente da legislação e das resoluções citadas, em especial as da ANPD.
- As regras simplificadas para agentes de tratamento de pequeno porte (Resolução CD/ANPD nº 2/2022) não devem ser presumidas aplicáveis aos municípios.

## Como participar e contribuir

Toda contribuição é bem-vinda, desde correções de texto até novos casos de uso e sugestões de melhoria. Algumas formas de ajudar:

- **Revisar o conteúdo**, apontando erros, trechos confusos ou informações desatualizadas.
- **Sugerir melhorias** à política, aos materiais de treinamento ou aos casos de uso.
- **Compartilhar experiências** de servidores, profissionais de TI, encarregados e profissionais do direito que atuam na administração pública.
- **Propor novos casos de uso** a partir de situações reais, sem expor dados pessoais ou informações de órgãos específicos.
- **Abrir uma *issue*** para relatar problemas ou discutir ideias.

Antes de contribuir, leia o [`CONTRIBUTING.md`](./CONTRIBUTING.md), que reúne as orientações para participar do projeto.

## Aviso legal

Este repositório reúne materiais de caráter informativo e educacional, produzidos de forma independente. Eles não constituem aconselhamento jurídico, não representam posição oficial de qualquer órgão público e não garantem conformidade com a LGPD ou com outras normas. A responsabilidade pela decisão de adotar, adaptar ou não os materiais é de cada município, que deve contar com a revisão de sua assessoria jurídica e de seus responsáveis técnicos.

## Autores

Projeto produzido pelos alunos **Luiz André Almeida dos Santos** e **Pedro de Oliveira Pelegrino**, da Fatec Araraquara (Centro Paula Souza).

## Licença

Defina aqui a licença do repositório (por exemplo, uma licença Creative Commons para os documentos) e inclua o arquivo `LICENSE` na raiz do projeto.
