Bem vindo ao gerenciador-de-equipes wiki!

# gerenciador-de-equipes
_Um gerenciador de equipes para um técnico/treinador_
---------------------------------------------------------------------------------------------------
### Nome do caso de uso: Gerenciar treino
> Este caso de uso representa o gerenciamento do plano de treino. O gerenciamento se inicia após o Técnico/Treinador vincular a equipe no sistema.
 - Ator
   - Técnico/Treinador
#### Pré-condições:
> O Técnico/Treinador estar cadastrado, a equipe e o esporte estarem vinculados e os atletas estarem cadastrados na equipe.  
#### Pós-condições:
> O Técnico/Treinador gerencia o plano de treino.
#### Requisitos Especiais: 
> Nenhum
#### Fluxo Básico:
   **1.** O caso de uso se inicia quando técnico/treinador fez todos os tipos de cadastros e vinculações (O Técnico/Treinador estar cadastrado, a equipe e o esporte estarem vinculados e os atletas estarem cadastrados na equipe.  )
   **2.**  O sistema disponibiliza o plano de treino feito e salvo antes 
   **3.**  O técnico/treinador escolhe o plano de treino que quer gerenciar
   **4.**  O sistema possibilita usuário buscar, inserir, alterar e deletar os dados do mesmo.
#### Fluxo Alternativo:
  * No passo 2, caso não estiver feito nenhum plano de treino, não estará disponível nada no dashboard.
  * No passo 3, caso não estiver feito nenhum plano de treino, não estará disponível nada no dashboard.


### Nome do caso de uso: Gerenciar Estratégia Equipe
> Este caso de uso representa o gerenciamento de estratégia. O gerenciamento se inicia após o Técnico/Treinador vincular a equipe no sistema.
 - Atores: 
   - Técnico/Treinador.
#### Pré-Condições: 
> O Técnico/Treinador estar cadastrado, a equipe e o esporte estarem vinculados e os atletas estarem cadastrados na equipe.  
#### Pós-Condições: 
> O Técnico/Treinador gerencia o plano de estratégia.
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



