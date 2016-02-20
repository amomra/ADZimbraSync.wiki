# Anotações sobre o formato atual de sincronismo com o AD

* O Zimbra já conta com uma forma de sincronismo com o AD:
  * As contas são lidas do AD e inclusas no Zimbra caso elas não existirem
  * As contas já existentes não são atualizadas caso haja mudança no AD
  * Não são considerados os atributos do AD na hora do sincronismo
* As contas não são associadas em uma lista de distribuição no Zimbra caso estiver configurado no AD
  * A classe `com.zimbra.cs.account.grouphandler.ADGroupHandler` se propõe a fazer esse sincronismo mas não funciona
* A autenticação pode ser feita pelo LDAP (Simple authentication) ou pelo Kerberos:
  * Esta não considera nenhum tipo de configuração do AD referentes a conta
  * Mudança de senha no próximo login (o usuário não consegue logar caso esta opção estiver habilitada)
* Não é possível mudar a senha do usuário pelo Zimbra:
  * O plugin ADPassword se propõe a permitir isso