### Credentials

Essa classe é responsável por cuidar da credencial da loja e recebe dois parâmetros ao instanciar:

1. **e-mail** - Recebe o e-mail que está vínculado ao cadastro da loja. 
1. **token**   - Recebe o token da loja criado no PagSeguro.


**getEmail**

getEmail - Método para obtenção do e-mail

**Exemplo**

`$credentials = new Credentials('65821CECD6304779B7570BA2D06AD953', 'michaeldouglas010790@gmail.com');`

`print $credentials->getEmail();`

**Retorno**

>
michaeldouglas010790@gmail.com
>

***

**getToken**

getToken - Método para obtenção do token da loja

**Exemplo**

`$credentials = new Credentials('65821CECD6304779B7570BA2D06AD953', 'michaeldouglas010790@gmail.com');`

`print $credentials->getToken();`

**Retorno**

>
65821CECD6304779B7570BA2D06AD953
>