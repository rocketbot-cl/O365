



# O365
  
Conecte-se à sua conta de e-mail do Outlook e ao espaço de trabalho do Sharepoint.  

*Read this in other languages: [English](Manual_O365.md), [Português](Manual_O365.pr.md), [Español](Manual_O365.es.md)*
  
![banner](imgs/Banner_O365.jpg)
## Como instalar este módulo
  
Para instalar o módulo no Rocketbot Studio, pode ser feito de duas formas:
1. Manual: __Baixe__ o arquivo .zip e descompacte-o na pasta módulos. O nome da pasta deve ser o mesmo do módulo e dentro dela devem ter os seguintes arquivos e pastas: \__init__.py, package.json, docs, example e libs. Se você tiver o aplicativo aberto, atualize seu navegador para poder usar o novo módulo.
2. Automático: Ao entrar no Rocketbot Studio na margem direita você encontrará a seção **Addons**, selecione **Install Mods**, procure o módulo desejado e aperte instalar.  

 | 
## Descrição do comando

### Conectar a O365
  
Conectar-se à instância do aplicativo O365
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|Tipo de autenticação|Delegada mantém o comportamento anterior e utiliza a sessão de um usuário. Aplicação usa client credentials, requer user_id e não utiliza refresh token.|--- Select ---|
|client_id||client_id|
|client_secret||client_secret|
|tenant_id||tenant_id|
|Usuário de destino (user_id)|Autenticação de aplicação apenas. UPN (email) ou Object ID do usuário sobre o qual o robô operará.|robot@test.com or object ID|
|session||session|
|Conectar ao Sharepoint|Somente para autenticação Delegada. No modo Aplicação, as permissões são configuradas no Azure.|-|
|Ativar caixa de correio compartilhada|Somente para autenticação Delegada. No modo Aplicação, as permissões são configuradas no Azure.|-|
|Proxy HTTPS||https://192.168.00.00:4000|
|Proxy HTTP||http://192.168.00.00:4000|
|Atribuir à variável||Variable|
|Timeout opcional (segundos)|Tempo limite opcional para cada solicitacao em segundos. Vazio usa os valores padrao.|segundos|

### Listar todos os e-mails
  
Listar todos os e-mails, você pode especificar um filtro
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|Filter||subject eq 'compras'|
|Ordenar por||importance desc|
|ID Pasta||Inbox|
|Número de e-mails para listar||25|
|Buzão compartilhado (Opcional)|Email do buzon compartilhado para acesso|sharedmailbox@outlook|
|Atribuir à variável||Variable|
|session||session|
|Timeout opcional (segundos)|Tempo limite opcional para cada solicitacao em segundos. Vazio usa os valores padrao.|segundos|

### Listar e-mails não lidos
  
Liste todos os e-mails não lidos da sua caixa de correio
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|Filter||subject eq 'compras'|
|Ordenar por||importance desc|
|ID Pasta||Inbox|
|Número de e-mails para listar||25|
|Buzão compartilhado|Email do buzon compartilhado para acesso|sharedmailbox@outlook|
|Atribuir à variável||Variable|
|session||session|
|Timeout opcional (segundos)|Tempo limite opcional para cada solicitacao em segundos. Vazio usa os valores padrao.|segundos|

### Ler e-mail para identificação
  
Ler um e-mail usando seu ID
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|Identificação do email||345|
|Caminho para download do anexo||C:\User\Desktop|
|Baixar anexos||-|
|Caminho para download mensagem html||C:\User\Desktop|
|Baixar mensagem como HTML||-|
|Marcar como lido||-|
|Corpo do e-mail HTML|Se esta caixa estiver marcada, retornará o corpo do e-mail na versão HTML.||
|E-mail completo em HTML|Se esta caixa estiver marcada, retornará o e-mail completo em versão HTML.||
|Corpo do e-mail RAW|Se esta caixa estiver marcada, retornará o corpo do e-mail na versão RAW.||
|Buzão compartilhado|Email do buzon compartilhado para acesso|sharedmailbox@outlook|
|Atribuir à variável||Variable|
|session||session|
|Timeout opcional (segundos)|Tempo limite opcional para cada solicitacao em segundos. Vazio usa os valores padrao.|segundos|

### Enviar Email
  
Envia un email
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|Para||to@mail.com, to1@mail.com|
|Cc||to2@mail.com, to3@mail.com|
|Bcc||to4@mail.com, to5@mail.com|
|Buzão compartilhado (Opcional)|Email do buzon compartilhado da qual deseja enviar o email|sharedmailbox@outlook|
|Assunto||Nuevo mail|
|Mensagem||Esto es una prueba|
|Arquivo anexado||C:\User\Desktop\test.txt|
|Pasta (vários arquivos)||C:\User\Desktop\Files|
|session||session|
|Timeout opcional (segundos)|Tempo limite opcional para cada solicitacao em segundos. Vazio usa os valores padrao.|segundos|

### Responder Email
  
Responder um email usando seu ID
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|Identificação do email||345|
|Cc||to2@mail.com, to3@mail.com|
|Bcc||to4@mail.com, to5@mail.com|
|Buzão compartilhado (Opcional)|Email do buzon compartilhado da qual deseja responder o email|sharedmailbox@outlook|
|Mensagem||Esto es una prueba|
|Arquivo anexado||C:\User\Desktop\test.txt|
|Pasta (vários arquivos)||C:\User\Desktop\Files|
|Marcar como lido||-|
|Responder ao remeteste||-|
|session||session|
|Timeout opcional (segundos)|Tempo limite opcional para cada solicitacao em segundos. Vazio usa os valores padrao.|segundos|

### Reenviar um e-mail
  
Reenviar um e-mail usando seu ID
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|Identificação do email||345|
|Para||to@mail.com, to1@mail.com|
|Cc||to2@mail.com, to3@mail.com|
|Bcc||to4@mail.com, to5@mail.com|
|Buzão compartilhado (Opcional)|Email do buzon compartilhado da qual deseja reenviar o email|sharedmailbox@outlook|
|Mensagem||This is a test.|
|Arquivo anexado||C:\User\Desktop\test.txt|
|Pasta (vários arquivos)||C:\User\Desktop\Files|
|Marcar como lido||-|
|Atribuir à variável||Variable|
|session||session|
|Timeout opcional (segundos)|Tempo limite opcional para cada solicitacao em segundos. Vazio usa os valores padrao.|segundos|

### Baixar anexos
  
Baixar anexos de e-mail
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|Identificação do email||345|
|Caminho para download do anexo||C:\User\Desktop|
|Marcar como lido||-|
|Buzão compartilhado|Opcional. Deve ser fornecido o email do buzon compartilhado.|shared@mailbox.com|
|Atribuir à variável||Variable|
|session||session|
|Timeout opcional (segundos)|Tempo limite opcional para cada solicitacao em segundos. Vazio usa os valores padrao.|segundos|

### Marcarcomo não lido
  
Marcar um e-mail como não lido
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|Identificação do email||345|
|Buzão compartilhado|Opcional. Deve ser fornecido o email do buzon compartilhado.|shared@mailbox.com|
|Atribuir à variável||Variable|
|session||session|
|Timeout opcional (segundos)|Tempo limite opcional para cada solicitacao em segundos. Vazio usa os valores padrao.|segundos|

### Baixar .eml
  
Baixe um e-mail no formato .eml
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|Identificação do email||345|
|Caminho da pasta||C:/Users/user/Documents/|
|Nome do arquivo||Mail|
|Buzão compartilhado|Opcional. Deve ser fornecido o email do buzon compartilhado.|shared@mailbox.com|
|Atribuir à variável||Variable|
|session||session|
|Timeout opcional (segundos)|Tempo limite opcional para cada solicitacao em segundos. Vazio usa os valores padrao.|segundos|

### Lista de pastas de e-mail
  
Lista de pastas de e-mail
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|Filter||displayName eq 'Processed'|
|Pasta pai|||
|Buzão compartilhado|Opcional. Deve ser fornecido o email do buzon compartilhado.|shared@mailbox.com|
|Atribuir à variável||Variable|
|session||session|
|Timeout opcional (segundos)|Tempo limite opcional para cada solicitacao em segundos. Vazio usa os valores padrao.|segundos|

### Mover e-mail
  
Mover um email de uma pasta para outra
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|Identificação do email||345|
|Identificação da pasta||345|
|Buzão compartilhado|Opcional. Deve ser fornecido o email do buzon compartilhado.|shared@mailbox.com|
|Atribuir à variável||Variable|
|session||session|
|Timeout opcional (segundos)|Tempo limite opcional para cada solicitacao em segundos. Vazio usa os valores padrao.|segundos|

### Criar pasta
  
Cria uma nova pasta no e-mail
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|ID pasta Pai||Inbox or 345...|
|Nome da nova pasta||new_folder|
|Buzão compartilhado|Opcional. Deve ser fornecido o email do buzon compartilhado.|shared@mailbox.com|
|Atribuir à variável||Variable|
|session||session|
|Timeout opcional (segundos)|Tempo limite opcional para cada solicitacao em segundos. Vazio usa os valores padrao.|segundos|

### Obter Grupos
  
Obter lista de Grupos aos quais a conta pertence
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|Filtro|Filtrar os grupos que comezan con o texto introducido.||
|Atribuir à variável||Variable|
|session||session|
|Timeout opcional (segundos)|Tempo limite opcional para cada solicitacao em segundos. Vazio usa os valores padrao.|segundos|

### Obter Grupos
  
Obter Grupo por ID
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|ID do grupo||ID|
|Atribuir à variável||Variable|
|session||session|
|Timeout opcional (segundos)|Tempo limite opcional para cada solicitacao em segundos. Vazio usa os valores padrao.|segundos|

### Obter site
  
Obter o site do Grupo
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|ID do grupo||ID|
|Hostname|Exemplo do link https//tusitio.sharepoint.com/sites/RecursosHumanos/SubsitioRRHH tirar tusitio.sharepoint.com|tusitio.sharepoint.com|
|Rota ao sitio|Exemplo do link https//tusitio.sharepoint.com/sites/RecursosHumanos/SubsitioRRHH tirar /sites/RecursosHumanos/SubsitioRRHH|/sites/RecursosHumanos/SubsitioRRHH|
|Atribuir à variável||Variable|
|session||session|
|Timeout opcional (segundos)|Tempo limite opcional para cada solicitacao em segundos. Vazio usa os valores padrao.|segundos|

### Obter listas
  
Obter as listas do Site
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|ID do grupo||ID|
|Atribuir à variável||Variable|
|session||session|
|Timeout opcional (segundos)|Tempo limite opcional para cada solicitacao em segundos. Vazio usa os valores padrao.|segundos|

### Obter listas por ID do Sítio
  
Obter as listas do Site
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|ID do Sítio||ID|
|Atribuir à variável||Variable|
|Session||session|
|Timeout opcional (segundos)|Tempo limite opcional para cada solicitacao em segundos. Vazio usa os valores padrao.|segundos|

### Obter colunas da lista
  
Obtenha as colunas editáveis de uma Lista específica do Site
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|ID do Sítio||ID|
|ID da lista||ID|
|Atribuir à variável||Variable|
|session||session|
|Timeout opcional (segundos)|Tempo limite opcional para cada solicitacao em segundos. Vazio usa os valores padrao.|segundos|

### Criar List
  
Criar uma nova lista
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|ID do Sítio||ID|
|Dados da lista||{'displayName': 'example_name'}|
|Atribuir à variável||Variable|
|session||session|
|Timeout opcional (segundos)|Tempo limite opcional para cada solicitacao em segundos. Vazio usa os valores padrao.|segundos|

### Obter itens da lista
  
Obter os itens de uma Lista usando seu nome
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|ID do Sítio||ID|
|Hostname|Exemplo do link https//tusitio.sharepoint.com/sites/RecursosHumanos/SubsitioRRHH tirar tusitio.sharepoint.com|tusitio.sharepoint.com|
|Rota ao sitio|Exemplo do link https//tusitio.sharepoint.com/sites/RecursosHumanos/SubsitioRRHH tirar /sites/RecursosHumanos/SubsitioRRHH|/sites/RecursosHumanos/SubsitioRRHH|
|Nome da lista||name|
|Limite||10|
|Filtro do consulta||field/id1 eq 'value'|
|Ordenar por||column|
|Campos para expandir||['id1','id2',...]|
|Atribuir à variável||Variable|
|session||session|
|Timeout opcional (segundos)|Tempo limite opcional para cada solicitacao em segundos. Vazio usa os valores padrao.|segundos|

### Obter Item
  
Obtenha um Item, usando seu ID, de uma lista
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|ID do Sítio||ID|
|Hostname|Exemplo do link https//tusitio.sharepoint.com/sites/RecursosHumanos/SubsitioRRHH tirar tusitio.sharepoint.com|tusitio.sharepoint.com|
|Rota ao sitio|Exemplo do link https//tusitio.sharepoint.com/sites/RecursosHumanos/SubsitioRRHH tirar /sites/RecursosHumanos/SubsitioRRHH|/sites/RecursosHumanos/SubsitioRRHH|
|Nome da lista||name|
|ID do Item||ID|
|Campos para expandir||['id1','id2',...]|
|Atribuir à variável||Variable|
|session||session|
|Timeout opcional (segundos)|Tempo limite opcional para cada solicitacao em segundos. Vazio usa os valores padrao.|segundos|

### Criar Item
  
Criar um Item dentro de uma Lista
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|ID do Sítio||ID|
|Nome da lista||name|
|Dados do Item||{'title': 'data'}|
|Atribuir à variável||Variable|
|session||session|
|Timeout opcional (segundos)|Tempo limite opcional para cada solicitacao em segundos. Vazio usa os valores padrao.|segundos|

### Criar Item
  
Eliminar um Item, usando seu ID, de uma Lista
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|ID do Sítio||ID|
|Nome da lista||name|
|ID do Item||ID|
|Atribuir à variável||Variable|
|session||session|
|Timeout opcional (segundos)|Tempo limite opcional para cada solicitacao em segundos. Vazio usa os valores padrao.|segundos|

### Actualizar Item
  
Actualizar dados do Item usando seu ID
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|ID do Sítio||ID|
|Nome da lista||name|
|ID do Item||ID|
|Dados do Item||{'title': 'data'}|
|Atribuir à variável||Variable|
|session||session|
|Timeout opcional (segundos)|Tempo limite opcional para cada solicitacao em segundos. Vazio usa os valores padrao.|segundos|

### Obter bibliotecas de documentos
  
Obtenha uma lista das Bibliotecas de Documentos dentro do Site
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|ID do Sítio||ID|
|Hostname|Exemplo do link https//tusitio.sharepoint.com/sites/RecursosHumanos/SubsitioRRHH tirar tusitio.sharepoint.com|tusitio.sharepoint.com|
|Rota ao sitio|Exemplo do link https//tusitio.sharepoint.com/sites/RecursosHumanos/SubsitioRRHH tirar /sites/RecursosHumanos/SubsitioRRHH|/sites/RecursosHumanos/SubsitioRRHH|
|Atribuir à variável||Variable|
|session||session|
|Timeout opcional (segundos)|Tempo limite opcional para cada solicitacao em segundos. Vazio usa os valores padrao.|segundos|

### Obter documentos
  
Obtenha uma lista dos documentos dentro de uma biblioteca
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|ID do Sítio||ID|
|Hostname|Exemplo do link https//tusitio.sharepoint.com/sites/RecursosHumanos/SubsitioRRHH tirar tusitio.sharepoint.com|tusitio.sharepoint.com|
|Rota ao sitio|Exemplo do link https//tusitio.sharepoint.com/sites/RecursosHumanos/SubsitioRRHH tirar /sites/RecursosHumanos/SubsitioRRHH|/sites/RecursosHumanos/SubsitioRRHH|
|ID do Biblioteca|Você pode obter o ID da biblioteca usando o módulo 'Obter bibliotecas de documentos'|ID|
|Começar de|Caminho dentro da biblioteca de onde começar a obter os documentos. Exemplo /Documentos compartilhados/Pasta1|Path/to/folder|
|Contém|Obter apenas os documentos que contêm este texto em seu nome. Deixe vazio para obter todos os documentos.|Text|
|Atribuir à variável||Variable|
|session||session|
|Timeout opcional (segundos)|Tempo limite opcional para cada solicitacao em segundos. Vazio usa os valores padrao.|segundos|

### Carregar documentos
  
Carregar um documento para uma biblioteca do Site
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|ID do Sítio||ID|
|ID do Biblioteca||ID|
|ID da Pasta||ID|
|Caminho|||
|Atribuir à variável||Variable|
|session||session|
|Timeout opcional (segundos)|Tempo limite opcional para cada solicitacao em segundos. Vazio usa os valores padrao.|segundos|

### Baixe ou modifique o documento
  
Carregar um documento para uma biblioteca do Site
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|ID do Sítio||ID|
|ID do Biblioteca||ID|
|ID do Item||ID|
|Dados para modificar||{'name': 'new_name.jpg', 'description':'new_description'}|
|Atualizar dados do documento|||
|ID da pasta de destino||ID|
|Mover documento|||
|Caminho|||
|Baixar documento|||
|Excluir documento|||
|Atribuir à variável||Variable|
|session||session|
|Timeout opcional (segundos)|Tempo limite opcional para cada solicitacao em segundos. Vazio usa os valores padrao.|segundos|

### Criar pasta do SharePoint
  
Crie uma nova pasta do SharePoint.
|Parâmetros|Descrição|exemplo|
| --- | --- | --- |
|ID pasta Pai||Id de la biblioteca...|
|ID Pasta Contenedora||ID de la carpeta contenedora o 'root'|
|ID do Grupo/Local||ID del Grupo de M365|
|Nome da nova pasta||new_folder|
|Atribuir à variável||Variable|
|session||session|
|Timeout opcional (segundos)|Tempo limite opcional para cada solicitacao em segundos. Vazio usa os valores padrao.|segundos|
