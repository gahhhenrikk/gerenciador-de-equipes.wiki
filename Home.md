Bem vindo ao gerenciador-de-equipes wiki!

# gerenciador-de-equipes

_Um gerenciador de <ins>equipes</ins> para um <ins>técnico/treinador</ins>_
***
### Nome do caso de uso: Gerenciar <ins>treino</ins>
> Este caso de uso representa o gerenciamento do <ins>plano de treino</ins>. O gerenciamento se inicia após o Técnico/Treinador vincular a <ins>equipe</ins> no <ins>sistema.</ins>
 - Ator
   - Técnico/Treinador
#### Pré-condições:
> O Técnico/Treinador estar cadastrado, a equipe e o <ins>esporte</ins> estarem vinculados e os <ins>atletas</ins> estarem cadastrados na equipe.  
#### Pós-condições:
> O Técnico/Treinador gerencia o <ins>plano de treino</ins>.
#### Requisitos Especiais: 
> Nenhum
#### Fluxo Básico:
   1. O caso de uso se inicia quando técnico/treinador fez todos os tipos de cadastros e vinculações (O Técnico/Treinador estar cadastrado, a equipe e o esporte estarem vinculados e os atletas estarem cadastrados na equipe)
   2. O sistema disponibiliza o plano de treino feito e salvo antes 
   3. O técnico/treinador escolhe o plano de treino que quer gerenciar
   4. O sistema possibilita usuário buscar, inserir, alterar e deletar os dados do mesmo.
#### Fluxo Alternativo:
  * No passo 2, caso não estiver feito nenhum plano de treino, não estará disponível nada no dashboard.
  * No passo 3, caso não estiver feito nenhum plano de treino, não estará disponível nada no dashboard.

***

### Nome do caso de uso: Gerenciar <ins>Estratégia</ins> <ins>Equipe</ins>
> Este caso de uso representa o gerenciamento de estratégia. O gerenciamento se inicia após o Técnico/Treinador vincular a equipe no sistema.
 - Atores: 
   - Técnico/Treinador.
#### Pré-Condições: 
> O Técnico/Treinador estar cadastrado, a equipe e o esporte estarem vinculados e os atletas estarem cadastrados na equipe.  
#### Pós-Condições: 
> O Técnico/Treinador gerencia o <ins>plano de estratégia</ins>.
#### Requisitos especiais: 
> Nenhum
#### Fluxo Básico:
   1. O caso de uso se inicia quando técnico/treinador fez todos os tipos de cadastros e vinculações (O Técnico/Treinador estar cadastrado, a equipe e o esporte estarem vinculados e os atletas estarem cadastrados na equipe.  )
   2. O sistema disponibiliza o plano de treino feito e salvo antes 
   3. O técnico/treinador escolhe o plano de treino que quer gerenciar
   4. O sistema possibilita usuário buscar, inserir, alterar e deletar os dados do mesmo	
#### Fluxo Alternativo:
  * No passo 2, caso não estiver feito nenhum plano de treino, não estará disponível nada no dashboard.
  * No passo 3, caso não estiver feito nenhum plano de treino, não estará disponível nada no dashboard.

***

### Nome do caso de uso: Criar plano de treino
> Este caso de uso representa a criação de um plano de treino. A criação do treino se inicia após o Técnico/Treinador vincular a equipe no sistema.
 - Atores: 
   - Técnico/Treinador.
#### Pré-Condições: 
>A equipe estar vinculada.  
#### Pós-Condições: 
> Plano de treino criado. 	
#### Requisitos especiais: 
> Nenhum
#### Fluxo Básico:
   1. O técnico/treinador realiza o cadastro no sistema com seus dados.
   2. O técnico/treinador vincula sua equipe, inserindo nome da equipe, atletas, etc.
   3. O sistema habilita a criação de um plano de treino.
   4. O técnico/treinador cria um plano de treino específico para a equipe.
   5. O sistema salva automaticamente o plano de treino criado, e fica disponível no dashboard para o gerenciamento.
#### Fluxo Alternativo:
  * No passo 1, se o usuário não quiser realizar o cadastro do técnico, pula para o passo 2. Não é obrigatório realizar o cadastro do técnico naquele momento, pode ser feito depois.
  * No passo 3, o sistema só habilita a criação do plano de estratégia após realizar o passo 2. 

***

### Nome do caso de uso : Criar plano de estratégia
> Este caso de uso representa a criação de um plano de estratégia. A criação do treino se inicia após o Técnico/Treinador vincular a equipe no sistema.
- Atores: 
  - Técnico/Treinador.
#### Pré-Condições: 
> A equipe estar vinculada.  
#### Pós-Condições: 
> Plano de estratégia criado. 	
#### Requisitos especiais: 
> Nenhum
#### Fluxo Básico:
   1. O técnico/treinador realiza o cadastro no sistema com seus dados.
   2. O técnico/treinador vincula sua equipe, inserindo nome da equipe, atletas, etc.
   3. O sistema habilita a criação de um plano de estratégia.
   4. O técnico/treinador cria um plano de estratégias específico para a equipe.
   5. O sistema salva automaticamente o plano de estratégia criado, e fica disponível no dashboard para o gerenciamento.
#### Fluxo Alternativo:
  * No passo 1, se o usuário não quiser realizar o cadastro do técnico, pula para o passo 2. Não é obrigatório realizar o cadastro do técnico naquele momento, pode ser feito depois.
  * No passo 3, o sistema só habilita a criação do plano de estratégia após realizar o passo 2.

***

### Nome do caso de uso: Cadastrar Técnico/Treinador
> Este caso de uso representa o cadastro do Técnico/Treinador, que será o responsável por usar e gerenciar o sistema.
 - Atores: 
   - Técnico/Treinador.
#### Pré-Condições: 
> Vincular a equipe.
#### Pré-Condições: 
> Técnico/treinador cadastrado
#### Requisitos especiais: 
> Nenhum
#### Fluxo Básico:
   1. O técnico/treinador irá inserir seus dados para se cadastrar no sistema
   2. O sistema verifica se todos dados foram completados e verifica se está correto
   3. O técnico/treinador finaliza seu cadastro
   4. O sistema salva os dados do técnico/treinador
   5. O sistema possibilita usuário buscar, inserir, alterar e deletar os dados do mesmo
#### Fluxo Alternativo:
  * No passo 2, caso estiver incorreto ou faltando dados, o sistema irá mostrar um aviso para concertar, só irá continuar processo após estiver tudo correto.

***

### Nome do caso de uso: Vincular equipe
> Este caso de uso representa a vinculação da equipe. Se inicia após realizar o cadastro do Técnico/Treinador.
 - Atores: 
   - Técnico/Treinador.
#### Pré-Condições: 
> Atletas cadastrados e tipo de esporte vinculado.
#### Pós-Condições:
> Equipe vinculada 
#### Requisitos especiais: 
> Nenhum
#### Fluxo Básico:
   1. O técnico/treinador vincula sua equipe, inserindo nome da equipe, atletas, etc.
   2. O sistema verifica se todos dados foram completados e verifica se está correto
   3. O técnico/treinador finaliza o cadastro da equipe
   4. O sistema vincula a equipe e salva os dados cadastrados.
   5. O sistema possibilita usuário buscar, inserir, alterar e deletar os dados do mesmo	
#### Fluxo Alternativo:
  * No passo 2, caso estiver incorreto ou faltando dados, o sistema irá mostrar um aviso para concertar, só irá continuar o processo após estiver tudo correto.

***

#### Nome do caso de uso : Vincular tipo de esporte
> Este caso de uso representa a vinculação do tipo de esporte (qualquer esporte). Se inicia após vincular a equipe.
 - Atores: 
   - Técnico/Treinador.
#### Pré-Condições: 
> A equipe precisa estar vinculada.
#### Pós-Condições: 
> Tipo de esporte vinculado.
#### Requisitos especiais: 
> Nenhum
#### Fluxo Básico:
   1. O caso de uso se inicia quando técnico/treinador entra na tela de vincular o tipo de esporte e realiza o cadastro (tipo de esporte)
   2. O sistema verifica se todos dados foram completados e verifica se está correto
   3. O técnico/treinador finaliza o cadastro do tipo de esporte
   4. O sistema vincula o tipo de esporte na equipe
   5. O sistema possibilita usuário buscar, inserir, alterar e deletar os dados do mesmo	
#### Fluxo Alternativo:
  * No passo 2, caso estiver incorreto ou faltando dados, o sistema irá mostrar um aviso para concertar, só irá continuar 
o processo após estiver tudo correto.

***

### Nome do caso de uso : Cadastrar <ins>atletas</ins>
> Este caso de uso representa o cadastro de todos atletas da equipe. Se inicia após vincular a equipe.
 - Atores: 
   - Técnico/Treinador.
#### Pré-Condições: 
> A equipe precisa estar vinculada.
#### Pós-Condições:  
> Atletas cadastrados na equipe.
#### Requisitos especiais: 
> Nenhum
#### Fluxo Básico:
   1. O caso de uso se inicia quando técnico/treinador entra na tela de cadastrar atletas da equipe
   2. O sistema pede as informações básicas do atleta para realizar o cadastro
   3. O sistema verifica se todos dados foram completados e verifica se está correto
   4. O técnico/treinador finaliza o cadastro de atletas
   5. O sistema salva os atletas e vincula os mesmos na equipe.
#### Fluxo Alternativo:
  * No passo 1, o usuário tem a opção de cadastrar depois, ou no momento que estiver na tela de cadastro principal.
  * No passo 3, caso estiver incorreto ou faltando dados, o sistema irá mostrar um aviso para concertar, só irá continuar o processo após estiver tudo correto.

***




