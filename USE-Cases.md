Tendo como base o exercício das aulas passadas, criar uma página na wiki do projecto para colocar os Use Cases:

Identificar os actores do sistema;
Identificar os Use Cases do sistema;
Identificar as acções comuns entre vários use cases;
Descrever cada um dos Use Cases identificados:
Descrever o comportamento "normal"
Descrever o comportamento "alternativo";
Desenhar o diagrama de Use Cases usando o Visual Paradigm;
Exportar o diagrama de Use Cases e adicioná-lo à página de Use Cases


## **1. Identificação de Atores (Utilizadores do Sistema)**
Pensem em quem vai interagir diretamente com o sistema da LAN Party:

Participante / Aluno: Inscreve-se no evento, inscreve-se em torneios, consulta os resultados.

Participante Externo: Inscreve-se no evento, efetua o pagamento da inscrição, inscreve-se em torneios, consulta os resultados.

Organizador (NEEI): Gere as inscrições, valida pagamentos de externos, gere os torneios (criação, alinhamento de equipas/jogadores) e atualiza os resultados em tempo real.

Administrador do Sistema: Gere contas, permissões e a configuração geral da plataforma.


## **2. Identificação de Funcionalidades (Exemplo para a "Lista de Funcionalidades")**
Cada funcionalidade deve ter um identificador único, uma breve descrição e os utilizadores associados (conforme pedido no ponto 10 do vosso enunciado):

Func. 1: Registo e Autenticação de Utilizador

Descrição: Permite aos utilizadores criarem uma conta na plataforma utilizando o email (institucional ou pessoal) e iniciarem sessão.

Utilizadores: Participante, Participante Externo, Organizador, Administrador.

Func. 2: Gestão de Inscrições na LAN Party

Descrição: Permite aos participantes preencherem os dados para garantir o seu lugar no evento (limitado a cerca de 5000 inscrições).

Utilizadores: Participante, Participante Externo.

Func. 3: Processamento de Pagamentos

Descrição: Permite aos participantes externos efetuarem o pagamento da taxa de inscrição de forma segura através do sistema.

Utilizadores: Participante Externo.

Func. 4: Inscrição em Torneios

Descrição: Permite aos participantes inscritos no evento candidatarem-se aos diferentes torneios de eSports/jogos disponíveis.

Utilizadores: Participante, Participante Externo.

Func. 5: Gestão de Torneios e Resultados em Tempo Real

Descrição: Permite à organização criar chaves de torneios (brackets), atualizar os scores/resultados durante os jogos e publicá-los para consulta em tempo real.

Utilizadores: Organizador (para gerir/atualizar), Participante, Participante Externo (para consultar).