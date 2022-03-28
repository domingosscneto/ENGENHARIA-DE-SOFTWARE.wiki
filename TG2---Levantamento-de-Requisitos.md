Atualize a Wiki do projeto com os artefatos gerado a partir da engenharia de requisitos do sistema.

1. Cada membro do grupo gera uma lista sucinta dos requisitos.
2. O grupo se reúne para consolidar os requisitos iniciais.
3. O grupo prioriza a lista de requisitos.
A lista de requisitos deve ter as seguintes colunas:

• Número do requisito

• Descrição

• Classificação (RF: Requisito Funcional; RNF: Requisito Não Funcional)

• Dependências (Números de outros requisitos, os quais o requisito é dependente)

• Esforço (Para desenvolver: Alto; Médio; Baixo)

• Relevância (Para o negócio: Alta; Média; Baixa)

• Risco (Para o projeto: Alto; Médio; Baixo)

Ordene a tabela pela prioridade do requisito.

Número do requisito | Descrição | Classificação | Dependências | Esforço | Relevância | Risco
:--------: | :-----: | :------: | :------: | :------: | :------: | :------:
01 | Sistema utiliza tais softwares para sua criação e armazenamento de dados: Dolby Audio, Javascript, python e bdd Amazon AWS | RNF | Nenhuma | Médio | Alta | Baixo |
02 | Sistema somente pode ser utilizado através de uma autenticação do usuário | RF | 01 | Baixo | Alta | Baixo |
03 | Usuário consegue realizar uma busca a partir de nomes de celebridades, nomes de conteúdos ou tipos de conteúdos| RF | Nenhuma | Médio | Alta | Baixo |
04 | Usuário consegue criar e acessar diversos perfis em uma mesma conta e compartilha-la em diversos dispositivos | RF | 02 | Médio | Alta | Baixo |
05 | Sistema apresenta um termo de privacidade e segurança ao acessar o software | RNF | Nenhuma | Médio | Alta | Baixo |
06 | Sistema apresenta uma interface e carregamento Velozes | RNF | 01 | Alto | Alta | Baixo |
07 | Sistema cria diretórios para o armazenamento de diferente estilos de filmes. | RF | 01 | Baixo | Alta| Baixo |
08 | Sistema mostra lista de conteúdos que possuem a maior qualidade de imersão em 3D | RF | 06,07 | Baixo | Media | Baixo |
09 | Usuário da like nos conteúdos que gostou e deslike no que não gostou | RF | 04 | Baixo | Media | Baixo |
10 | Usuário cria de lista para conteúdos que deseja assistir ou conteúdos favoritos | RF | 04 | Baixo | Baixo | Baixo |
11 | Usuário pode continuar assistindo de onde parou ou reassistir do começo | RF | 01 | Baixo | Médio| Baixo |
12 | Sistema apresente diversos planos com diversos preços | RF | 01 | Baixo | Alta | Alto |
