```sh
vim ~/Library/Application\ Support/piu/piu.yaml
````
***
###### Mai 
```sh
# To create a profile
$ mai create automata [ENTER] 
Identity provider URL: https://aws.company.net
SAML username: email address
Please enter your SAML password: password


#To login 
mai login 
```
***
###### Zign

```sh
#Change the authentication provider url

edit file .config/zign/zign.yaml  
{url: 'https://token.auth.company.com/access_token'}
```