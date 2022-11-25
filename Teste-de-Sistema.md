# Introdução ao Teste
Os Testes do Sistema são realizados através de classes especificas que se encontram no diretório _src\test\org\fpij\jitakyoei\model_.

Cada Classe nessa pasta se encarrega de testar por completo uma funcionalidade do sistema em seu todo.

# Testes Realizados
## Classe AlunoDao

Nessa classe testamos todos os métodos que um aluno teria e os métodos da classe DAO. 

Temos um total de 72 testes para garantir que as funcionalidades de captura e atualização de valores de uma classe Aluno e de uma dentro do Array DAO estejam funcionando, além das funcionalidades de salvar e remover informações no banco de dados.

## Classe EnderecoDao

Nessa classe testamos todos os métodos que um endereço teria e os métodos da classe DAO. 

Temos um total de 2 testes para garantir que as funcionalidades de captura e atualização de valores de uma classe Endereco e de uma dentro do Array DAO estejam funcionando, além das funcionalidades de salvar e remover informações no banco de dados.

## Classe FiliadoDao

Nessa classe testamos todos os métodos que um filiado teria e os métodos da classe DAO. 

Temos um total de 2 testes para garantir que as funcionalidades de captura e atualização de valores de uma classe Filiado e de uma dentro do Array DAO estejam funcionando, além das funcionalidades de salvar e remover informações no banco de dados.


## Classe ProfessorDao

Nessa classe testamos todos os métodos que um professor teria e os métodos da classe DAO. 

Temos um total de 3 testes para garantir que as funcionalidades de captura e atualização de valores de uma classe Professor  e de uma dentro do Array DAO estejam funcionando, além das funcionalidades de salvar e remover informações no banco de dados.

## Classe AlunoValidator

Nessa classe testamos a classe AlunoValidator e todas as possíveis instâncias em que um campo não é preenchido corretamente pelo usuário.

Temos um total de 34 testes para garantir que a o validador apenas aceite casos onde todas as informações do aluno estejam preenchidas.