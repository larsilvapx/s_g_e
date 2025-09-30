# s_g_e
Sistema de gerenciamento de eventos (para apresentação no curso SOFTEX Recife).

Programa conforme os requisitos (POO com herança, encapsulamento, validações, regras de inscrição, check-in e relatórios)
e rodei uma demonstração completa usando um banco SQLite

O que eu fiz (resumo rápido)

Criei as tabelas (eventos, participantes, inscricoes) automaticamente.

Implementei classes:

Evento (superclasse) com validações e atributos privados + getters.

Workshop e Palestra (subclasses) com atributos específicos e detalhes() polimórfico.

Participante.

Repositórios para persistência (Eventos, Participantes, Inscrições).

SistemaEventos como fachada com métodos para:

cadastrar eventos/participantes,

inscrever (verifica lotação e evita duplicados),

cancelar inscrição,

fazer check-in,

listar e buscar eventos,

relatórios: inscritos por evento, eventos com vagas disponíveis e receita total.

Rodei um demo que:

cadastrou 3 eventos (Workshop, Palestra, Meetup),

tentou inscrições (testando lotação e duplicidade),

listou eventos,

buscou por categoria e data,

executou cancelamento e check-in,

exibiu relatórios.

Resultado e onde está o banco

Banco SQLite criado em: DB/eventos.sqlite (arquivo gerado na execução).

A execução de demonstração imprimiu os passos e resultados (inscrições bem-sucedidas, falhas por lotação, check-in, relatórios etc). Trechos da saída foram mostrados na execução que acabei de rodar.
