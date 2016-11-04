Na kriti, as licenças foram melhor organizadas. Cada uma tem um daemon que inicializa junto com a máquina. 
A pasta ``/soft64/license`` organiza as licenças.

```
/soft64/license
|-- MANAGE-ALL-LICENSES.sh --- Opera em todas as licenças ao mesmo tempo
|-- SHOW-LIC-CONFIGS.sh ------ Exibe informacoes de configuracao das licenças (hostname, porta)
|-- bin ---------------------- Instalacao dos programas de gerenciamento de licença
|-- daemons ------------------ Scripts de configuracao de cada licença
|-- lics --------------------- Licenças
`-- logs --------------------- Logs de acessos das licenças
```

Os deamons estão instalados no sistema, entao para gerenciar facilmente uma licença, basta usar o comando:
Obs: Precisa de acesso de superusuário (root/sudo)
```
#> service lic-daemon-xilinx <start|stop|status>
```
