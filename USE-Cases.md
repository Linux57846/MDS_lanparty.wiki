Tendo como base o exercício das aulas passadas, criar uma página na wiki do projecto para colocar os Use Cases:

Identificar os actores do sistema;
Identificar os Use Cases do sistema;
Identificar as acções comuns entre vários use cases;
Descrever cada um dos Use Cases identificados:
Descrever o comportamento "normal"
Descrever o comportamento "alternativo";
Desenhar o diagrama de Use Cases usando o Visual Paradigm;
Exportar o diagrama de Use Cases e adicioná-lo à página de Use Cases
<img width="870" height="487" alt="LanParty" src="https://github.com/user-attachments/assets/c46474f7-8189-477a-918c-90a30d72f651" />
<img width="870" height="487" alt="LanParty" src="https://github.com/user-attachments/assets/c4a50071-5523-464f-b727-800910f2fede" />


## **1. Identificação de Atores (Utilizadores do Sistema)**
Quem vai interagir diretamente com o sistema da LAN Party:

**Participante / Aluno**: Inscreve-se no evento, inscreve-se em torneios, consulta os resultados.

**Participante Externo**: Inscreve-se no evento, efetua o pagamento da inscrição, inscreve-se em torneios, consulta os resultados.

**Organizador (NEEI)**: Gere as inscrições, valida pagamentos de externos, gere os torneios (criação, alinhamento de equipas/jogadores) e atualiza os resultados em tempo real.

**Administrador do Sistema**: Gere contas, permissões e a configuração geral da plataforma.


## **2. Identificação de Funcionalidades (Exemplo para a "Lista de Funcionalidades")**
Cada funcionalidade deve ter um identificador único, uma breve descrição e os utilizadores associados.

Func. 1: **Registo e Autenticação de Utilizador**

Descrição: Permite aos utilizadores criarem uma conta na plataforma utilizando o email (institucional ou pessoal) e iniciarem sessão.

Utilizadores: Participante, Participante Externo, Organizador, Administrador.

Func. 2: **Gestão de Inscrições na LAN Party**

Descrição: Permite aos participantes preencherem os dados para garantir o seu lugar no evento (limitado a cerca de 5000 inscrições).

Utilizadores: Participante, Participante Externo.

Func. 3: **Processamento de Pagamentos**

Descrição: Permite aos participantes externos efetuarem o pagamento da taxa de inscrição de forma segura através do sistema.

Utilizadores: Participante Externo.

Func. 4: **Inscrição em Torneios**

Descrição: Permite aos participantes inscritos no evento candidatarem-se aos diferentes torneios de eSports/jogos disponíveis.

Utilizadores: Participante, Participante Externo.

Func. 5: **Gestão de Torneios e Resultados em Tempo Real**

Descrição: Permite à organização criar chaves de torneios (brackets), atualizar os scores/resultados durante os jogos e publicá-los para consulta em tempo real.

Utilizadores: Organizador (para gerir/atualizar), Participante, Participante Externo (para consultar).


## 3. Ideias para os Use Cases (Casos de Utilização)
Para a nova página de Use Cases na vossa Wiki (e posterior modelação no Visual Paradigm), aqui têm exemplos práticos adaptados ao vosso cenário:

Atores Principais:
Participante / Participante Externo

Organizador (NEEI)

Principais Use Cases (UC):
UC01 - Inscrever na LAN Party

Ator: Participante / Participante Externo

Comportamento Normal: O utilizador preenche o formulário de inscrição, o sistema valida os dados, verifica a lotação (limite de 5000) e regista a inscrição. No caso do externo, é gerada uma referência de pagamento.

Comportamento Alternativo: Se o evento já estiver esgotado, o sistema coloca o utilizador numa lista de espera. Se o pagamento do externo expirar, a inscrição é cancelada.

UC02 - Efetuar Pagamento

Ator: Participante Externo

Comportamento Normal: O utilizador seleciona o método de pagamento, insere os dados e o sistema valida a transação, atualizando o estado da inscrição para "Confirmada".

Comportamento Alternativo: O pagamento é recusado pelo banco; o sistema notifica o utilizador para tentar novamente.

UC03 - Inscrever em Torneio

Ator: Participante / Participante Externo (com inscrição validada)

Comportamento Normal: O utilizador escolhe um torneio disponível, submete a equipa ou o seu nome individual e o sistema valida a vaga.

Comportamento Alternativo: O torneio já atingiu o limite máximo de participantes; o sistema rejeita a inscrição.

UC04 - Gerir Torneios e Resultados

Ator: Organizador

Comportamento Normal: O organizador acede ao painel de gestão, cria o torneio, gera os confrontos e insere os resultados das partidas à medida que acontecem, ficando imediatamente visíveis na plataforma em tempo real.

Comportamento Alternativo: O organizador precisa de editar um resultado inserido incorretamente devido a um erro humano ou contestação.

Ações Comuns (Exemplo de Include / Extend):
Autenticar Utilizador: Um caso de uso comum que é pré-requisito (include) para quase todas as ações (inscrever, pagar, gerir torneios).