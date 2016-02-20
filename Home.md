# _Plugin_ de sincronismo do Zimbra com o Active Directory

## Requisitos

1. :white_check_mark: - O _plugin_ deve sincronizar os usuários contidos na árvore do AD no Zimbra
2. :white_check_mark: - O _plugin_ deve sincronizar as mudanças realizadas em um usuário no AD com o respectivo usuário no Zimbra
3. :white_check_mark: - O _plugin_ deve sincronizar as mudanças realizadas em um usuário no Zimbra com o respectivo usuário no AD
4. :white_check_mark: - O _plugin_ deve permitir que a alteração de senha de um usuário no Zimbra se reflita no AD
5. :white_check_mark: - O _plugin_ deve permitir que o usuário mude a senha no Zimbra caso estiver habilitada a opção para mudança de senha no próximo login no AD
6. :white_check_mark: - O _plugin_ deve impedir que o usuário faça o login no Zimbra caso a conta dele tenha expirado no AD
7. :white_check_mark: - O _plugin_ deve sincronizar as listas de distribuição do Zimbra com os grupos de distribuição do AD
8. :white_check_mark: - O _plugin_ deve incluir um usuário em uma lista de distribuição do Zimbra caso o mesmo tenha sido inserido no grupo de distribuição correspondente do AD
9. :white_check_mark: - O _plugin_ deve remover um usuário em uma lista de distribuição do Zimbra caso o mesmo tenha sido removido no grupo de distribuição correspondente do AD
10. :white_large_square: - O _plugin_ deve habilitar o acesso ao console de administração do Zimbra para um usuário caso este pertença a um grupo de administração do AD
11. :white_large_square: - O _plugin_ deve impedir o acesso ao console de administração do Zimbra para usuários que não pertençam a um grupo de administração do AD

## Informações do projeto

* [Anotações sobre o formato atual de sincronismo com o AD](anotacoesFormatoAtual)
* [Anotações sobre o desenvolvimento](anotacoesDesenvolvimento)

## Links interessantes

* Criação de contas compartilhadas - https://ithelpdesk.rochester.edu/tiki-download_file.php?fileId=2157