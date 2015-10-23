##### Proxy Git Bash #####
 
git config --global http.proxy http://192.168.7.253:8080
git config --global https.proxy http://192.168.7.253:8080
 
-----------------------------------------------------------
 
##### Clone do Projeto do GitHub ######
- Copiar HTTPS Clone URL do GitHub.
- Criar o diretorio para onde será salvo o projeto.
- Entrar no diretorio.
- 
- no console: git clone URL_DO_PROJETO_GITHUB
 
-----------------------------------------------------------
 
#### Enviando para  o GitHub ####
 
- no console: cd "nome do diretório" [Entra  no diretorio]
- no console: git init
- no Console: git status [verifica o status do proejto]
- no Console: git add . [Adiciona o projeto no Stage]
- git commit -m "Mensagem"
 
#### Push para o GitHub ####
- no console: git push origin master
- Inserir usuario e senha do GitHub 
 
#### Pull atualiza do GitHub ####
- no console: git pull origin master [recebe atualização]
 
#### salvar usurio e senha ####
- no console: git config credential.helper store
 
- no console: git config --global user.name "Fulaninho"
- no console: git config --global user.email Fulaninho@gmail.com
-----------------------------------------------------------