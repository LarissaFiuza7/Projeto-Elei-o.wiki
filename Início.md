# Modelagem de Sistema de Eleições

## Descrição

O projeto consiste na modelagem e desenvolvimento de um novo sistema de votação eletrônica, denominado UE, que será dividido em dois módulos:

UEv: Unidade de Eleição de Votação (Urna de votação).

UEg: Unidade de Eleição de Gerenciamento (Sistema Eleitoral).

## Funcionalidade

- O módulo UEv deve permitir que o eleitor realize as seguintes ações:

    - Confirmar número de inscrição.

    - Selecionar candidato.

    - Confirmar voto.

    - Alterar escolha de candidato.

    - Votar em branco.

    - Votar nulo.

- Outros pontos importantes:

    - Cada UEv deve suportar eleições para até 8 cargos.

    - Após ser autenticada e carregada pela UEg, a UEv deve funcionar de forma autônoma, sem necessidade de conexão constante com a UEg.

    - A comunicação só será restabelecida para o envio dos votos apurados.

    - Deve ser garantida a impossibilidade de um mesmo eleitor votar mais de uma vez, seja na mesma UEv ou em diferentes.

- O módulo UEg deve garantir:

    - Suporte a até 100 UEv vinculados.

    - Cadastro e validação das UEv conectadas.

    - Disponibilização da lista de candidatos e eleitores para cada UEv.

    - Totalização dos votos recebidos por cada UEv.

    - Apresentação dos resultados em tabelas e gráficos, incluindo:

        - Votos válidos por candidato.

        - Votos brancos e nulos.

        - Relatório de eleitores ausentes.