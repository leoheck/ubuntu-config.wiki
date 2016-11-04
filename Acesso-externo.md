O acesso externo pode ser feito por qualquer programa que use ssh. Vou demonstrar por linha de comando no linux. 

```bash
$> ssh <username>@kriti.inf.pucrs.br -p 8888

 +---------------------------------------------------------------------------+
 | GRUPO DE APOIO AO PROJETO DE HARDWARE (GAPH)                              |
 | Bem vindo a servidora KRITI. Use-a com moderação.                         |
 +---------------------------------------------------------------------------+
```

Onde ``username`` é o nome do usuário cadastrado na servidora.


***


Caso tenha a ferramenta instalada no seu computador, é possivel acessar apenas a licensa remotamente. Para isso temos que criar um tunel para redirecionar as portas com o ssh.

```bash
$> ssh -fnNT <username>@kriti.inf.pucrs.br -p 8888 -L <local_port>:kriti.inf.pucrs.br:<lic_port>
```

Onde ``local_port`` é um valor dado para acesso a porta local e ``lic_port`` é a porta que a licença na servidora.

Exemplo usando o ISE da Xilinx:
```bash
# Cria o tunel pra licença (feito uma vez)
$> ssh -fnNT lheck@kriti.inf.pucrs.br -p 8888 -L 4444:kriti.inf.pucrs.br:2100

# Carrega o ise (eu uso módulos no meu notebook)
$> module load ise

# Exporta a licensa apontando para o tunel que criamos
$> export XILINXD_LICENSE_FILE=4444@localhost

# Executa o ISE
$> ise
```




