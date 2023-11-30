***
## **PROJETO CC6240 - TÓPICOS AVANÇADOS DE BANCO DE DADOS**
![sqlVSnosql (2)](https://github.com/guMirandaa/sqlTOnosql/assets/127452811/39b8bdab-ba59-4a1d-a9bc-fb0c8c5fed1c)
***

### Proposta
Usando a base de dados de exemplo do livro disponível em: https://db-book.com/university-lab-dir/sample_tables-dir/index.html

Foi solicitado que escolhêssemos um dos bancos NoSQL visto em aula ( wide-colum storage, document storage ou graph database ), escrever os scripts necessários para salvar os mesmos dados no formato do banco escolhido e fazer as modificações necessárias nas relações dos dados para armazenar da melhor forma possível no banco NoSQL escolhido.

Além do script para a escrita dos dados no banco, foi solicitado que escrevessemos as mesmas querys realizadas em uma atividadade feita anteriormente.

***
### Detalhes do projeto
A escolha de noSQL da dupla foi _Document Storage (MongoDB)_, uma vez que, os integrantes possuem mais familiaridade com MongoDB.   
As tabelas unificadas foram _classroom, sections, teaches e takes em uma só.   

O MongoDB utiliza um formato de armazenamento JSON, e decidimos agrupar as quatro tabelas mencionadas anteriormente, estabelecendo relações entre as chaves, seguindo a hierarquia de pai para filho. Iniciamos esse processo a partir da tabela "classroom", onde cada sala de aula possui suas "sections" (agrupamos essas duas devido à semelhança em sua relação), que, por sua vez, contêm informações sobre "teaches" e "takes" (agrupamos essas também devido à sua semelhança, distinguindo-se apenas pela grade). As demais tabelas foram mantidas de maneira convencional para facilitar as consultas necessárias. Em termos práticos, é como se a estrutura principal contivesse referências armazenadas em outras tabelas ou documentos, como instrutor, departamento, aluno, cursos, etc.

***
### O projeto
Navegue entre os tópicos pelo menu à direita.
