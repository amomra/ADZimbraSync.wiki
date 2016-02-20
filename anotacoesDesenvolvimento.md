# Anotações sobre o desenvolvimento

* As senhas dos usuários são armazenados no atributo `unicodePwd` no AD
  * Este atributo nunca é retornado em uma _query_ do LDAP
  * Ele só pode ser alterado por uma conexão SSL/TLS de 128 bits (http://msdn.microsoft.com/en-us/library/cc223248.aspx)
* O grupo do AD `Administrators` é o grupo que define todos os administradores do sistema
  * Os grupos que também possuem permissão de administração serão membros deste
* Sintaxes dos filtros do LDAP que podem ser usados
  * http://www.ldapexplorer.com/en/manual/109010000-ldap-filter-syntax.htm
  * http://msdn.microsoft.com/en-us/library/aa746475(v=vs.85).aspx
* Pegar as configurações do domínio da classe `cs.account.Domain`
* Contas compartilhadas (RH, Suporte) serão gerenciadas no próprio Zimbra
* A biblioteca do Java retorna o atributo do `objectGUID` em uma `String` onde cada char representa um byte do UUID
* Ignorar os atributos que não são de tipos simples (UUID e Date)
* As consultas no LDAP não são case-sensitive
* Usar a API de persistência do UnboundId
  * As buscas consideram apenas os atributos que não são nulos.
  * Não é suportado herança (os atributos das classes pai não são buscados).
  * Arranca fora essa coisa!
* Para configurar conexão segura:
  * https://confluence.atlassian.com/display/CROWD/Configuring+an+SSL+Certificate+for+Microsoft+Active+Directory#ConfiguringanSSLCertificateforMicrosoftActiveDirectory-Step3.ImporttheServerCertificate
  * O arquivo de certificado do servidor é o `cert.pem`, sendo que este deve ser convertido para o formato DER
* Não dá para utilizar a classe de autenticação do AD já disponível no Zimbra
  * Ela está com o acessor `package` dentro da classe `cs.account.auth.AuthMechanism`
  * Tem que fazer um _bind_ para fazer a autenticação
* Antes de fazer a parte de autenticação testar o Kerberos
  * Não funciona
* Implementar uma classe de _provisioning_
  * Aparentemente é ela também faz o _login_ do usuário
  * Mas não tem como ajustar qual vai ser a classe de _provisioning_? `Provisioning.setInstance`?
  * Para ajustar a classe de provisioning: `zmlocalconfig -e zimbra_class_provisioning=br.com.luizcarlosvianamelo.adzimbrasync.zimbra.ADProvisioning`
  * Esta classe é usada para acessar as configurações das contas e domínio do próprio Zimbra e não de um AD, apesar que dá para reimplementar o método de autenticação
  * Herdar da classe `cs.account,ldap.LdapProvisioning`
* Métodos a serem sobreescritos da classe `LdapProvisioning`:
  * `autoProvAccountEager` (esta é a que faz a coleta dos usuários)
  * `autoProvAccountLazy` (opcional)
  * `autoProvAccountManual` (opcional)
* Para tratar os erros de autenticação:
  * Deve-se fazer um parser da mensagem de erro retornado pela exceção `AuthenticationException`
* A função `getName` da classe `Account` retorna o usuário com o domínio (usuario@dominio)
* Debuggar remotamente (http://www.eclipse.org/jetty/documentation/current/debugging-with-eclipse.html)
* Zimbra em modo _debug_:
  * http://dennis.dieploegers.de/doku.php/my2cents/zimbra_server_debugging
* Mudar a forma de autenticação para o AD: `zmprov modifydomain {domain|id} zimbraAuthMech custom:ad`
* Diminuir o tempo inicial da _thread_ de _provisioning_: `zmlocalconfig -e autoprov_initial_sleep_ms=60000`
* O usuário do Zimbra não possui relação com as listas (ié, não tem o atributo `memberOf`)
  * Então deve ser tranquilo apagar a lista e adicionar novamente os membros
* A API de listas de distribuição do Zimbra não é a que cria as listas de distribuição pelo Admin Console
  * Ela cria como se fosse um usuário com endereços de _forwading_ em vez de grupo
  * A lista é criada como grupo quando ela é ajustada  como dinâmica
* Atributo do LC para adicionar o _listener_ da mudança de atributos das contas: `zimbra_class_attrmanager`
  * Classe `AttributeManager`
* Dá para ter um processamento pesado no modo EAGER se:
  * Tiver implementado o modo LAZY
* Por enquanto a sincronização das informações do Zimbra com o AD só funcionam quando os atributos são do tipo `String` e não-multivalorados
* A função `getNameInNamespace` da classe `SearchResult` retorna o DN da entrada do LDAP
* Dá para usar a classe `Array` do Java para pegar os elementos de um vetor
* Considerar apenas os domínios que estiverem com o atributo `zimbraAuthMech` ajustado para `custom:ad`
  * Não dá. A implementação do Zimbra permite apenas que seja ou a lógica para o AD ou a lógica padrão.
  * Mas dá para considerar este atributo no instante que for feita a modificação de um atributo no AD
  * Ou dá para criar um atributo na configuração local que informa quais domínios estão habilitados para o sincronismo

## Dúvidas

Aqui está contido o registro de dúvidas sobre o desenvolvimento.

1. Tentar sincronizar o atributo `zimbraId` com o `objectGUID` do AD?
2. Usar o atributo `mail` em vez do `userPrincipalName` para o e-mail?
  * Permitiria que um usuário esteja em um domínio diferente
  * Permitiria definir um usuário sem e-mail
3. Mesma coisa que o anterior só que para grupos?
4. Qual atributo usar para diferenciar o usuário?
  * `objectGUID`?
  * `dinstiguishedName`? - Os grupos do AD referenciam os usuários usando este atributo.
5. Como fazer as consultas quando o elemento tem atributos multivalorados (grupos)?
  * Carregar os grupos junto?
  * Retornar os IDs referenciados pelo elemento?
  * Fazer uma função de consulta separada? - Fazer uma função de consulta dentro dos objetos específicas para este caso?
6. Fazer uma classe separada para converter os objetos a partir do LDAP?
7. Usar a API de persistência da unboundid (ela faz a conversão das entradas do LDAP para o Java)?
  * Como tratar o `groupType`?
8. É possível adicionar um objeto em um annotation?
  * Para colocar um _handler_ do tipo do campo
9. Será que dá para ter um nome de conta diferente do endereço de e-mail no Zimbra?
10. Como gerenciar a conexão com o AD?
  * Fazer um _factory_ com todas as conexões? - Tem que ver como separar as conexões seguras das não-seguras.
  * Ter várias conexões?
  * Ter uma única conexão (segura) com o servidor?
11. O parâmetro `principal` da função `externalLdapAuth` recebe:
  * O _login_ usado pelo usuário com o domínio (usuario@dominio)?
  * O _login_ usado pelo usuário sem o domínio? -> Sim, mas a chamada com este parâmetro é chamado quando ele não existe no LDAP do Zimbra
  * O nome do usuário?
12. O que utilizar de chave no _factory_ das conexões com o LDAP?
  * O nome do domínio associado a conexão?
  * O endereço do servidor?
13. Manter estas conexões abertas indefinidamente?
  * Fazer as funções de busca realizarem a auto-recuperação da conexão.
14. Fazer o mapeamento dos atributos configurados no `zimbraAutoProvAttrMap`?
15. Criar as listas de distribuição como estáticas?
  * Facilitaria e muito as coisas
  * O que fazer com os endereços externos? - Ignora eles
16. Como fazer a lógica de adição de usuários e grupos mais genérica?
  * Criando interfaces e removendo a lógica de conversão automática dos objetos vindo do Zimbra?
  * Fazendo a lógica de conversão dos atributos receberem e retornarem listas de _strings_?