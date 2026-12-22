



# O365
  
Connect to to your Outlook email account and Sharepoint workspace.  

*Read this in other languages: [English](Manual_O365.md), [Português](Manual_O365.pr.md), [Español](Manual_O365.es.md)*
  
![banner](imgs/Banner_O365.jpg)
## How to install this module
  
To install the module in Rocketbot Studio, it can be done in two ways:
1. Manual: __Download__ the .zip file and unzip it in the modules folder. The folder name must be the same as the module and inside it must have the following files and folders: \__init__.py, package.json, docs, example and libs. If you have the application open, refresh your browser to be able to use the new module.
2. Automatic: When entering Rocketbot Studio on the right margin you will find the **Addons** section, select **Install Mods**, search for the desired module and press install.  

## How to use this module

Before using this module, you need to register your app in the Azure App Registrations portal.

1. Sign in to the Azure portal and search for the Microsoft Entra ID service.
2. In the left menu, select "App registrations".
3. Select "New registration".
4. Under “Compatible account types”, choose:
    - "Accounts in any organizational directory (any Azure AD directory: multi-tenant) and personal Microsoft accounts (such as Skype or Xbox)" for this case use Tenant ID = **common**.
    - "Only accounts from this organizational directory (only this account: single tenant) for this case use application-specific **Tenant ID**. (recommended for application authentication)
    - "Personal Microsoft accounts only" for this case use use Tenant ID = **consumers**.
5. Set the redirect uri (Web) as: https://localhost:5001/ and click "Register".
6. Copy the Application (client) ID. You will need this value.
7. Under "Certificates & secrets", generate a new client secret 
and set its expiration. Copy the **VALUE** of the created secret (**not the Secret ID**), since it will be hidden after a few minutes.

### Authentication types

| Type | User sign-in | Recommended use |
| 
## Description of the commands

### Connect to O365
  
Connect to O365 application instance
|Parameters|Description|example|
| --- | --- | --- |
|Authentication type|Delegated keeps the previous behavior and uses a user's session. Application uses client credentials, requires user_id, and does not use a refresh token.|--- Select ---|
|client_id||client_id|
|client_secret||client_secret|
|tenant_id||tenant_id|
|Target user (user_id)|Application authentication only. UPN (email) or Object ID of the user on which the robot will operate.|robot@test.com or object ID|
|session||session|
|Connect to Sharepoint|Delegated authentication only. In Application mode, permissions are configured in Azure.|-|
|Enable shared mailbox|Delegated authentication only. In Application mode, permissions are configured in Azure.|-|
|Proxy HTTPS||https://192.168.00.00:4000|
|Proxy HTTP||http://192.168.00.00:4000|
|Asign to variable||Variable|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### List all emails
  
List all email, you can specify a filter
|Parameters|Description|example|
| --- | --- | --- |
|Filter||subject eq 'compras'|
|Order by||importance desc|
|Folder ID||Inbox|
|Number of emails to list||25|
|Shared Mailbox (Optional)|Shared mailbox email to access|sharedmailbox@outlook|
|Asign to variable||Variable|
|session||session|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### List unread emails
  
List all unread emails from your mailbox
|Parameters|Description|example|
| --- | --- | --- |
|Filter||subject eq 'compras'|
|Order by||importance desc|
|Folder ID||Inbox|
|Number of emails to list||25|
|Shared Mailbox|Shared mailbox email to access|sharedmailbox@outlook|
|Asign to variable||Variable|
|session||session|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Read email for ID
  
Read an email usign its ID
|Parameters|Description|example|
| --- | --- | --- |
|Email ID||345|
|Path for download attachment||C:\User\Desktop|
|Download attachments||-|
|Path to download HTML message||C:\User\Desktop|
|Download message as HTML||-|
|Mark as read||-|
|Email HTML body|If this box is marked, will bring the HTML version of email body.||
|Whole email in HTML|If this box is checked, it will return the whole email in HTML version.||
|Email RAW body|If this box is marked, will bring the RAW version of email body.||
|Shared Mailbox|Shared mailbox email to access|sharedmailbox@outlook|
|Asign to variable||Variable|
|session||session|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Send Email
  
Send an email
|Parameters|Description|example|
| --- | --- | --- |
|To||to@mail.com, to1@mail.com|
|Cc||to2@mail.com, to3@mail.com|
|Bcc||to4@mail.com, to5@mail.com|
|Shared Mailbox (Optional)|Shared mailbox email from which you want to send the email|sharedmailbox@outlook|
|Subject||Nuevo mail|
|Body||Esto es una prueba|
|Attached File||C:\User\Desktop\test.txt|
|Folder (Multiple files)||C:\User\Desktop\Files|
|session||session|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Reply Email
  
Reply an email using its ID
|Parameters|Description|example|
| --- | --- | --- |
|Email ID||345|
|Cc||to2@mail.com, to3@mail.com|
|Bcc||to4@mail.com, to5@mail.com|
|Shared Mailbox (Optional)|Shared mailbox email from which you want to reply the email|sharedmailbox@outlook|
|Body||Esto es una prueba|
|Attached File||C:\User\Desktop\test.txt|
|Folder (Multiple files)||C:\User\Desktop\Files|
|Mark as read||-|
|Reply to the sender||-|
|session||session|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Forward Email
  
Forward an email using its ID
|Parameters|Description|example|
| --- | --- | --- |
|Email ID||345|
|To||to@mail.com, to1@mail.com|
|Cc||to2@mail.com, to3@mail.com|
|Bcc||to4@mail.com, to5@mail.com|
|Shared Mailbox (Optional)|Shared mailbox email from which you want to forward the email|sharedmailbox@outlook|
|Body||This is a test.|
|Attached File||C:\User\Desktop\test.txt|
|Folder (Multiple files)||C:\User\Desktop\Files|
|Mark as read||-|
|Asign to variable||Variable|
|session||session|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Download attachments
  
Download attached files from an email
|Parameters|Description|example|
| --- | --- | --- |
|Email ID||345|
|Path for download attachment||C:\User\Desktop|
|Mark as read||-|
|Shared mailbox|Optional. You must provide the email of the shared mailbox.|shared@mailbox.com|
|Asign to variable||Variable|
|session||session|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Mark as unread
  
Mark an email as unread
|Parameters|Description|example|
| --- | --- | --- |
|Email ID||345|
|Shared mailbox|Optional. You must provide the email of the shared mailbox.|shared@mailbox.com|
|Asign to variable||Variable|
|session||session|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Download .eml
  
Download an email in .eml format
|Parameters|Description|example|
| --- | --- | --- |
|Email ID||345|
|Ruta de la carpeta||C:/Users/user/Documents/|
|Nombre del archivo||Mail|
|Shared mailbox|Optional. You must provide the email of the shared mailbox.|shared@mailbox.com|
|Asign to variable||Variable|
|session||session|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Email folders list
  
List of email folders
|Parameters|Description|example|
| --- | --- | --- |
|Filter||displayName eq 'Processed'|
|Parent folder|||
|Shared mailbox|Optional. You must provide the email of the shared mailbox.|shared@mailbox.com|
|Asign to variable||Variable|
|session||session|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Move email
  
Move an email from one folder to another
|Parameters|Description|example|
| --- | --- | --- |
|Email ID||345|
|Folder ID||345|
|Shared mailbox|Optional. You must provide the email of the shared mailbox.|shared@mailbox.com|
|Asign to variable||Variable|
|session||session|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Create folder
  
Creates a new folder in the email
|Parameters|Description|example|
| --- | --- | --- |
|Parent folder ID||Inbox or 345...|
|Name of the new folder||new_folder|
|Shared mailbox|Optional. You must provide the email of the shared mailbox.|shared@mailbox.com|
|Asign to variable||Variable|
|session||session|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Get groups
  
Get the list of Groups that the account is part of
|Parameters|Description|example|
| --- | --- | --- |
|Filter|Filter groups that start with the text entered.||
|Asign to variable||Variable|
|session||session|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Get group
  
Get Group by its ID
|Parameters|Description|example|
| --- | --- | --- |
|Group ID||ID|
|Asign to variable||Variable|
|session||session|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Get site
  
Get the site of the Group
|Parameters|Description|example|
| --- | --- | --- |
|Group ID||ID|
|Hostname|Example from the link https//tusitio.sharepoint.com/sites/RecursosHumanos/SubsitioRRHH take tusitio.sharepoint.com|tusitio.sharepoint.com|
|Path to site|Example from the link https//tusitio.sharepoint.com/sites/RecursosHumanos/SubsitioRRHH take /sites/RecursosHumanos/SubsitioRRHH|/sites/RecursosHumanos/SubsitioRRHH|
|Asign to variable||Variable|
|session||session|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Get site lists
  
Get the lists of the Site
|Parameters|Description|example|
| --- | --- | --- |
|Group ID||ID|
|Asign to variable||Variable|
|session||session|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Get lists by Site ID
  
Get the lists of the Site
|Parameters|Description|example|
| --- | --- | --- |
|Site ID||ID|
|Asign to variable||Variable|
|Session||session|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Get list columns
  
Get the editable columns of a specific List of the Site
|Parameters|Description|example|
| --- | --- | --- |
|Site ID||ID|
|List ID||ID|
|Asign to variable||Variable|
|session||session|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Create List
  
Create a new list
|Parameters|Description|example|
| --- | --- | --- |
|Site ID||ID|
|List data||{'displayName': 'example_name'}|
|Asign to variable||Variable|
|session||session|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Get list Items
  
Get the items of a List using its name
|Parameters|Description|example|
| --- | --- | --- |
|Site ID||ID|
|Hostname|Example from the link https//tusitio.sharepoint.com/sites/RecursosHumanos/SubsitioRRHH take tusitio.sharepoint.com|tusitio.sharepoint.com|
|Path to site|Example from the link https//tusitio.sharepoint.com/sites/RecursosHumanos/SubsitioRRHH take /sites/RecursosHumanos/SubsitioRRHH|/sites/RecursosHumanos/SubsitioRRHH|
|List name||name|
|Limit||10|
|Query filter||field/id1 eq 'value'|
|Order by||column|
|Fields to expand||['id1','id2',...]|
|Asign to variable||Variable|
|session||session|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Get Item
  
Get an Item, using its ID, from a List
|Parameters|Description|example|
| --- | --- | --- |
|Site ID||ID|
|Hostname|Example from the link https//tusitio.sharepoint.com/sites/RecursosHumanos/SubsitioRRHH take tusitio.sharepoint.com|tusitio.sharepoint.com|
|Path to site|Example from the link https//tusitio.sharepoint.com/sites/RecursosHumanos/SubsitioRRHH take /sites/RecursosHumanos/SubsitioRRHH|/sites/RecursosHumanos/SubsitioRRHH|
|List name||name|
|Item ID||ID|
|Fields to expand||['id1','id2',...]|
|Asign to variable||Variable|
|session||session|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Create Item
  
Create an Item in a List
|Parameters|Description|example|
| --- | --- | --- |
|Site ID||ID|
|List name||name|
|Item data||{'title': 'data'}|
|Asign to variable||Variable|
|session||session|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Delete Item
  
Delete an Item, using its ID, from a List
|Parameters|Description|example|
| --- | --- | --- |
|Site ID||ID|
|List name||name|
|Item ID||ID|
|Asign to variable||Variable|
|session||session|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Update Item
  
Update an Item data using its ID
|Parameters|Description|example|
| --- | --- | --- |
|Site ID||ID|
|List name||name|
|Item ID||ID|
|Item data||{'title': 'data'}|
|Asign to variable||Variable|
|session||session|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Get document libraries
  
Get a list of the Document Libraries within the Site
|Parameters|Description|example|
| --- | --- | --- |
|Site ID||ID|
|Hostname|Example from the link https//tusitio.sharepoint.com/sites/RecursosHumanos/SubsitioRRHH take tusitio.sharepoint.com|tusitio.sharepoint.com|
|Path to site|Example from the link https//tusitio.sharepoint.com/sites/RecursosHumanos/SubsitioRRHH take /sites/RecursosHumanos/SubsitioRRHH|/sites/RecursosHumanos/SubsitioRRHH|
|Asign to variable||Variable|
|session||session|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Get documents
  
Get a list of the documents within a library
|Parameters|Description|example|
| --- | --- | --- |
|Site ID||ID|
|Hostname|Example from the link https//tusitio.sharepoint.com/sites/RecursosHumanos/SubsitioRRHH take tusitio.sharepoint.com|tusitio.sharepoint.com|
|Path to site|Example from the link https//tusitio.sharepoint.com/sites/RecursosHumanos/SubsitioRRHH take /sites/RecursosHumanos/SubsitioRRHH|/sites/RecursosHumanos/SubsitioRRHH|
|Library ID|You can get the library ID using the 'Get document libraries' module|ID|
|Start from|Path within the library from where to start getting the documents. Example /Shared Documents/Folder1|Path/to/folder|
|Contains|Get only the documents that contain this text in their name. Leave empty to get all documents.|Text|
|Asign to variable||Variable|
|session||session|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Upload document
  
Upload a document to a Site library
|Parameters|Description|example|
| --- | --- | --- |
|Site ID||ID|
|Library ID||ID|
|Folder ID||ID|
|Path|||
|Asign to variable||Variable|
|session||session|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Download or modify document
  
Upload a document to a Site library
|Parameters|Description|example|
| --- | --- | --- |
|Site ID||ID|
|Library ID||ID|
|Item ID||ID|
|Data to modify||{'name': 'new_name.jpg', 'description':'new_description'}|
|Update document data|||
|Target folder ID||ID|
|Move document|||
|Path|||
|Download document|||
|Delete document|||
|Asign to variable||Variable|
|session||session|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|

### Create folder Sharepoint
  
Create a new SharePoint folder
|Parameters|Description|example|
| --- | --- | --- |
|Parent folder ID||Id de la biblioteca...|
|Parent Folder Item ID||ID de la carpeta contenedora o 'root'|
|Group/Site ID||ID del Grupo de M365|
|Name of the new folder||new_folder|
|Asign to variable||Variable|
|session||session|
|Optional timeout (seconds)|Optional timeout for each request. Leave blank to use the default values.|seconds|
